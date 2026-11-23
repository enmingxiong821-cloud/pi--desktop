# 资料整理发现

## 当前 Pi 1.3.0 本机文档已确认

- Skills 名称、描述和路径在启动发现；匹配任务后 Pi 才读取完整 SKILL.md。支持用户级、`~/.agents/skills` 及项目祖先目录中的 `.agents/skills`；模型可能漏选，`/skill:name` 可显式调用。
- Skills 与扩展可能包含可执行脚本/代码。项目 Skills 应显示来源并提示审查；扩展在 Pi 进程内运行，继承同一操作系统权限。
- MCP 用户配置位于用户 Pi 配置区，项目配置为 `.pi/mcp.json`；项目配置仅在 project trust 授予后读取，同名项目条目可覆盖/调整用户配置。
- Pi 对每个已启用 MCP 在会话启动时连接。`direct`、`deferred`、`codemode`、`hidden` 是工具暴露策略，不是 MCP 服务的懒启动开关。
- 可用项目级覆盖控制某个项目允许哪些服务器；临时动态注册需要 Pi 扩展 `registerMcpServer`，注册后服务器会连接。
- Pi 1.3.0 扩展 API 包含 `getAllTools`、`getActiveTools`、`setActiveTools`、`setModel` 与 `registerProvider`。`setModel()` 若缺少该 provider 凭据可返回 false；`registerProvider()` 运行时可注册供应商。
- 以上是读取 1.3.0 本机随包文档与类型声明的结果；没有运行 Skills/MCP 或测试扩展 bridge。

## 当前项目现状

- 原型仅为浏览器静态页面；未启动 Pi、PTY、模型请求或 MCP。
- Node 24.18.0 可用；Pi 1.3.0 已安装但未在 PATH；实际版本由 Pi launcher 的 `--version` 读取。
- 已有单元及 Playwright 浏览器测试只证明对应原型逻辑，不证明桌面运行时。
- 1420/2420 只是旧诊断候选，尚未完成所有项目 README/活跃监听端口的唯一性确认，也未正式分配。Electron IPC 若不启 HTTP 服务，可不需要应用端口。

## 已处理的文档一致性问题

- 调研文档已标注为历史底稿，原生终端优先/Electron 的已定选择以主蓝图为准。
- 续接入口已改成资料交接，不再要求 Crow5 自动恢复编码。
- 项目级 Skills/MCP 自主调用已纳入蓝图、交接、决策和验收。
- 已补充 `setActiveTools()` 不阻断全部间接调用、trust 不隔离 OS 权限，以及 Skill 读取不证明工作流正确执行的边界。
