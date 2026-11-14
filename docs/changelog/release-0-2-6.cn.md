# RKNN3 Center 0.2.6

[English](release-0-2-6.md)

这是首个记录在案的版本，记录 0.2.6 已实现的功能基线，不与缺少记录的更早版本比较。两个版本补丁同步工作区及派生版本值；以下能力概括集成后的源码，而非仅由这两个补丁新增的功能。不据此认定公开发布日期或平台验收结果。

## 桌面与 CLI

- Tauri 2 桌面提供概览、设备、模型、API 服务、应用和设置等插件页面。GUI 与 CLI 共用 Operation 契约，CLI 支持命令发现、可读输出和 `--json`，并兼容 `--output json`。参见 [CLI 输出](../cookbook/dev-cli-output.cn.md)。
- 原生目录选择，以及通过系统文件管理器打开已授权的存储目录；关于页面提供应用和 Runtime 版本。参见[桌面契约](../../crates/plugins/desktop/docs/api.cn.md)。
- 长耗时工作使用托管任务，支持进度、阶段、可用时的速度与预计剩余时间、取消，以及可观察的终态结果。参见[任务执行](../design/dev-managed-task-execution.cn.md)。

## 设备

- RK182x USB 与 PCIe 设备发现、手动重新枚举、自动监控和可配置刷新间隔。设备页面展示身份、连接方式、可用状态、固件，以及提供方能够上报的利用率、温度、内存和功耗等遥测信息。
- 逐核心内存信息，以及面向托管推理服务的独占设备租约，包括续约和服务停止或设备不可用后的清理。
- Runtime 不可用时仍可通过 SMI 发现设备；Runtime 数据依赖健康的安装。权限错误明确上报。参见[设备 API](../../crates/plugins/device/docs/api.cn.md)。

## 模型

- 合并联想和公开 `RKNNAI/RK182*` ModelScope 仓库的模型目录，支持持久目录缓存、后台刷新、来源与类型筛选、本地可用状态、芯片兼容性和结构化 Runtime 要求。ModelScope 选择最高的严格 `vX.Y.Z` 标签并隔离仓库错误；兼容性使用支持芯片元数据，并以仓库名称作为回退来源。
- 基于任务的模型下载，提供逐文件进度、速度与预计剩余时间、冲突检查、暂停与恢复、取消并删除、中断下载恢复、计划文件验证，以及可选 SHA-256 校验。ModelScope 下载保留选定的仓库、版本修订和模型路径。
- 扫描、验证、删除和打开配置模型根目录下的本地模型目录。按来源区分目录名，避免同名模型互相覆盖；正在下载的目录受到删除保护。参见[模型 API](../../crates/plugins/model/docs/api.cn.md) 和[提供方配置](../../crates/plugins/model/docs/setup.cn.md)。

## Runtime 与设置

- 持久化设置、模式校验与重置，可配置模型、日志和缓存位置，原生目录选择、Runtime 路径检测和只读版本信息。Linux ARM64 可将已有且可写的 `/userdata/models` 作为默认模型目录。
- RKNN3 Runtime 健康检查，以及通过前台托管任务执行随包提供且匹配目标的安装器，展示安装状态并支持失败后重试。本基线不提供在线 Runtime 下载、版本选择或 Runtime 更新。参见[设置 API](../../crates/plugins/settings/docs/api.cn.md)。

## 推理服务与应用

- RKLLM3 API 服务配置、完整本地 LLM/VLM 模型选择、所需设备分配、启动与停止、就绪检查、状态、服务地址和日志。停止、前置能力失效或宿主退出时清理自有进程和租约。参见 [RKLLM3 Server API](../../crates/plugins/rkllm3-server/docs/api.cn.md)。
- 随包提供兼容 llama.cpp 的代理及应用内嵌 Web UI，将推理转发给托管 RKLLM3 服务，并支持模型切换。Llama 插件管理代理的启停和状态；使用时需要可用的 RKLLM3 后端。参见 [Llama Server API](../../crates/plugins/application/docs/api.cn.md) 和[代理设计](../../crates/applications/llama-server/docs/design.cn.md)。
- 概览聚合设备、Runtime、API 服务和应用摘要，支持自动刷新并局部处理各提供方错误。参见[概览设计](../../crates/plugins/overview/docs/design.cn.md)。

## 目标与前置条件

- 构建与打包目标为 Windows x86_64 Setup EXE、Debian 12 x86_64 DEB 和 Debian 12 ARM64 DEB。安装包保留应用、网关、辅助进程、代理及私有依赖布局。Windows 需要 WebView2 Evergreen；Linux 需要声明的桌面库，GUI 使用需要图形会话。参见[打包流程](../cookbook/package-release.cn.md)。
- 设备功能需要适用的 RK182x 硬件和访问权限；推理需要兼容且完整的模型及健康 Runtime。模型下载需要网络、提供方访问条件和可用辅助进程。模型与 Center 安装包分开下载。
- 本功能记录与冷容器 CI、真实设备验证、干净目标上的安装、升级及卸载、签名和发布审批分别处理。发布验收遵循[发布证据路径](../../README.cn.md)。
