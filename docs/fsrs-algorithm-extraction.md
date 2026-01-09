# FSRS 算法提取文档

org-srs 使用 **FSRS (Free Spaced Repetition Scheduler)** 算法，这是一个基于机器学习优化的间隔重复算法。

核心依赖是独立的 `fsrs` Emacs 包：https://github.com/bohonghuang/emacs-fsrs

## 1. 核心数据模型

每张卡片需要存储以下字段：

| 字段 | 类型 | 说明 |
|------|------|------|
| `due` | datetime | 下次复习时间 |
| `stability` | float | 记忆稳定性（越高间隔越长）|
| `difficulty` | float | 卡片难度（0-10，越高越难）|
| `state` | string | `new` / `learning` / `review` / `relearning` |
| `last_review` | datetime | 上次复习时间 |
| `reps` | int | 复习次数 |
| `lapses` | int | 遗忘次数（评 again 的次数）|

**评分选项**：
- `:again` - 完全忘记，重新学习
- `:hard` - 记得但很困难
- `:good` - 正常回忆
- `:easy` - 非常简单

## 2. SQLite 表结构

```sql
-- 卡片主表
CREATE TABLE cards (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    content TEXT NOT NULL,                    -- 卡片内容/问题
    answer TEXT,                              -- 答案（可选）

    -- FSRS 核心字段
    due TEXT NOT NULL DEFAULT (datetime('now')),  -- ISO8601 格式
    stability REAL NOT NULL DEFAULT 0.0,
    difficulty REAL NOT NULL DEFAULT 0.0,
    state TEXT NOT NULL DEFAULT 'new',        -- new/learning/review/relearning
    last_review TEXT,                         -- ISO8601 格式
    reps INTEGER NOT NULL DEFAULT 0,          -- 复习次数
    lapses INTEGER NOT NULL DEFAULT 0,        -- 遗忘次数

    -- 元数据
    suspended INTEGER NOT NULL DEFAULT 0,     -- 是否暂停
    created_at TEXT DEFAULT (datetime('now')),
    updated_at TEXT DEFAULT (datetime('now'))
);

-- 复习日志表（用于统计和参数优化）
CREATE TABLE review_logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    card_id INTEGER NOT NULL,
    rating TEXT NOT NULL,                     -- again/hard/good/easy
    reviewed_at TEXT NOT NULL,                -- ISO8601 格式
    elapsed_days REAL,                        -- 距上次复习的天数
    scheduled_days REAL,                      -- 原计划间隔天数

    -- 复习前后的状态快照
    state_before TEXT,
    state_after TEXT,
    stability_before REAL,
    stability_after REAL,
    difficulty_before REAL,
    difficulty_after REAL,

    FOREIGN KEY (card_id) REFERENCES cards(id) ON DELETE CASCADE
);

-- 索引优化
CREATE INDEX idx_cards_due ON cards(due);
CREATE INDEX idx_cards_state ON cards(state);
CREATE INDEX idx_cards_suspended ON cards(suspended);
CREATE INDEX idx_review_logs_card_id ON review_logs(card_id);
CREATE INDEX idx_review_logs_reviewed_at ON review_logs(reviewed_at);
```

## 3. 常用 SQL 查询

```sql
-- 获取今天待复习的卡片（按到期时间排序）
SELECT * FROM cards
WHERE due <= datetime('now')
  AND suspended = 0
ORDER BY due ASC;

-- 获取今天待复习的卡片数量
SELECT COUNT(*) FROM cards
WHERE due <= datetime('now')
  AND suspended = 0;

-- 获取新卡片（从未复习过）
SELECT * FROM cards
WHERE state = 'new'
  AND suspended = 0
ORDER BY created_at ASC;

-- 获取学习中的卡片（learning/relearning 状态，通常短间隔）
SELECT * FROM cards
WHERE state IN ('learning', 'relearning')
  AND due <= datetime('now')
  AND suspended = 0
ORDER BY due ASC;

-- 获取复习卡片（review 状态，长间隔）
SELECT * FROM cards
WHERE state = 'review'
  AND due <= datetime('now')
  AND suspended = 0
ORDER BY due ASC;

-- 今日复习统计
SELECT
    COUNT(*) as total,
    SUM(CASE WHEN rating = 'again' THEN 1 ELSE 0 END) as again_count,
    SUM(CASE WHEN rating = 'hard' THEN 1 ELSE 0 END) as hard_count,
    SUM(CASE WHEN rating = 'good' THEN 1 ELSE 0 END) as good_count,
    SUM(CASE WHEN rating = 'easy' THEN 1 ELSE 0 END) as easy_count
FROM review_logs
WHERE date(reviewed_at) = date('now');

-- 每日新卡片限制（例如每天最多20张新卡）
SELECT * FROM cards
WHERE state = 'new'
  AND suspended = 0
ORDER BY created_at ASC
LIMIT 20;
```

## 4. Emacs Lisp 核心代码

```elisp
;;; my-srs-core.el --- FSRS 算法核心封装 -*- lexical-binding: t -*-

(require 'fsrs)

;;; === 配置 ===

(defvar my-srs-scheduler
  (fsrs-make-scheduler
   :desired-retention 0.9          ; 目标保留率 90%
   :enable-fuzzing-p t             ; 启用模糊调度防止堆积
   :learning-steps '(1 10)         ; 学习步骤（分钟）: 1min -> 10min
   :relearning-steps '(10))        ; 重学步骤（分钟）: 10min
  "FSRS 调度器实例")

;;; === 数据转换 ===

(defun my-srs--alist-to-fsrs-card (alist)
  "将 alist 格式转换为 fsrs-card 对象"
  (let ((card (fsrs-make-card)))
    (when-let ((due (alist-get 'due alist)))
      (setf (fsrs-card-due card) due))
    (when-let ((stability (alist-get 'stability alist)))
      (setf (fsrs-card-stability card) stability))
    (when-let ((difficulty (alist-get 'difficulty alist)))
      (setf (fsrs-card-difficulty card) difficulty))
    (when-let ((state (alist-get 'state alist)))
      (setf (fsrs-card-state card)
            (intern (concat ":" state))))  ; "review" -> :review
    (when-let ((last-review (alist-get 'last_review alist)))
      (setf (fsrs-card-last-review card) last-review))
    (when-let ((reps (alist-get 'reps alist)))
      (setf (fsrs-card-reps card) reps))
    (when-let ((lapses (alist-get 'lapses alist)))
      (setf (fsrs-card-lapses card) lapses))
    card))

(defun my-srs--fsrs-card-to-alist (card)
  "将 fsrs-card 对象转换为 alist 格式"
  `((due . ,(fsrs-card-due card))
    (stability . ,(fsrs-card-stability card))
    (difficulty . ,(fsrs-card-difficulty card))
    (state . ,(substring (symbol-name (fsrs-card-state card)) 1))  ; :review -> "review"
    (last_review . ,(fsrs-card-last-review card))
    (reps . ,(fsrs-card-reps card))
    (lapses . ,(fsrs-card-lapses card))))

;;; === 核心调度函数 ===

(defun my-srs-review-card (card-alist rating)
  "对卡片评分并返回更新后的状态
CARD-ALIST: 从数据库读取的卡片数据 (alist)
RATING: 评分 (symbol) :again / :hard / :good / :easy
返回: 更新后的 alist，包含新的 due 时间等"
  (let* ((fsrs-card (my-srs--alist-to-fsrs-card card-alist))
         (now (format-time-string "%Y-%m-%dT%H:%M:%SZ" nil t))
         (updated-card (fsrs-scheduler-review-card
                        my-srs-scheduler
                        fsrs-card
                        rating
                        now)))
    (my-srs--fsrs-card-to-alist updated-card)))

(defun my-srs-new-card ()
  "创建新卡片的初始状态"
  (let ((card (fsrs-make-card)))
    (my-srs--fsrs-card-to-alist card)))

;;; === 使用示例 ===

;; 1. 新建卡片时获取初始状态
;; (my-srs-new-card)
;; => ((due . "2024-12-09T10:00:00Z") (stability . 0.0) (difficulty . 0.0)
;;     (state . "new") (last_review . nil) (reps . 0) (lapses . 0))

;; 2. 用户评分后更新卡片
;; (my-srs-review-card
;;   '((due . "2024-12-09T10:00:00Z")
;;     (stability . 0.0)
;;     (difficulty . 0.0)
;;     (state . "new")
;;     (last_review . nil)
;;     (reps . 0)
;;     (lapses . 0))
;;   :good)
;; => ((due . "2024-12-09T10:01:00Z") ...)  ; 1分钟后第一步

(provide 'my-srs-core)
;;; my-srs-core.el ends here
```

## 5. 完整工作流程

```
┌─────────────────────────────────────────────────────┐
│                    复习流程                          │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. 查询待复习卡片                                    │
│     SELECT * FROM cards                             │
│     WHERE due <= datetime('now') AND suspended = 0  │
│                      ↓                              │
│  2. 在 buffer 中展示卡片内容                          │
│                      ↓                              │
│  3. 用户评分 (again/hard/good/easy)                  │
│                      ↓                              │
│  4. 调用 FSRS 算法计算新状态                          │
│     (my-srs-review-card card-alist :good)           │
│                      ↓                              │
│  5. 更新数据库                                       │
│     UPDATE cards SET due=?, stability=?, ...        │
│                      ↓                              │
│  6. 记录日志 (可选)                                   │
│     INSERT INTO review_logs ...                     │
│                      ↓                              │
│  7. 继续下一张卡片 (回到步骤 1)                        │
│                                                     │
└─────────────────────────────────────────────────────┘
```

## 6. 状态转换图

```
                    ┌──────────────┐
                    │     new      │
                    └──────┬───────┘
                           │ 首次复习
                           ↓
                    ┌──────────────┐
        ┌──again────│   learning   │←──again──┐
        │           └──────┬───────┘          │
        │                  │ 完成学习步骤       │
        ↓                  ↓                  │
┌──────────────┐    ┌──────────────┐          │
│  relearning  │←───│    review    │──────────┘
└──────┬───────┘    └──────────────┘
       │                   ↑
       │ 完成重学步骤        │
       └───────────────────┘
```

## 7. 关键参数说明

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `desired-retention` | 0.9 | 目标保留率，越高间隔越短 |
| `learning-steps` | (1 10) | 新卡学习步骤（分钟），nil 使用算法默认 |
| `relearning-steps` | (10) | 遗忘后重学步骤（分钟）|
| `enable-fuzzing-p` | t | 是否添加随机抖动防止堆积 |
| `maximum-interval` | 36500 | 最大间隔天数 |

## 8. fsrs 包安装

```elisp
;; 方式1: 从 MELPA
(use-package fsrs
  :ensure t)

;; 方式2: 从 GitHub
;; git clone https://github.com/bohonghuang/emacs-fsrs
;; 然后 (add-to-list 'load-path "/path/to/emacs-fsrs")
;; (require 'fsrs)
```
