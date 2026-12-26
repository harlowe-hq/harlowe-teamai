# 六套布局资料与选型

来源为 [Jack 分享的六个入口](https://x.com/Jackmudr/status/2136139188940710142)。每个入口只涵盖该体系的一部分。以下是选型与实施摘要。缺失的刻度和阈值应从所选版本的主题或官方配套文档核实，仍无定义时由内容需要决定并标为项目值。

| 体系和官方原文 | 优先场景 | 布局、对齐、层级与适配 |
|---|---|---|
| [Apple HIG · Layout](https://developer.apple.com/design/human-interface-guidelines/layout) | 苹果平台原生体验 | 使用系统布局引导与安全区，按阅读方向对齐，缩进表达从属，留白分组，逐步展开次要操作。随窗口、字号和方向调整，不把设备规格表当成 Web 断点。 |
| [Material 3 · Canonical layouts](https://m3.material.io/foundations/layout/canonical-examples/overview) | Android、多窗格应用 | 浏览集合用信息流网格，逐项查看用列表详情，主任务需上下文时用辅助窗格。按紧凑、中等、展开空间重排窗格，窄屏保留返回路径和选中状态。 |
| [Fluent 2 · Layout](https://fluent2.microsoft.design/layout) | 微软生态、办公界面 | 以 4px 为基础的间距阶梯含细调档位。列、栏距、外边距形成网格，12 列是可选结构。按内容选固定、流式或混合宽度，靠共同边缘稳定扫描顺序。 |
| [Carbon · Spacing](https://carbondesignsystem.com/building-blocks/foundations/spacing/overview) | 数据界面、密集工具 | 横向用网格，纵向可用 Stack。用 spacing-03/05/06 等档位表达 8/16/24px 的距离。断点处替换所引用的档位，保持基础值稳定。 |
| [Atlassian · Spacing](https://atlassian.design/foundations/spacing/) | 文档、团队协作和资源目录 | 8px 为 space.100，半档 4px、两倍 16px、三倍 24px。小间距关联图标与文字，大间距分隔任务区域。统一边缘后再检查图形的视觉中心。该页未规定项目列数和断点。 |
| [Ant Design · Layout](https://ant.design/docs/spec/layout) | 已采用 Ant 的企业后台 | 24 栅格分配表单、列表和侧栏。区间内固定栏距、列宽弹性变化。区分固定导航与流式主区，窄屏重排字段，实际断点沿用项目 Grid 主题。 |

先看已有组件和品牌，再看目标平台，最后按主要任务决定。不要为了使用某个刻度引入第二套组件库。例如现有 Ant 后台继续使用其 Grid 与主题，不能直接套用 TeamAI 目录的断点。
