# Chinese Viral Writer Skill

中文长文爆款创作智能体，支持多平台发布和 RLHF 自进化。

## 功能

- **原创模式**：给定主题，使用「四维武器库」（哲学/心理学/传播学/社会学）创作 800-1500 字爆款长文
- **素材重构模式**：给定优质文章，进行深度改写重构，产出全新文章
- **AI 配图生成**：自动生成封面图、章节插图、信息图
- **多平台发布**：一键生成微信公众号、X Articles、LinkedIn、Substack、小红书（长文+短文）版本
- **RLHF 自进化**：根据你的反馈自动优化创作规则，越用越懂你

## 安装方式

### 方式一：Claude Code 客户端（推荐）

1. 下载 [chinese-viral-writer.skill](https://github.com/YOUR_USERNAME/chinese-viral-writer/releases/latest/download/chinese-viral-writer.skill)
2. 打开 Claude Code → Settings → Skills
3. 拖入 `.skill` 文件

### 方式二：Claude Code 命令行

```bash
# 克隆到本地
git clone https://github.com/YOUR_USERNAME/chinese-viral-writer.git ~/.claude/skills/chinese-viral-writer

# 或者作为子模块添加到你的项目
cd your-project
git submodule add https://github.com/YOUR_USERNAME/chinese-viral-writer.git .claude/skills/chinese-viral-writer
```

然后在项目根目录的 `CLAUDE.md` 中添加：

```markdown
## Skills

使用以下 skill 进行中文内容创作：

- 路径：.claude/skills/chinese-viral-writer/SKILL.md
```

### 方式三：直接引用（单项目）

在项目根目录创建 `.claude/skills/` 目录，将本仓库内容复制进去。

## 使用方式

### 原创模式

```
帮我写一篇关于 AI 焦虑的文章
```

### 素材重构模式

```
借鉴下面这篇文章，帮我重写一篇：

[粘贴原文]
```

## 完整创作流程

无论是原创模式还是素材重构模式，skill 会自动执行以下完整流程：

```
┌──────────────────────────────────────────────────────────────────────────┐
│                            完整创作流程                                    │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │ 第一阶段：战略规划                                                    │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  ① 加载 RLHF 进化状态（高分规则、探索模式检查）                            │
│       ↓                                                                   │
│  ② 输出战略方案（四维武器库）                                               │
│       • 哲学维度：意向性锚点、权力意志、框架劫持、镜像设计                   │
│       • 心理学维度：原型激活、认知偏误、需求层次、情绪触发                   │
│       • 传播学维度：AIDA 漏斗、社交货币、叙事传输                           │
│       • 社会学维度：社会认同、符号互动、文化资本                            │
│       ↓                                                                   │
│  ③ 等待用户确认战略                                                       │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │ 第二阶段：内容创作与评估循环                                          │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  ④ 执行创作，生成 800-1500 字草稿                                         │
│       ↓                                                                   │
│  ⑤ 调用 /content-eval 进行多维度评估        ←──────────┐                 │
│       ↓                                                 │                 │
│  ⑥ 综合评分 ≥ 9.0？                                     │                 │
│       │                                                 │                 │
│       ├── 是 → 通知用户确认 → 进入步骤⑦                │                 │
│       │                                                 │                 │
│       └── 否 → 改写次数 < 3？                           │                 │
│                    │                                    │                 │
│                    ├── 是 → 根据评估反馈改写 ───────────┘                 │
│                    │                                                      │
│                    └── 否 → 通知用户进行人工评估 → 用户确认后进入步骤⑦    │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │ 第三阶段：定稿与存储                                                  │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  ⑦ 将评估反馈纳入 RLHF 自进化系统（更新规则得分）                          │
│       ↓                                                                   │
│  ⑧ 确定最终章节结构（有章节 / 无章节）                                     │
│       ↓                                                                   │
│  ⑨ 保存元文章 → ~/Dev/obsidian/04_articles/{日期}-{标题}/index.md             │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │ 第四阶段：配图生成                                                    │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  ⑩ 生成图片提示词文件 → ~/Dev/obsidian/04_articles/{文章}/prompts.json       │
│       • 封面图提示词（4 个平台比例）                                       │
│       • 章节插图提示词（每章节一张）                                       │
│       • 信息图提示词（如有数据/概念）                                      │
│       ↓                                                                   │
│  ⑪ 调用 Gemini API 生成配图                                               │
│       $ python scripts/generate_images.py ~/Dev/obsidian/04_articles/{文章}/prompts.json │
│       ↓                                                                   │
│     保存到 → ~/Dev/obsidian/04_articles/{文章}/_attachments/                  │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │ 第五阶段：多平台版本生成                                              │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  ⑫ 生成多平台版本（自动插入配图）                                          │
│       • wechat.md          微信公众号（中文，含关注引导）                   │
│       • x-cn.md            X Articles（中文）                              │
│       • x-en.md            X Articles（英文翻译）                          │
│       • linkedin.md        LinkedIn（基于英文版）                          │
│       • xhs-long.md        小红书长文（800-1200 字，供图片生成）            │
│       • xhs-short.txt      小红书短文（≤500 字纯文本）                     │
│       ↓                                                                   │
│  ⑬ 生成传播素材 → ~/Dev/obsidian/04_articles/{文章}/promotion.md             │
│       • 文章摘要（120 字）                                                 │
│       • 朋友圈分享文案                                                     │
│       • LinkedIn 分享文案（英文）                                          │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │ 第六阶段：一键发布（可选）                                            │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  ⑭ 发布到微信公众号（两步流程）                                            │
│       步骤 A：排版格式化                                                  │
│       $ /wechat-article-formatter                                         │
│       • 将 Markdown 转换为微信适配的 HTML 格式                            │
│       • 来源：github.com/iamzifei/wechat-article-formatter-skill          │
│       ↓                                                                   │
│       步骤 B：发布到草稿箱                                                │
│       $ /wechat-article-publisher                                         │
│       • 将 HTML 文章发布到公众号草稿箱                                    │
│       • 来源：github.com/iamzifei/wechat-article-publisher-skill          │
│       ↓                                                                   │
│  ⑮ 发布到 X Articles                                                      │
│       $ /x-article-publisher                                              │
│       • 自动打开浏览器，填充标题、正文、封面图                             │
│       • 来源：github.com/wshuyi/x-article-publisher-skill                 │
│       ↓                                                                   │
│  ⑯ 发布到 LinkedIn Articles                                               │
│       $ /linkedin-article-publisher                                       │
│       • 自动打开浏览器，填充标题、正文、封面图                             │
│       • 来源：github.com/iamzifei/linkedin-article-publisher-skill        │
│       ↓                                                                   │
│  ⑰ 发布到 Substack                                                        │
│       $ /substack-publisher                                               │
│       • 复用 X 英文长文发布到 Substack                                    │
│       • 来源：github.com/iamzifei/substack-publisher-skill                │
│       ↓                                                                   │
│  ⑱ 发布到小红书（两步流程）                                                │
│       步骤 A：生成卡片图片                                                │
│       $ /xiaohongshu-images                                               │
│       • 将文章转换为精美 HTML 页面，截图为 3:4 比例图片                    │
│       • 来源：github.com/iamzifei/xiaohongshu-images-skill                │
│       ↓                                                                   │
│       步骤 B：发布到小红书草稿箱                                           │
│       $ /xiaohongshu-publisher                                            │
│       • 上传图片和笔记内容到小红书草稿箱                                   │
│       • 来源：github.com/iamzifei/red-publisher-skill                     │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 依赖的第三方 Skills

| Skill                         | 用途                                   | 安装地址                                                     |
| ----------------------------- | -------------------------------------- | ------------------------------------------------------------ |
| `/content-eval`               | 内容多维度评估，输出评分和改进建议     | https://github.com/iamzifei/chinese-viral-editor             |
| `/wechat-article-formatter`   | 将 Markdown 转换为微信公众号 HTML 格式 | https://github.com/iamzifei/wechat-article-formatter-skill   |
| `/wechat-article-publisher`   | 发布文章到微信公众号草稿箱             | https://github.com/iamzifei/wechat-article-publisher-skill   |
| `/x-article-publisher`        | 一键发布到 X Articles                  | https://github.com/wshuyi/x-article-publisher-skill          |
| `/linkedin-article-publisher` | 一键发布到 LinkedIn Articles           | https://github.com/iamzifei/linkedin-article-publisher-skill |
| `/substack-publisher`         | 发布文章到 Substack                    | https://github.com/iamzifei/substack-publisher-skill         |
| `/xiaohongshu-images`         | 生成小红书精美图片（3:4 比例截图）     | https://github.com/iamzifei/xiaohongshu-images-skill         |
| `/xiaohongshu-publisher`      | 发布图片和笔记到小红书草稿箱           | https://github.com/iamzifei/red-publisher-skill              |

### 文件输出结构

```
~/Dev/obsidian/04_articles/{YYYY-MM-DD}-{文章标题}/
├── index.md                            # 元文章（纯文本，无配图）
├── _attachments/                       # Obsidian 附件目录
│   ├── cover-wechat.png                # 微信封面 2.35:1
│   ├── cover-x.png                     # X 封面 3:1
│   ├── cover-xhs.png                   # 小红书封面 3:4
│   ├── cover-linkedin.png              # LinkedIn 封面 1.86:1
│   ├── section-01.png                  # 章节插图
│   ├── xhs-01.png                      # 小红书截图（由 /xiaohongshu-images 生成）
│   ├── xhs-02.png
│   └── ...
├── wechat.md                           # 微信公众号版本（含配图）
├── x-cn.md                             # X Articles 中文版（含配图）
├── x-en.md                             # X Articles 英文版（含配图）
├── linkedin.md                         # LinkedIn 版本（含配图）
├── xhs-short.txt                       # 小红书版本（≤500 字纯文本）
├── xhs-long.md                         # 小红书版本（800-1200 字，供图片生成）
├── xhs-preview.html                    # 小红书 HTML 预览页
├── prompts.json                        # 图片生成提示词
└── promotion.md                        # 传播素材
```

### 评估标准

| 评分                 | 处理方式                                   |
| -------------------- | ------------------------------------------ |
| ≥ 9.0                | 通知用户确认，进入配图和发布流程           |
| < 9.0（改写 < 3 次） | 根据评估反馈自动改写                       |
| < 9.0（改写 ≥ 3 次） | 通知用户进行人工评估，用户确认后进入下一步 |

### 生成配图

```bash
# 设置 API Key
export GEMINI_API_KEY=your_key
# 获取方式：https://aistudio.google.com/app/apikey

# 生成配图
python scripts/generate_images.py ~/Dev/obsidian/04_articles/{目录}/prompts.json
```

### 多平台发布

```bash
# 生成所有平台版本
python scripts/generate_platform_versions.py ~/Dev/obsidian/04_articles/{目录}/article.md
```

| 平台            | 输出文件        | 格式     | 字数        | 用途          |
| --------------- | --------------- | -------- | ----------- | ------------- |
| 微信公众号      | `wechat.md`     | Markdown | 原文        | 直接发布      |
| X Articles 中文 | `x-cn.md`       | Markdown | 原文        | 直接发布      |
| X Articles 英文 | `x-en.md`       | Markdown | 原文        | 直接发布      |
| LinkedIn        | `linkedin.md`   | Markdown | 原文        | 直接发布      |
| Substack        | `x-en.md`       | Markdown | 原文        | 复用 X 英文版 |
| 小红书（简版）  | `xhs-short.txt` | 纯文本   | ≤500 字     | 文字发布      |
| 小红书（详版）  | `xhs-long.md`   | Markdown | 800-1200 字 | 图片生成      |

### 一键发布到平台

详见上方「完整创作流程」第六阶段和「依赖的第三方 Skills」表格。

**触发词：**

| 用户说                        | 系统操作                                                                              |
| ----------------------------- | ------------------------------------------------------------------------------------- |
| 「发布到微信」                | 自动执行两步：① `/wechat-article-formatter` 排版 → ② `/wechat-article-publisher` 发布 |
| 「发布到 X」                  | 调用 `/x-article-publisher`                                                           |
| 「发布到 LinkedIn」           | 调用 `/linkedin-article-publisher`                                                    |
| 「发布到 Substack」           | 调用 `/substack-publisher`                                                            |
| 「发布到小红书」              | 自动执行两步：① `/xiaohongshu-images` 生成图片 → ② `/xiaohongshu-publisher` 发布      |
| 「生成 X 短文」「写一条推文」 | 使用数据驱动模板生成高质量 X 短文（≤280 字符）                                        |

**手动分步调用（可选）：**

```bash
# 微信公众号（两步流程）
/wechat-article-formatter    # 第一步：排版格式化
/wechat-article-publisher    # 第二步：发布到草稿箱

# X Articles
/x-article-publisher

# LinkedIn Articles
/linkedin-article-publisher

# Substack
/substack-publisher

# 小红书（两步流程）
/xiaohongshu-images          # 第一步：生成 3:4 卡片图片
/xiaohongshu-publisher       # 第二步：发布到小红书草稿箱
```

### 生成 X 短文（推文）

基于 3,176 条推文数据分析，使用高分内容模板生成高质量 X 短文。

**触发方式：**

```
# 直接生成 X 短文
生成 X 短文

# 指定主题
写一条推文，关于程序员创业

# 基于已有文章生成短文版本
根据这篇文章生成一条推文
```

**四种高分内容模板：**

| 模板       | 平均分 | 适用场景           |
| ---------- | ------ | ------------------ |
| 亲历教训型 | 400+   | 踩坑经历、成功案例 |
| 观察吐槽型 | 350+   | 日常观察、行业吐槽 |
| 框架方法型 | 280+   | 分享方法、工具推荐 |
| 认知颠覆型 | 300+   | 挑战常规、反向思考 |

**黄金公式：** `个人经历 × 具体细节 × 普适洞察 = 高质量内容`

**输出文件：** `~/Dev/obsidian/04_articles/{日期}-{主题}/x-post.txt`

详细模板和自检清单请参考 `SKILL.md` 中的「X 短文变体生成流程」部分。

### 生成小红书精美图片并发布

使用 `/xiaohongshu-images` 和 `/xiaohongshu-publisher` skills 完成小红书内容的完整发布流程：

```bash
# 调用方式（在 Claude Code 中）
# 第一步：生成精美图片
/xiaohongshu-images /path/to/xhs-long.md

# 第二步：发布到小红书草稿箱
/xiaohongshu-publisher
```

**功能说明：**

**`/xiaohongshu-images`（图片生成）：**

1. **AI 封面图生成** - 使用 Gemini API 根据文章主题生成 New Yorker 风格手绘插图
2. **精美 HTML 排版** - 深色渐变背景 + 奶油色卡片 + 高亮金句
3. **3:4 比例截图** - 自动分割为多张适合小红书的图片

**`/xiaohongshu-publisher`（发布工具）：**

1. **QR 码登录** - 自动检测登录页面并提示扫描
2. **批量图片上传** - 支持一次性上传 1-18 张图片
3. **内容解析** - 从 Markdown 提取标题、内容和标签
4. **草稿管理** - 默认保存为草稿，支持直接发布

**输出结构：**（扁平化，在文章目录内）

```
~/Dev/obsidian/04_articles/{日期}-{标题}/
├── xhs-preview.html     # 精美排版的 HTML 页面
└── _attachments/
    ├── cover-xhs.png    # AI 生成的封面图
    ├── xhs-01.png       # 第1张截图（封面+开头）
    ├── xhs-02.png       # 第2张截图
    └── ...              # 更多截图（按内容长度）
```

**完整发布流程：**

1. 先生成小红书文章变体（`xhs-long.md`，800-1200 字）
2. 调用 `/xiaohongshu-images` 生成精美卡片图片
3. 调用 `/xiaohongshu-publisher` 发布到小红书草稿箱
4. 按提示扫描 QR 码登录（如需要）
5. 在小红书 App 中预览、编辑并发布

**环境配置：**

```bash
# 在 ~/.claude/skills/xiaohongshu-images/.env 中配置
GEMINI_API_KEY=your_gemini_api_key
# 获取地址：https://aistudio.google.com/app/apikey
```

**安装 `/xiaohongshu-publisher`：**

```bash
cd ~/.claude/skills
git clone https://github.com/iamzifei/red-publisher-skill xiaohongshu-publisher
```

### 传播素材

生成的 `promotion.md` 包含：

- **文章摘要**（120 字以内）
- **朋友圈分享文案**（中文）
- **LinkedIn 分享文案**（英文，含 hashtag）

## RLHF 自进化系统

### 自动化管理脚本

```bash
# 初始化规则库
python scripts/rlhf_manager.py init

# 开始新创作
python scripts/rlhf_manager.py start-episode --mode 原创 --topic "AI焦虑"

# 记录反馈 (signal: 1.0=表扬, 0.5=采用, 0.0=小改, -0.5=大改, -1.0=批评)
python scripts/rlhf_manager.py record-feedback rule_001 1.0 --comment "金句很好"

# 完成并更新得分
python scripts/rlhf_manager.py complete-episode

# 查看进化报告
python scripts/rlhf_manager.py report

# 整合规则
python scripts/rlhf_manager.py consolidate
```

### 进化控制命令

| 命令     | 作用                   |
| -------- | ---------------------- |
| 进化报告 | 查看当前规则得分和建议 |
| A/B 测试 | 下次生成两个版本供选择 |
| 探索模式 | 尝试低置信规则         |
| 整合规则 | 立即执行规则整合优化   |
| 导出规则 | 输出可迁移的规则文件   |
| 重置进化 | 清空学习数据           |

## RLHF 自动化管理

使用 `scripts/rlhf_manager.py` 自动管理 RLHF 循环：

```bash
# 初始化规则库
python scripts/rlhf_manager.py init

# 查看所有命令
python scripts/rlhf_manager.py --help
```

### 新文章创作流程

```bash
# 1. 开始创作
python scripts/rlhf_manager.py start-episode --mode 原创 --topic "AI焦虑"

# 2. Claude 生成文章后，记录反馈
python scripts/rlhf_manager.py record-feedback rule_001 1.0 --comment "张力场好"

# 3. 完成并更新规则得分
python scripts/rlhf_manager.py complete-episode

# 4. 查看进化报告
python scripts/rlhf_manager.py report
```

### 历史文章导入

```bash
# 列出所有历史文章
python scripts/rlhf_manager.py list-articles

# 导入文章并记录反馈
python scripts/rlhf_manager.py import-episode articles/2026-example.md
python scripts/rlhf_manager.py record-feedback rule_001 1.0
python scripts/rlhf_manager.py complete-episode
```

### 反馈信号

| 信号 | 值   | 含义         |
| ---- | ---- | ------------ |
| 表扬 | 1.0  | 「这里好」   |
| 采用 | 0.5  | 无修改直接用 |
| 小改 | 0.0  | 修改 1-2 轮  |
| 大改 | -0.5 | 修改 3+ 轮   |
| 批评 | -1.0 | 「这里不行」 |

## 进化数据

使用过程中，skill 会在 `references/evolution-state.yaml` 存储学习记录。

这个文件：

- 记录了你的偏好和反馈
- 越用越精准
- 可以跨项目迁移（使用 `export` 命令导出）

## 文件结构

```
chinese-viral-writer/
├── SKILL.md                          # 主控文件
├── scripts/
│   ├── rlhf_manager.py               # RLHF 自动化管理脚本
│   ├── generate_images_openrouter.py # 配图生成（OpenRouter）
│   ├── generate_images_simple.py     # 配图生成（Gemini）
│   └── generate_platform_versions.py # 多平台版本生成
├── ~/Dev/obsidian/04_articles/          # 元文章和多平台版本输出
└── references/
    ├── core-methodology.md           # 四维武器库完整方法论（核心）
    ├── methodology.md                # 张力共鸣法详解
    ├── philosophy-weapons.md         # 哲学武器库详解（八大认知劫持机制）
    ├── interdisciplinary-weapons.md  # 跨学科武器库（新闻学/商科/艺术）
    ├── style-rules.md                # 写作风格铁律
    ├── reconstruction.md             # 素材重构方法论
    ├── platform-formats.md           # 多平台发布规范
    ├── output-format.md              # 输出规范
    ├── image-prompts.md              # 配图提示词规范
    ├── rlhf-loop.md                  # RLHF 自进化系统
    ├── feedback-system.md            # 反馈处理系统
    ├── learned-patterns.md           # 学习记录模板
    └── evolution-state.yaml          # 进化状态文件
```

## 核心方法论：四维武器库

创作时同时部署四大学科视角，形成完整的认知劫持体系。

详见 `references/core-methodology.md`

### 四维协同

| 维度       | 核心功能   | 关键问题                     |
| ---------- | ---------- | ---------------------------- |
| **哲学**   | 认知劫持层 | 如何让读者无法停止阅读？     |
| **心理学** | 情绪触发层 | 如何精准激发读者的情绪反应？ |
| **传播学** | 分享驱动层 | 如何让读者主动传播你的内容？ |
| **社会学** | 身份认同层 | 如何让读者在内容中看到自己？ |

### 哲学维度（八大认知劫持机制）

| 哲学家         | 机制             | 核心作用                           |
| -------------- | ---------------- | ---------------------------------- |
| **胡塞尔**     | 意向性           | 精准定位唤起读者注意力的「某物」   |
| **海德格尔**   | 上手状态         | 让阅读成为无意识的、流畅的体验     |
| **尼采**       | 权力意志         | 激发优越感或反驳冲动               |
| **福柯**       | 话语权力         | 用你的叙事框架替换读者的思维框架   |
| **列维纳斯**   | 他者的面容       | 让读者产生「这就是我」的瞬间认同   |
| **维特根斯坦** | 语言游戏         | 同一思想可用无限种语言方式重新表达 |
| **斯多葛**     | 控制二分法       | 将焦虑从不可控转移到可控           |
| **荣格**       | 原型与集体无意识 | 激活读者内心深处的原型叙事         |

### 心理学维度

- **荣格原型**：12 种人格原型（英雄、叛逆者、智者、探险家等）
- **认知偏误**：15 种可利用的心理机制（锚定效应、损失厌恶、确认偏误等）
- **马斯洛需求**：五层需求层次，触及越底层情绪越强烈
- **情绪触发器**：12 种情绪及唤醒度（愤怒、恐惧、敬畏等高传播情绪）

### 传播学维度

- **AIDA 模型**：Attention → Interest → Desire → Action
- **框架理论**：问题定义、归因、对比、时间框架
- **叙事传输**：角色认同、情节悬念、场景沉浸
- **张力-释放**：情绪曲线设计
- **社交货币**：六种货币类型（洞察、态度、资讯、实用、情感、身份）

### 社会学维度

- **社会认同**：「我们」vs「他们」的群体划分
- **社会比较**：向上/向下/平行比较
- **符号互动**：概念命名、重新定义
- **文化资本**：品味、知识、身份标识

## 创作者心法：活人感方法论

> 来源：数字生命卡兹克 - 三年内容创作经验总结

详见 `references/creator-mindset.md`

### 核心理念

在 AI 可以一分钟生成一万字的今天，内容创作者的价值是什么？**活人感**——你的情感、偏见、成长、笨拙在文字里的自然流露。

### 心法三原则

| 原则              | 核心问题                             | 行动指南                          |
| ----------------- | ------------------------------------ | --------------------------------- |
| **活人感**        | 这篇内容有「只有我才能写」的东西吗？ | 融入个人经历、真实情感、独特视角  |
| **真诚**          | 我愿意为每一个字负责吗？             | 可以不写，但绝不欺骗              |
| **价值观 > 流量** | 这个选题符合我的价值观吗？           | 不符合就不追，长期品牌 > 短期数据 |

### 选题交集模型

```
好选题 = 你的专业领域 ∩ 读者的普遍兴趣 ∩ 当下的时间节点
```

| 要素         | 自检问题                                  |
| ------------ | ----------------------------------------- |
| **专业领域** | 我对这个话题的研究深度超过 90% 的读者吗？ |
| **读者兴趣** | 这个话题触及读者的哪个需求层次？          |
| **时间节点** | 为什么是现在写？有什么时效性钩子？        |

### HKR 内容评判原则

| 维度  | 全称             | 理想读者反应               |
| ----- | ---------------- | -------------------------- |
| **H** | Hook / Happiness | 「卧槽，还有这种事？」     |
| **K** | Knowledge        | 「原来是这样，学到了」     |
| **R** | Resonance        | 「对对对，我也是这么想的」 |

**评判标准：** 三者兼备 = 优秀，至少两样 = 及格，只占一样 = 警惕，一样都没 = 别发

### 读者画像

把你的读者想象成：**聪明、有钱、但很忙的人**

- **聪明** → 不讲废话，把复杂的事讲清楚
- **有钱（选择多）** → 对得起他的机会成本
- **很忙** → 结构清晰，一目十行也能有收获

### 与四维武器库的整合

| 心法要素 | 对应四维            | 整合方式                       |
| -------- | ------------------- | ------------------------------ |
| 活人感   | 社会学 - 身份认同   | 让读者在内容中看到「真实的你」 |
| 选题交集 | 战略输出第一步      | 六轨并行新增「选题验证」环节   |
| HKR 原则 | 传播学 - AIDA       | 内容评估循环新增 HKR 自检      |
| 故事思维 | 叙事传输 + 荣格原型 | 冲突→探索→发现→高潮→结局       |

## License

MIT
