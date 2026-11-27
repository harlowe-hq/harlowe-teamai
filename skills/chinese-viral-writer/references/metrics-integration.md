# 历史数据整合指南

本文件定义如何在各 skill 中整合历史 metrics 数据，实现数据驱动的内容创作与评估。

---

## 一、数据架构

### 数据存储位置

```
~/Dev/obsidian/
├── 10_在悉尼和稀泥/articles/        # james-cn 账号
│   ├── {date}-{title}/              # 单篇文章目录
│   │   ├── index.md                 # 原始内容
│   │   ├── metrics.yaml             # 📊 数据记录
│   │   └── ...                      # 各平台版本
│   └── ...
├── 11_BuildWithJames/articles/      # james-en 账号
│   └── ...
├── 12_妈妈在读/articles/            # mom-reading-club 账号
│   └── ...
```

### 账号文件夹映射

| 人设 | 账号文件夹 |
|------|-----------|
| `james-cn` | `10_在悉尼和稀泥` |
| `james-en` | `11_BuildWithJames` |
| `mom-reading-club` | `12_妈妈在读` |

### metrics.yaml 核心字段

```yaml
# 平台指标（用于计算基准）
xiaohongshu:
  d1:
    views: 150
    likes: 37
    comments: 2
    favorites: 22
    pentagon:
      cover_ctr: 12.3%

# 内容标签（用于模式分析）
tags:
  topic: "女性成长"
  emotion: "希望激励"
  format: "原创观点"
  hook_type: "身份共情"

# 表现分析（用于规律提取）
analysis:
  best_platform: xiaohongshu
  what_worked: "..."
  what_failed: "..."
  patterns_to_add: [...]
```

---

## 二、数据读取方法

### Step 1：定位账号目录

```bash
# 根据账号文件夹定位
~/Dev/obsidian/{账号文件夹}/articles/
# 例如：~/Dev/obsidian/10_在悉尼和稀泥/articles/
```

### Step 2：扫描 metrics 文件

```bash
# Glob 模式
Glob: ~/Dev/obsidian/{账号文件夹}/articles/**/metrics.yaml
# 例如：~/Dev/obsidian/12_妈妈在读/articles/**/metrics.yaml
```

### Step 3：解析 YAML 数据

对每个 metrics.yaml 文件：
1. 提取各平台 d1 数据
2. 提取 tags 标签
3. 提取 analysis 分析（如有）

---

## 三、数据整合输出

### 平台基准计算

```yaml
platform_benchmarks:
  {platform}:
    sample_count: N
    avg_views: X
    avg_likes: X
    avg_favorites: X
    avg_cover_ctr: X%
    avg_engagement_rate: X%
    best_article:
      title: "..."
      engagement_rate: X%
    worst_article:
      title: "..."
      engagement_rate: X%
```

计算公式：
- `avg_engagement_rate` = (likes + comments + favorites) / views × 100%
- 所有平均值取 d1 数据的算术平均

### 内容元素效果分析

```yaml
element_analysis:
  topic_performance:
    "{topic}":
      count: N           # 使用次数
      avg_engagement: X% # 平均互动率
      rank: N            # 排名

  hook_type_performance:
    "{hook_type}":
      count: N
      avg_ctr: X%        # 封面点击率（小红书）
      rank: N

  emotion_performance:
    "{emotion}":
      count: N
      avg_engagement: X%
      rank: N
```

### 成功/失败模式

```yaml
patterns:
  high_performing:   # 互动率 > 平均值 × 1.5
    - topic: "..."
      hook_type: "..."
      emotion: "..."
      avg_engagement: X%

  low_performing:    # 互动率 < 平均值 × 0.5
    - topic: "..."
      hook_type: "..."
      emotion: "..."
      avg_engagement: X%
```

---

## 四、各 Skill 应用方式

### find-topic（选题调研）

**应用时机**：Phase 0.5（初始化后）

**应用方式**：
1. 展示历史数据洞察摘要
2. 在选题评分中增加「历史验证度」维度（权重 10%）
3. 优先推荐历史高表现组合
4. 预警历史低表现组合

### content-eval（内容评估）

**应用时机**：评估开始时

**应用方式**：
1. 用历史基准校准「互动潜力」评分
2. 新增「历史模式匹配」检查
3. 对低表现组合发出风险预警

### chinese-viral-writer（内容创作）

**应用时机**：创作开始时

**应用方式**：
1. 根据历史数据推荐选题/钩子/情绪组合
2. 参考历史最佳文章的结构
3. 生成内容时标注选择依据和预期表现

---

## 五、数据更新流程

### 发布后记录

1. 发布文章后 24 小时，填写 `metrics.yaml` 的 d1 数据
2. 填写 `tags` 标签
3. 可选：7 天后补充 d7 数据

### 复盘后更新

1. 使用 `review-guide.md` 进行复盘
2. 填写 `analysis` 部分
3. 如发现可复用规律，写入 `learned-patterns.md`

### 数据自动刷新

每次使用 skill 时会自动读取最新数据，无需手动刷新。

---

## 六、示例：mom-reading-club 数据整合

### 原始数据（3 篇文章）

| 文章 | 小红书 views | likes | favorites | cover_ctr | 话题 | 钩子 |
|-----|-------------|-------|-----------|-----------|------|------|
| 马斯克奇点之年 | 42 | 1 | 0 | - | AI/科技 | 预言型 |
| 当了妈妈后最该成长的是自己 | 150 | 37 | 22 | 12.3% | 女性成长 | 身份共情 |
| 思考快与慢 | 225 | 3 | 1 | 13.9% | 认知/读书 | 信息差 |

### 整合输出

```yaml
platform_benchmarks:
  xiaohongshu:
    sample_count: 3
    avg_views: 139
    avg_likes: 13.7
    avg_favorites: 7.7
    avg_engagement_rate: 15.2%
    best_article:
      title: "当了妈妈后最该成长的是自己"
      engagement_rate: 39.3%

element_analysis:
  topic_performance:
    "女性成长": { count: 1, avg_engagement: 39.3%, rank: 1 }
    "认知/读书": { count: 1, avg_engagement: 1.8%, rank: 2 }
    "AI/科技": { count: 1, avg_engagement: 2.4%, rank: 3 }

patterns:
  high_performing:
    - topic: "女性成长"
      hook_type: "身份共情"
      emotion: "希望激励"
      avg_engagement: 39.3%

  low_performing:
    - topic: "AI/科技"
      hook_type: "预言型"
      avg_engagement: 2.4%
```

### 选题建议

基于数据，为 mom-reading-club 推荐：

✅ **优先**：
- 话题：女性成长、认知升级
- 钩子：身份共情、情感共鸣
- 情绪：希望激励、温暖力量

⚠️ **谨慎**：
- 话题：AI/科技（除非与女性成长结合）
- 钩子：纯预言型（需要增加共情元素）

---

## 七、版本记录

| 版本 | 日期 | 更新内容 |
|-----|------|----------|
| v1.0 | 2026-01-24 | 初始版本，定义数据整合规范 |
