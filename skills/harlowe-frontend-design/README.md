# Harlowe 前端设计 Skill

用 Codex 新建或修改网页时，先统一设计规范，再实际查看手机、平板和电脑上的页面效果。已有品牌和组件库优先沿用。新项目可参考[六套设计体系](references/systems.md)选型。

## 1. 优先通过 TeamAI 同步

已接入 TeamAI 的同事，在对应项目中打开 Codex，发送以下指令即可。

```text
/teamai 帮我同步最新团队资源，并确认 harlowe-frontend-design 可用。
```

也可以在已接入的项目目录运行 `teamai pull`。同步后**重新开启 Codex 会话**，输入 `$` 搜索 `harlowe-frontend-design`。如果找不到，运行 `teamai list skills` 检查同步列表，再用 `teamai doctor` 排查配置。

### 尚未接入 TeamAI

建议先按[团队仓库的接入说明](../../README.md#2-需要自动同步的同事接入-teamai)完成配置，再按上面的方式同步。

如果只想单独安装这个 Skill，可[下载 ZIP](https://github.com/harlowe-hq/harlowe-teamai/raw/refs/heads/main/downloads/harlowe-frontend-design.zip)，解压后将直接包含 `SKILL.md` 的 `harlowe-frontend-design` 文件夹放入 `~/.agents/skills/`，再开启新会话。手动安装的版本需要自行更新。

## 2. 复制示例到目标项目

```text
使用 $harlowe-frontend-design 优化当前项目的摄影灯产品详情页。保留品牌配色、产品文案、价格和购买逻辑。先读取 DESIGN.md，没有就创建。桌面端左侧放产品图，右侧放名称、价格、规格和购买按钮；手机端改为单列。统一间距、字号和按钮尺寸。在 375、768、1440px 下实际渲染并查看截图，修正错位、遮挡和横向溢出后重新截图。最后给我截图和修改清单，不要发布上线。
```

把页面名称和需求换成自己的即可。只想检查时，加上「只报告问题，不修改文件」。

## 3. 核对结果

查看项目根目录的 DESIGN.md、变更清单和各宽度截图。实际截图需要可运行的项目和浏览器。若页面需要登录或无法启动，请先解决访问问题再复测。

如希望同一项目以后持续执行，可发送「请把每次改前端前读取 DESIGN.md、调用 $harlowe-frontend-design、完成后截图修正的要求写入本项目根目录 AGENTS.md，保留原有规则。」

[查看完整执行流程](SKILL.md)
