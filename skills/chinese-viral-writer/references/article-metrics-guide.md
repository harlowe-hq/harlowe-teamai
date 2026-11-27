# 文章数据记录指南

本文件定义文章发布后的真实表现数据记录规范，用于反馈和优化未来选题与写作。

---

## 一、记录时机

| 时间点 | 用途 |
|-------|------|
| **D1**（发布后 24 小时） | 判断起量潜力、平台推荐强度、标题/封面吸引力 |
| **D7**（发布后 7 天） | 判断长尾效果、内容沉淀价值、最终表现 |

**建议**：至少记录 D1，有精力再补 D7。

---

## 二、各平台核心指标

### 微信公众号

```yaml
wechat:
  d1:
    reads: 0           # 阅读数（核心指标）
    likes: 0           # 点赞（在看）
    comments: 0        # 评论数
    shares: 0          # 分享数（判断传播力）
    favorites: 0       # 收藏数（判断干货属性）
    read_rate: 0%      # 阅读率 = 阅读数/粉丝数（标题吸引力）
    share_rate: 0%     # 分享率 = 分享数/阅读数（传播潜力）
  d7:
    reads: 0
    # ... 同上
```

**关键洞察指标**：
- `read_rate`（阅读率）：反映标题吸引力，>5% 优秀，<2% 需优化标题
- `share_rate`（分享率）：反映传播潜力，>3% 优秀，说明内容有社交货币属性
- `favorites/reads`（收藏率）：反映干货属性，高收藏说明有保存价值

---

### X (Twitter)

```yaml
x:
  d1:
    impressions: 0     # 曝光数（核心指标）
    detail_expands: 0  # 展开详情数（内容吸引力）
    likes: 0           # 点赞
    replies: 0         # 回复数（互动深度）
    reposts: 0         # 转发数
    quotes: 0          # 引用数（高价值互动）
    bookmarks: 0       # 书签数（收藏价值）
    link_clicks: 0     # 链接点击
    profile_visits: 0  # 个人主页访问（涨粉潜力）
    new_followers: 0   # 新增关注
    engagement_rate: 0% # 互动率 = (likes+replies+reposts)/impressions
  d7:
    # ... 同上
```

**关键洞察指标**：
- `engagement_rate`（互动率）：>5% 优秀，反映内容共鸣度
- `quotes/reposts`（引用占比）：引用比转发更有价值，说明内容激发讨论
- `bookmarks/impressions`（书签率）：反映干货属性
- `new_followers/impressions`（涨粉率）：反映账号吸引力

---

### 小红书

```yaml
xiaohongshu:
  d1:
    views: 0           # 观看数（曝光后点击进入）
    likes: 0           # 点赞
    comments: 0        # 评论
    favorites: 0       # 收藏（核心指标，小红书权重高）
    shares: 0          # 分享
    new_followers: 0   # 涨粉数

    # 五维图数据（从创作者后台获取）
    pentagon:
      cover_ctr: 0%           # 封面点击率（封面吸引力）
      engagement_score: 0     # 互动数评分（0-100）
      follower_growth: 0      # 涨粉数评分（0-100）
      avg_watch_duration: 0s  # 平均观看时长（内容吸引力）
      content_richness: 0     # 内容丰富度评分（0-100）

    # 流量来源占比
    traffic_source:
      discover: 0%     # 发现页（算法推荐）
      search: 0%       # 搜索流量
      follow: 0%       # 关注流量
      other: 0%        # 其他

  d7:
    # ... 同上
```

**关键洞察指标**：
- `cover_ctr`（封面点击率）：直接反映封面质量，<3% 需优化封面
- `favorites/views`（收藏率）：小红书核心指标，>10% 优秀
- `avg_watch_duration`：图文笔记也有，反映内容是否让人愿意细看
- `discover` 占比：>60% 说明算法在推，内容符合平台调性
- `search` 占比：高搜索占比说明关键词/话题选得好

---

### LinkedIn

```yaml
linkedin:
  d1:
    impressions: 0     # 曝光数
    reactions: 0       # 反应总数（含各类表情）
    comments: 0        # 评论
    reposts: 0         # 转发
    clicks: 0          # 点击数
    engagement_rate: 0% # 互动率
  d7:
    # ... 同上
```

---

## 三、Metrics 文件模板

在文章目录下创建 `metrics.yaml`：

```yaml
# ~/Dev/obsidian/{账号文件夹}/articles/{日期}-{标题}/metrics.yaml
# 例如：~/Dev/obsidian/10_在悉尼和稀泥/articles/2026-01-15-职场真相/metrics.yaml

# === 发布信息 ===
published:
  wechat: 2026-01-15 20:00
  x: 2026-01-16 10:00
  xiaohongshu: 2026-01-16 12:00
  linkedin: 2026-01-16 14:00

# === 微信公众号 ===
wechat:
  d1:
    recorded_at: 2026-01-16 20:00
    reads:
    likes:
    comments:
    shares:
    favorites:
    read_rate:
    share_rate:
  d7:
    recorded_at: 2026-01-22 20:00
    reads:
    likes:
    comments:
    shares:
    favorites:

# === X (Twitter) ===
x:
  d1:
    recorded_at: 2026-01-17 10:00
    impressions:
    likes:
    replies:
    reposts:
    quotes:
    bookmarks:
    profile_visits:
    new_followers:
    engagement_rate:
  d7:
    recorded_at: 2026-01-23 10:00
    impressions:
    likes:
    replies:
    reposts:
    quotes:
    bookmarks:

# === 小红书 ===
xiaohongshu:
  d1:
    recorded_at: 2026-01-17 12:00
    views:
    likes:
    comments:
    favorites:
    shares:
    new_followers:
    pentagon:
      cover_ctr:
      engagement_score:
      follower_growth:
      avg_watch_duration:
      content_richness:
    traffic_source:
      discover:
      search:
      follow:
      other:
  d7:
    recorded_at: 2026-01-23 12:00
    views:
    likes:
    comments:
    favorites:
    shares:
    new_followers:
    pentagon:
      cover_ctr:
      engagement_score:
      follower_growth:
      avg_watch_duration:
      content_richness:

# === LinkedIn ===
linkedin:
  d1:
    recorded_at: 2026-01-17 14:00
    impressions:
    reactions:
    comments:
    reposts:
    clicks:
  d7:
    recorded_at: 2026-01-23 14:00
    impressions:
    reactions:
    comments:
    reposts:
    clicks:

# === 内容标签 ===
tags:
  topic: ""           # 主题：职场/AI/创业/育儿/...
  emotion: ""         # 情绪钩子：焦虑共鸣/希望激励/愤怒共情/好奇驱动/...
  format: ""          # 内容形式：原创观点/案例分析/方法论/故事/清单/...
  hook_type: ""       # 标题类型：反常识/数字/问句/痛点/争议/...

# === 表现分析 ===
# 详细分析框架见 review-guide.md
analysis:
  best_platform: ""
  worst_platform: ""

  # 各平台诊断
  diagnosis:
    wechat:
      rating:          # ⭐-⭐⭐⭐⭐⭐
      problem:         # 主要问题
      root_cause:      # 根本原因
    x:
      rating:
      problem:
      root_cause:
    xiaohongshu:
      rating:
      strength:        # 或优势
      reason:
    linkedin:
      rating:
      problem:
      root_cause:

  # 改善行动
  actions:
    immediate: []      # 下一篇立即应用
    experiment: []     # 待测试验证
    avoid: []          # 避免重复的错误

  # 值得写入 learned-patterns.md 的规律
  patterns_to_add: []

  # 旧格式字段（可选，保留兼容）
  what_worked: |
    # 什么起作用了？

  what_failed: |
    # 什么没起作用？

  learnings: |
    # 可复用的经验

  next_actions: |
    # 下一步行动（如：优化封面风格、调整发布时间等）
```

---

## 四、快速记录流程

### 自动创建

运行 `generate_platform_versions.py` 脚本时会**自动创建** `metrics.yaml`：

```bash
python scripts/generate_platform_versions.py ~/Dev/obsidian/{账号文件夹}/articles/{目录}/index.md
# 📊 Created: ~/Dev/obsidian/{账号文件夹}/articles/{目录}/metrics.yaml
```

如果 `metrics.yaml` 已存在，脚本不会覆盖。

### 步骤 1：发布时

填入 `published` 部分的发布时间。

### 步骤 2：D1 记录（发布后 24 小时）

1. 打开各平台创作者后台
2. 填入对应的 D1 数据
3. 记录 `recorded_at` 时间

### 步骤 3：D7 记录（可选）

同上，补充 D7 数据。

### 步骤 4：分析复盘

填写 `analysis` 部分，提取可复用经验。

---

## 五、数据驱动的选题优化

### 定期回顾

每月回顾所有文章的 metrics，寻找规律：

1. **高表现内容特征**
   - 什么话题表现好？
   - 什么标题类型点击率高？
   - 什么情绪钩子互动多？

2. **平台差异**
   - 同一内容在不同平台表现差异
   - 各平台的用户偏好

3. **时间规律**
   - 什么时间发布效果好？
   - D1 vs D7 增长曲线

### 输出 Learned Patterns

将数据洞察写入 `references/learned-patterns.md`：

```markdown
## 数据验证的规律

### [选题] 职场焦虑话题在微信表现最好

**数据支撑：**
- 《职场内卷真相》微信阅读 8500，X 曝光 12000
- 《程序员最坏的一年》微信阅读 12000，X 曝光 45000
- 平均微信阅读率 6.2%，高于账号均值 4.1%

**执行标准：**
- 职场焦虑类话题优先发微信
- 标题突出「真相」「内幕」等词

### [封面] 小红书封面用人物近景点击率更高

**数据支撑：**
- 人物近景封面平均 CTR 4.8%
- 纯文字封面平均 CTR 2.1%
- 风景/抽象封面平均 CTR 2.5%

**执行标准：**
- 小红书封面优先使用人物元素
- 避免纯文字或抽象设计
```

---

## 六、与 RLHF Loop 的整合

Metrics 数据可以作为 RLHF Loop 的补充信号源：

| 来源 | 信号类型 | 用途 |
|-----|---------|------|
| 用户即时反馈 | 主观偏好 | 优化写作风格、金句、结构 |
| 平台 Metrics | 客观表现 | 优化选题、标题、封面、发布策略 |

建议在 `rlhf-loop.md` 的 Episode 记录中增加 metrics 引用：

```yaml
- episode_id: ep_001
  # ... 原有字段
  metrics_ref: "10_在悉尼和稀泥/articles/2026-01-15-职场真相/metrics.yaml"
  platform_performance:
    best: wechat
    wechat_reads: 8500
    x_impressions: 45000
```

---

## 七、文件位置

```
~/Dev/obsidian/{账号文件夹}/articles/{日期}-{标题}/
├── index.md
├── wechat.md
├── x-cn.md
├── ...
└── metrics.yaml    # <-- 新增：数据记录文件
```

**账号文件夹映射：**

| 人设 | 账号文件夹 |
|------|-----------|
| `james-cn` | `10_在悉尼和稀泥` |
| `james-en` | `11_BuildWithJames` |
| `mom-reading-club` | `12_妈妈在读` |
