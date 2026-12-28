# Harlowe 前端设计 Skill

用 Codex 新建或修改网页时，先统一设计规范，再实际查看手机、平板和电脑上的页面效果。已有品牌和组件库优先沿用。新项目可参考[六套设计体系](references/systems.md)选型。

## 1. 安装到 Codex

[下载 ZIP](https://github.com/harlowe-hq/harlowe-teamai/raw/refs/heads/main/downloads/harlowe-frontend-design.zip)，把文件作为附件交给桌面版 Codex，发送下面这句话。

```text
请将附件中的 harlowe-frontend-design 安装到我的个人 Skills 目录 ~/.agents/skills/harlowe-frontend-design/，保留 agents 和 references，确认 SKILL.md 直接位于该目录下。如果已有同名技能，请先告诉我，不要覆盖。
```

也可以手动解压，把直接包含 SKILL.md 的整个文件夹放进 ~/.agents/skills/。两种方式任选一种。打开目标前端项目，新建会话，输入 `$` 搜索 `harlowe-frontend-design`。若未出现，检查是否多套了一层目录，再重启 Codex。

## 2. 复制示例到目标项目

```text
使用 $harlowe-frontend-design 优化当前项目的摄影灯产品详情页。保留品牌配色、产品文案、价格和购买逻辑。先读取 DESIGN.md，没有就创建。桌面端左侧放产品图，右侧放名称、价格、规格和购买按钮；手机端改为单列。统一间距、字号和按钮尺寸。在 375、768、1440px 下实际渲染并查看截图，修正错位、遮挡和横向溢出后重新截图。最后给我截图和修改清单，不要发布上线。
```

把页面名称和需求换成自己的即可。只想检查时，加上「只报告问题，不修改文件」。

## 3. 核对结果

查看项目根目录的 DESIGN.md、变更清单和各宽度截图。实际截图需要可运行的项目和浏览器。若页面需要登录或无法启动，请先解决访问问题再复测。

如希望同一项目以后持续执行，可发送「请把每次改前端前读取 DESIGN.md、调用 $harlowe-frontend-design、完成后截图修正的要求写入本项目根目录 AGENTS.md，保留原有规则。」

[查看完整执行流程](SKILL.md)
