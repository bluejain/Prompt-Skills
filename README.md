# Blue Skills｜插件开发与提示词 Skill 合集

这是 Blue 的公开 Skill 仓库，用于整理可复用、可独立下载的 AI Agent 工作流。以后新增 Skill 将继续以独立文件夹收录。

## Skill 目录

| Skill | 功能 |
| --- | --- |
| [Maya 插件开发](./maya-tool-development/SKILL.md) | 从 Maya Python 脚本拆分、工具架持久安装到覆盖升级和回调清理。每次必须同时交付一键安装 ZIP 与单文件直跑 .py，并分别验证。 |
| [原画转3D模型](./concept-to-3d-model/) | 将概念原画转换为雕刻灰模、成品渲染、作品集三视图及建模参考三视图，支持局部返修和提示词输出。 |
| [concept-to-3d-prompts](./concept-to-3d-prompts/) | 概念图转3D四版提示词，分析原画适配1灰模2成品3三视图4 A-Pose，由Muse生成。 |

## Maya 插件开发

将 [maya-tool-development](./maya-tool-development/) 整个目录放入 Agent 的技能目录。开发或维护工具时说明 Maya 版本、目标操作及验收条件。例如，“使用 maya-tool-development 更新现有工具，保留面板与用户设置，验证重复安装和重启，交付安装包及直跑脚本。”

需要直接使用工具，请访问 [Blue Maya 插件合集](https://github.com/bluejain/Maya-Plugins)。

## 使用方法

1. 打开需要的 Skill 文件夹，下载完整文件夹（包括 `SKILL.md` 及其配套文件）。
2. 将文件夹导入支持 Agent Skills 的工具，或在 Agent 中读取 `SKILL.md` 并按其中工作流执行。
3. 为原画转3D模型提供原画或概念图，并指定生成渲染、提示词或需要的版本。

所有 Skill 保持独立目录，便于分别下载、使用和后续更新。
