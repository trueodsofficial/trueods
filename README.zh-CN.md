![TRUEODS — 水晶双环主视觉](media/brand/trueods-v24.png)

# TRUEODS
### 360° 立体全景，每个方向都有正确立体视差

[English](README.md) · **简体中文**

为 Unreal Engine 制作高分辨率 **360° ODS 与 VR180 ODS 立体内容**。通过 Movie Render Queue 输出双眼图像序列，覆盖单机制作与多机协同渲染。

[样片下载](#样片下载) · [快速上手](docs/QUICKSTART.zh-CN.md) · [版本选择](docs/EDITIONS.zh-CN.md) · [常见问题](docs/FAQ.zh-CN.md) · [技术支持](docs/SUPPORT.zh-CN.md)

> **两版均已在 Fab 上架。** [TrueODS 基础版](https://www.fab.com/listings/ad60562e-7897-46f6-995b-6e75639972fb) — **Personal：US$399.99** · [TrueODS Distributed（分布式渲染版）](https://www.fab.com/listings/c6178ce6-987a-4b29-9f55-033ed30df4bf) — **Personal：US$1,499.99**。
>
> 支持 **Unreal Engine 5.7 与 5.8 · Windows 64 位 · Movie Render Queue**。

## 1.2.0 更新预览

**Deferred 配合 Lumen** 仍是高效渲染无缝立体全景的推荐工作流。8K 双目实测中，病房平均每帧 **1 分 53 秒**，机库 **2 分 31 秒**，每眼均为 8192 × 4096。两个场景各取一个双目帧，交替显示左眼和右眼。从前景人物相对背景的位移，可以看出立体视差。

![Deferred 配合 Lumen 渲染的病房和机库，各自交替显示同一帧的左右眼](media/showcase/1.2.0/lumen-stereo.zh.gif)

**RT Fidelity** 是 1.2.0 新增的可选渲染模式，支持 **360° 上下双目**。在机库和病房测试中，RT Fidelity 保留了接近 UE 内置 Path Tracing（128 采样）的画面细节。即使提高到 128 采样，机库后墙前的光雾和病房天花板上仍有可见的帧间闪动。RT Fidelity 在这两处更稳定，耗时约为其三分之一。

| 8K 双目序列 | Deferred 配合 Lumen | RT Fidelity | UE Path Tracing 128 采样 | UE Path Tracing 32 采样 |
| --- | ---: | ---: | ---: | ---: |
| 病房 | 1 分 53 秒 | 16 分 55 秒 | 55 分 30 秒 | 14 分 09 秒 |
| 机库 | 2 分 31 秒 | 14 分 06 秒 | 42 分 10 秒 | 10 分 56 秒 |

每帧耗时是完整作业耗时除以实际渲染的 28 帧，其中交付 24 帧。机库的 RT Fidelity 与 Path Tracing 测试使用单张 RTX 5090。

[病房全景与耗时](media/showcase/1.2.0/ward.zh.jpg) · [机库全景与耗时](media/showcase/1.2.0/hangar.zh.jpg) · [甲板全景中的无缝体积雾](media/showcase/1.2.0/dk-volumetrics.zh.jpg)

### 四种渲染设置的原速对比

每个镜头取连续 24 个双目帧，以原速 30 fps 播放。上方的完整左眼全景由四条竖幅原位拼成，从左至右依次为 **RT Fidelity**、**UE 内置路径追踪（128 采样）**、**Deferred（启用 Lumen）**、**UE 内置路径追踪（32 采样）**。四条画面逐帧同步，下方同时放大 RT Fidelity 和两档路径追踪的同一区域。

**机库 · 第 2503–2526 帧。** 留意后墙前雾层里的体积光。

![机库全景四条竖幅同步播放，下方放大雾中的光照](media/showcase/1.2.0/hangar-stability.zh.webp)

**机库局部 · 同一区域，四种渲染设置。** 四栏取自同一时刻、同一位置。原速播放这 24 帧时，可以沿着人物头顶的光束看到脚下的光斑，对照光照在连续帧中的变化。

![机库人物与灯束局部的四栏同步对比，从左到右为 RT Fidelity、128 采样路径追踪、启用 Lumen 的 Deferred、32 采样路径追踪](media/showcase/1.2.0/hangar-light-and-figures.zh.webp)

**病房 · 第 3800–3823 帧。** 镜头先正放再倒放，留意天花板上的明暗过渡。

![病房全景四条竖幅同步播放，下方放大天花板的光照](media/showcase/1.2.0/ward-stability.zh.webp)

感谢《Mulan2125》协助测试。[1.2.0 更新说明](docs/CHANGELOG.zh-CN.md)

## 四项渲染能力，两版共有

| 能力 | 解决什么问题 |
| :--- | :--- |
| **Lumen 下的正确立体视差** | 以往在 UE 中用 Lumen 渲染 360° 立体全景，很难让每个方向的立体视差都正确。TRUEODS 解决了这一点：环顾四周时，物体的纵深与尺度都真实可信。支持 360° ODS、VR180 ODS 及上下、左右双眼排列。 |
| **分钟级 8K 双眼渲染** | 单张显卡即可在分钟级完成一帧 8K 双眼 360° 立体画面，让高分辨率输出进入日常制作流程。 |
| **无缝体积渲染** | 室内外的体积效果在整个 360° 全景中连续呈现，没有拼接缝或方向交界处的明暗跳变。 |
| **线性 HDR 母版** | 输出 16 位半浮点 EXR 序列，用于调色与合成，同时可生成 PNG、JPG 或 16 位 TIFF 审片图。 |

支持的体积类型包括**高度雾与体积雾、网格体积材质、Local Fog Volume（局部雾体积）、Volumetric Cloud（体积云），以及 VDB / Heterogeneous Volumes（异质体积）**。

Niagara 的 sprite 和拖尾（ribbon）使用默认设置即可无缝渲染，CPU 或 GPU 模拟均适用，不需要额外配置。也支持用于蒸汽、雨、浮尘和烟的粒子贴片，以及自定义雾效果。

**这里的 8K 双眼**：360° 全景每眼为 **8192 × 4096**，上下双眼整图为 **8192 × 8192**。耗时随场景、设置与显卡变化，可用自己工程中的短序列估算整条镜头。

## 样片下载

**图片和视频下载放在对应预览下方。** 所有图片均为 **8192 × 8192、360° 上下双眼（Top/Bottom）**，**每眼 8192 × 4096**。可选 **16 位 PNG 原图**，或体积较小的**同尺寸 8 位 JPG（质量 100、4:4:4）**。JPG 保留原色彩配置；JPEG 格式本身仍为有损压缩。

<sub>上下两极的重影来自 Pole Mono Merge（单眼融合），并非渲染瑕疵。</sub>

**[下载咖啡厅视频（MP4 · 341.0 MB）](https://github.com/trueodsofficial/trueods/releases/download/samples-20260928/coffee_sample.mp4)** — 8192 × 8192 上下双眼、30 fps、约 20 秒；HEVC/H.265 视频。

请使用支持 8K HEVC 的 360° 播放器，手动选择 **360° 等距柱状投影 / Top/Bottom（上下双眼）**。视频未内嵌 VR 投影或双眼布局元数据。

**[下载多机渲染样片（MP4 · 87.5 MB）](https://github.com/trueodsofficial/trueods/releases/download/samples-20260928/distributed_timelock_sample.mp4)**

**[下载全部 5 张 JPG（ZIP · 154.13 MB）](https://github.com/trueodsofficial/trueods/releases/download/samples-20260928/TrueODS-8K-JPG-quality100.zip)**

**补充外景原图（checkpoint01）：** [JPG · 36.2 MB](https://github.com/trueodsofficial/trueods/releases/download/samples-20260928/checkpoint01_00108619.jpg) · [PNG 原图 · 215.5 MB](https://github.com/trueodsofficial/trueods/releases/download/samples-20260928/checkpoint01_00108619.png)

## 看实际效果

动图在左眼与右眼之间切换，用平面屏幕展示立体视差。最终立体全景需要在兼容的播放器与头显中观看。

### 每个方向都有正确立体视差

![内景 — 左右眼交替展示立体视差](media/showcase/interior-stereo.webp)

[JPG · 26.5 MB](https://github.com/trueodsofficial/trueods/releases/download/samples-20260928/coffee01_00108409.jpg) · [PNG 原图 · 295.8 MB](https://github.com/trueodsofficial/trueods/releases/download/samples-20260928/coffee01_00108409.png)

<sub>上下两极的重影来自 Pole Mono Merge（单眼融合），并非渲染瑕疵。</sub>

<!-- TRUEODS-PERF -->
单帧 8K 双眼渲染时间：**RTX 5090 约 48 秒 · RTX 4090 约 59 秒**（Unreal Engine 5.7 实测）
<!-- /TRUEODS-PERF -->

近处与远处的物体呈现不同幅度的位移，立体纵深延续到观看位置的四周。

### 分钟级输出 8K 双眼画面

![内景 — 缩小的 8K 双眼渲染预览，左右眼交替](media/showcase/interior-8k.webp)

[JPG · 38.6 MB](https://github.com/trueodsofficial/trueods/releases/download/samples-20260928/labdark01_00108668.jpg) · [PNG 原图 · 332.6 MB](https://github.com/trueodsofficial/trueods/releases/download/samples-20260928/labdark01_00108668.png)

<sub>上下两极的重影来自 Pole Mono Merge（单眼融合），并非渲染瑕疵。</sub>

<!-- TRUEODS-PERF -->
单帧 8K 双眼渲染时间：**RTX 5090 约 44 秒 · RTX 4090 约 56 秒**（Unreal Engine 5.7 实测）
<!-- /TRUEODS-PERF -->

高分辨率内景中的灯光、表面细节与近处物体。此处展示的是双眼输出的缩小预览。

<!-- TRUEODS-PERF -->
**计时方法：** Unreal Engine 5.7、默认的 TSR 抗锯齿，每眼 8192 × 4096、150% 超采样、Paced 显存模式，两台机器使用同一插件版本和同一套设置（RTX 5090 + i9-13900KF，RTX 4090 + i7-13700KF）。每个时间取连续写出 11 帧之间 10 个帧间隔的平均，含拼接与输出保存，不含工程启动与预热。测试帧与预览来自同一场景，但不是同一帧。实际耗时随场景、设置及硬件变化。

**重场景参考：** 一个因保密不能展示画面的项目，场景更重，在 Unreal Engine 5.7 上渲染，设置同上。两台机器用同一套设置渲染同一批连续 6 帧（取其间 5 个帧间隔的平均）：单帧 8K 双眼 **RTX 5090 约 234 秒 · RTX 4090 约 304 秒**。
<!-- /TRUEODS-PERF -->

### 无缝体积渲染：内景与外景体积雾示例

<table width="100%">
<tr><th width="50%" align="center">内景</th><th width="50%" align="center">外景</th></tr>
<tr>
<td width="50%" align="center" valign="top"><img width="480" alt="内景体积雾" src="media/showcase/interior-fog.webp" /><br><a href="https://github.com/trueodsofficial/trueods/releases/download/samples-20260928/coffee02_00108360.jpg">JPG · 25.5 MB</a> · <a href="https://github.com/trueodsofficial/trueods/releases/download/samples-20260928/coffee02_00108360.png">PNG 原图 · 293.5 MB</a><br><sub>上下两极的重影来自 Pole Mono Merge（单眼融合），并非渲染瑕疵。</sub></td>
<td width="50%" align="center" valign="top"><img width="480" alt="外景体积雾" src="media/showcase/exterior-fog.webp" /><br><a href="https://github.com/trueodsofficial/trueods/releases/download/samples-20260928/distributed_timelock_sample.mp4">下载多机渲染样片（MP4 · 87.5 MB）</a><br><sub>上下两极的重影来自 Pole Mono Merge（单眼融合），并非渲染瑕疵。</sub></td>
</tr>
<tr>
<td width="50%" align="center" valign="top">室内体积雾与光照连续衔接，360° 环视无拼接缝。</td>
<td width="50%" align="center" valign="top">室外浓雾覆盖整个全景，各视向交界无断层与亮度跳变。</td>
</tr>
</table>

## 按制作方式选择版本

| | **TrueODS 基础版** | **TrueODS Distributed（分布式渲染版）** |
| :--- | :--- | :--- |
| 适合谁 | 独立创作者、单机制作 | 需要多台机器并行完成长镜头的团队 |
| 上述四项渲染能力 | 包含 | 包含 |
| 中断后继续渲染 | 包含 | 包含 |
| **引擎级时序锁定** | — | 跨段保持场景时间连贯 |
| **多机协同渲染** | — | 自动校验配置、分配帧段、检查收帧完整性 |

两版都可以继续未完成的任务；分段与多机渲染的引擎级时序锁定由分布式渲染版提供。

### 分布式渲染版 · 引擎级时序锁定
**帧号接得上，场景里的动态效果也要接得上。**

一条镜头分开渲染，除了帧号正确，时间驱动的场景效果也要在相同的运动时刻接续。分布式渲染版从引擎层保持这份时间连贯性，让分段与多机渲染有一致的时间基础。

### 分布式渲染版 · 多机协同渲染
**自动校验配置、分配帧段、检查收帧完整性。**

插件校验各机器配置、分配帧段，并在收帧时检查输出完整性。你将工程部署到各台机器后，在各台机器的面板上启动或续渲各自的任务。适用于多台自行管理的机器，例如工作室工作站与渲染节点。

[查看版本比较与分布式渲染版操作流程 →](docs/EDITIONS.zh-CN.md)

[观看 TrueODS 基础版操作教程（中文）→](https://www.bilibili.com/video/BV1MSpz6QEHJ/)

[观看多机渲染操作教程（中文）→](https://www.bilibili.com/video/BV1yjpz65Eqy/)

未烘焙的模拟、随机或外部驱动的效果，以及需要多帧才能稳定的光照与效果，仍可能需要缓存、预热与接点检查，详见[工作流说明](docs/EDITIONS.zh-CN.md)。基础版 / 分布式渲染版是产品版本，与 Fab 的 Personal / Professional 价格档分开。

## 开始渲染

1. 安装与受支持 Unreal Engine 版本匹配的插件包。
2. 在 Movie Render Queue 任务中添加 **True ODS Panoramic**。
3. 在插件面板中设置分辨率、输出目录和帧范围，然后启动渲染。

[打开完整快速上手指南 →](docs/QUICKSTART.zh-CN.md)

## 文档与支持

| 需要什么 | 入口 |
| :--- | :--- |
| 安装与第一次出图 | [快速上手](docs/QUICKSTART.zh-CN.md) |
| 版本选择与多机制作 | [版本选择](docs/EDITIONS.zh-CN.md) |
| 输出尺寸、HDR、兼容性与续渲 | [常见问题](docs/FAQ.zh-CN.md) |
| 购买前咨询 | [售前咨询与效果交流（Telegram）](https://t.me/+jWlt-pgGHtRlOGUx) · [WhatsApp 售前群](https://chat.whatsapp.com/KEIad2ctdbb1oQp1wuYheH?mode=gi_t) |
| 技术帮助 | [支持说明](docs/SUPPORT.zh-CN.md) · [trueodssupport@gmail.com](mailto:trueodssupport@gmail.com) |
| 售后群 | [申请加入 Telegram 售后群](docs/COMMUNITY.zh-CN.md) · 邮件发送订单凭证，回复获取邀请链接 |
| 上线状态与更新 | [发行状态](docs/CHANGELOG.zh-CN.md) |

此仓库用于公开产品说明与示例，插件包另行分发。演示中的场景、角色及其他第三方资产不包含在插件内。插件涉及的第三方软件声明（OpenEXR、Imath 等引擎库，以及源自 ACES 与引擎色调曲线的代码）见插件包根目录的 `THIRD_PARTY_NOTICES.txt`。

<details>
<summary>环境资产致谢</summary>

感谢 **Leartes Studios** 的 [Coffee Shop Environment](https://www.fab.com/listings/a0c7819e-a61d-4a19-8d3b-f0f5e584e6e0)，以及 **Tirgames Assets** 的 [Sci-Fi Creatures Research Lab](https://www.fab.com/listings/c2494db5-55d2-4e35-9c57-540d0f2cf455)。

</details>
