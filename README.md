[![Fuxin Liu · Senior .NET Engineer](assets/hero.svg)](https://axinyp.github.io/)

# 刘富鑫 · Axinyp

我用 **C# 和 WPF** 开发零售收银台与智能终端，也在研究如何让 AI 参与长期项目：先界定改动范围，再用测试和代码证据检查结果。

<a href="https://axinyp.github.io/?view=hr"><img src="assets/hr.svg" width="32%" alt="HR 视角：职业经历"></a> <a href="https://axinyp.github.io/?view=engineer"><img src="assets/engineer.svg" width="32%" alt="技术面试官：工程案例"></a> <a href="https://axinyp.github.io/?view=ai"><img src="assets/ai.svg" width="32%" alt="AI 工程实践"></a>

[English portfolio](https://axinyp.github.io/en.html) · [体验模拟收银台](https://axinyp.github.io/#demo) · [Gitee](https://gitee.com/lfuxin)

## 精选项目

<a href="https://github.com/Axinyp/StellarDraw"><img src="assets/StellarDraw.svg" width="32%" alt="StellarDraw"></a> <a href="https://github.com/Axinyp/ComR"><img src="assets/ComR.svg" width="32%" alt="ComR"></a> <a href="https://github.com/Axinyp/LaseHMI"><img src="assets/LaseHMI.svg" width="32%" alt="LaseHMI"></a>

- **[StellarDraw](https://github.com/Axinyp/StellarDraw)** · 将白板客户端与通用 WPF 框架分开演进，管理模块和插件的生命周期。
- **[ComR](https://github.com/Axinyp/ComR)** · 通过局域网调试现场串口，让只识别本地 COM 口的工具也能接入。
- **[LaseHMI](https://github.com/Axinyp/LaseHMI)** · 用模拟设备演示激光打标、操作确认与报警处理。

## AI 工程实践

![界定修改范围 → AI 辅助实现 → 测试与证据检查 → 人工审查](assets/workflow.svg)

**调用方取消等待，插件就能立即释放资源吗？** 在 StellarDraw 中，我把调用方等待和底层卸载分开，补充了任务与回调仍在运行时的测试。可以先在交互实验里尝试不同条件，再对照实际代码。

[体验工程实验室](https://axinyp.github.io/?view=engineer#engineering) · [查看实现与测试](https://github.com/Axinyp/StellarDraw/commit/8890f543061a078416b4fa7789ce7ba341250b59) · [我的 AI 工具链](https://axinyp.github.io/?view=ai#tools)

## 技术栈

![C#、.NET、WPF、Rust、Redis、SignalR、MQTT、MCP、Agents](assets/stack.svg)

## 开源贡献

[![GitHub 贡献快照：79 次贡献，22 个活跃日](assets/activity.svg)](https://github.com/Axinyp?tab=overview&from=2026-06-22&to=2026-12-20)

GitHub 公开日历快照 · 2026 年 6 月 22 日至 12 月 20 日 · **79 次贡献，22 个活跃日**。下方为 Gitee 已合并 PR，单独列出。

- [SqlSugar !64](https://gitee.com/dotnetchina/SqlSugar/pulls/64) · 修复分表查询中日期格式化的多语言兼容问题。
- [Furion !858](https://gitee.com/dotnetchina/Furion/pulls/858) · 增加获取系统默认语言的入口。
