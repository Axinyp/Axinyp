# 刘富鑫 · Fuxin Liu

**高级 .NET 工程师** · 零售 POS / 智能终端 / AI 辅助软件工程

我用 C# 和 WPF 开发收银台与智能终端，也在探索一个问题：当 AI 参与长期项目时，怎样让下一次改动仍然遵守模块边界、经得起测试？

[交互式简历](https://axinyp.github.io/) · [English](https://axinyp.github.io/en.html) · [体验模拟收银台](https://axinyp.github.io/#demo) · [Gitee](https://gitee.com/lfuxin)

## 一个值得追问的细节

**调用方取消等待，是否意味着可以立即释放插件资源？** 在 StellarDraw 中，我把调用方等待和底层卸载流程分开，并用测试覆盖仍有任务和回调在运行的情况。[查看实现与测试 →](https://github.com/Axinyp/StellarDraw/commit/8890f543061a078416b4fa7789ce7ba341250b59)

## 精选项目

| 项目 | 工程问题 |
| --- | --- |
| [StellarDraw](https://github.com/Axinyp/StellarDraw) · C# | 将白板客户端和通用 WPF 框架分开演进，管理模块与插件生命周期。 |
| [ComR](https://github.com/Axinyp/ComR) · Rust | 通过局域网调试现场串口，让只支持本地 COM 口的工具也能接入。 |
| [LaseHMI](https://github.com/Axinyp/LaseHMI) · WPF | 用模拟设备演示激光打标流程、操作确认与报警处理。 |

## 已合并的上游贡献

- [SqlSugar !64](https://gitee.com/dotnetchina/SqlSugar/pulls/64) · 修复分表查询中的日期格式多语言兼容问题。
- [Furion !858](https://gitee.com/dotnetchina/Furion/pulls/858) · 增加获取系统默认语言的入口。
