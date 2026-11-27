# GitHub 发布指南

## 第一步：创建 GitHub 仓库

1. 登录 GitHub
2. 点击右上角 `+` → `New repository`
3. 仓库名称：`chinese-viral-writer`
4. 描述：`中文长文爆款创作智能体，支持 RLHF 自进化`
5. 选择 `Public`
6. **不要** 勾选任何初始化选项
7. 点击 `Create repository`

## 第二步：推送代码

```bash
# 解压下载的 zip 文件
unzip chinese-viral-writer-github.zip
cd chinese-viral-writer-github

# 初始化 Git
git init
git add .
git commit -m "Initial commit: Chinese Viral Writer Skill"

# 连接远程仓库（替换 YOUR_USERNAME）
git remote add origin git@github.com:YOUR_USERNAME/chinese-viral-writer.git
git branch -M main
git push -u origin main
```

## 第三步：发布 Release（自动打包 .skill 文件）

```bash
# 创建版本标签
git tag v1.0.0
git push origin v1.0.0
```

推送标签后，GitHub Actions 会自动：
1. 打包 `.skill` 文件
2. 创建 Release
3. 附加下载链接

## 第四步：使用 Skill

### 方式 A：Claude Code 客户端

1. 进入 GitHub 仓库的 Releases 页面
2. 下载 `chinese-viral-writer.skill`
3. 打开 Claude Code → Settings → Skills
4. 拖入下载的文件

### 方式 B：Claude Code 命令行（项目级）

```bash
# 进入你的项目目录
cd your-project

# 创建 skills 目录
mkdir -p .claude/skills

# 克隆 skill（替换 YOUR_USERNAME）
git clone https://github.com/YOUR_USERNAME/chinese-viral-writer.git .claude/skills/chinese-viral-writer

# 或者用子模块（推荐，方便更新）
git submodule add https://github.com/YOUR_USERNAME/chinese-viral-writer.git .claude/skills/chinese-viral-writer
```

### 方式 C：全局安装

```bash
# 克隆到 Claude 全局 skills 目录
git clone https://github.com/YOUR_USERNAME/chinese-viral-writer.git ~/.claude/skills/chinese-viral-writer
```

## 第五步：验证安装

启动新的 Claude Code 对话，输入：

```
帮我写一篇关于独立开发者焦虑的文章
```

如果 skill 生效，Claude 会：
1. 先输出张力场、情绪扳机、众生相的战略规划
2. 等你确认后再写文章
3. 写完后主动收集反馈

## 更新 Skill

```bash
# 如果用子模块安装
cd your-project
git submodule update --remote .claude/skills/chinese-viral-writer

# 如果直接克隆
cd .claude/skills/chinese-viral-writer
git pull
```

## 迁移进化数据

进化数据存储在 `.viral-writer-evolution.yaml`。

跨项目迁移：
```bash
cp old-project/.viral-writer-evolution.yaml new-project/
```

## 常见问题

**Q: Skill 没有生效？**

确保：
1. skill 文件夹结构正确（`SKILL.md` 在根目录）
2. Claude Code 版本是最新的
3. 重启 Claude Code 对话

**Q: 进化数据丢失？**

检查 `.viral-writer-evolution.yaml` 是否存在。如果不存在，skill 会重新进入冷启动模式。

**Q: 想重置学习？**

删除 `.viral-writer-evolution.yaml` 或输入「重置进化」。
