# TRUEODS 更新记录

[English](CHANGELOG.md) · **简体中文**

[产品主页](../README.zh-CN.md) · [快速上手](QUICKSTART.zh-CN.md) · [版本选择](EDITIONS.zh-CN.md) · [技术支持](SUPPORT.zh-CN.md)

### 2026-12-02 · 1.2.0（build 78）更新预览

- 新增可选 **RT Fidelity** 渲染模式，支持固定曝光的 360° 上下双目。基础版和分布式版均可单机运行，通过 **Render With Editor Closed** 启动，在 **Watch** 中查看两个阶段的进度。分布式版还可将 RT Fidelity 帧段分配给多台机器。
- **Deferred** 增加全景视图数量选项。增加视图数量可减少反射和光照中的噪点，同时会增加渲染耗时。
- 新增 **Smooth Fog Under MegaLights**。启用后，建议单独检查依赖体积阴影的镜头。

[查看机库、病房的测试画面和耗时](../README.zh-CN.md)

### 2026-10-13 — TrueODS 基础版在 Fab 上架

TrueODS 基础版现已在 Fab 上架，分布式渲染版也已开放购买。

[TrueODS 基础版](https://www.fab.com/listings/ad60562e-7897-46f6-995b-6e75639972fb) — **Personal：US$399.99** · [TrueODS Distributed（分布式渲染版）](https://www.fab.com/listings/c6178ce6-987a-4b29-9f55-033ed30df4bf) — **Personal：US$1,499.99**。

#### 发布范围说明

支持的引擎为 **Unreal Engine 5.7 与 5.8**，主要工作流为 **Windows 64 位编辑器、Movie Render Queue、DX12 / SM6、Deferred**。交付内容见商品页，兼容范围与已知限制见[常见问题](FAQ.zh-CN.md)。

文档中的功能介绍不等于所有硬件、场景、第三方插件或实验选项均已完成验证。未发布的实验功能不列为正式交付内容。技术问题可通过[支持说明](SUPPORT.zh-CN.md)联系。
