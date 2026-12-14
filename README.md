# Optiwork 光学设计工作台

Optiwork 是一款在 Windows 上离线运行的顺序成像光学设计软件。软件内置 Standalone Optics 优化引擎。你可以打开镜头处方，核对每一面的曲率、厚度和玻璃，在同一像面上比较各视场的光斑、波前和 MTF，再按自己的指标优化镜头。从同一份处方还能生成单片零件图和胶合组件图，导出 PDF、PNG 或可编辑 DXF。

**[下载 Optiwork v1.4.5 · Windows x64 便携版][win]**　[版本说明与 SHA-256 校验文件][v145]　[下载可直接练习的 266 nm 物镜示例][case266]

## v1.4.5 公差分析与凸球面承靠审查

在 **Tolerance Analysis** 的 **Sampling and Common Compensation** 中选择像面基准。选择固定像面后，末段空气隙抵消轴向误差的累积量。若选择 **Single lens**，可以指定执行器步距。使用 **联合限值** 时，程序用同一个补偿位置控制已启用的波前、光斑和像点漂移相对各自上限的最大比值。

在 **Acceptance Limits** 分别输入轴上与全场 RMS 波前上限。误差表最多支持 256 行，蒙特卡罗最多运行 2,000 次。结果区提供 95% Wilson 区间、各项超限次数和补偿到限统计。无效试次也计入总数。建议先运行小批量样本确认误差分布与补偿范围。

在 **Manufacturing → Review Manufacturing** 查看已声明的凸球面锥座接触圈和径向余量。制造策略中的 `tangent_seats` 可用于保留球面、在金属座上加工锥面的方案。该检查不覆盖整机装入路径与预紧应力。

## v1.4.4 制造审查和公差分析

在 **Manufacturing → Review Manufacturing** 查看非球面的最大斜率与局部曲率，比较完整母面和磨平台、倒角后的最短面距，并核对已声明的隔圈与光阑内孔。缺少工程限值时保留缺项。

在 **Tolerance Analysis** 的 **Compensator** 中选择 **Single lens**。前后空气段等量反向变化，补偿时保持后续镜片与像面位置。可按主光线和质心分别设置像点漂移限值。使用 [Standalone Optics v1.1.1](https://github.com/wufansaber/standalone-optics/releases/tag/v1.1.1) 核对导出的审查和公差记录。

## 第一次打开镜头

1. 完整解压 Windows ZIP，双击 `Optiwork.exe`。桌面追迹、像质分析和优化都在本机运行，无需连接云端模型。
2. 在 **Optical Materials → Import Catalogs** 导入镜头配套的 AGF，再用 **File → Open** 打开处方。公开便携版自带 SCHOTT、CDGM、OHARA 三家的 CC0 参考数据。要复现其他软件的结果，先核对玻璃目录版本和各工作波长的折射率。[参考材料库来源][glass]
3. 按 **F5** 重新追迹。在 **Image Quality** 中查看点列图、波前或 MTF。保留原处方作对照，另存 `.owx` 继续设计。Optiwork 支持读写其实现范围内的 Zemax `.zmx` 和 CODE V 文本 `.seq`。二进制 `.len` 的读写需要本机已授权的 CODE V。

## 355 nm 高 NA 物镜怎么从处方走到加工图？

这支物镜把直径 **5 mm** 的物方视场放大到像面，名义倍率为 **−10×**，物方 **NA 0.60**。13 片镜片分为前、中、后三组，含 4 个偶次非球面，光学总长 849.99 mm。下图是 Optiwork 打开公开 F 版处方后的工作界面，五种颜色对应从轴上到 2.5 mm 边缘的五个物高。[最终处方与设计指标][uv355]

![Optiwork 中的 UV355 物镜三维光路、五个物高与逐面处方表](assets/cases/uv355-layout.png)

| 用同一处方做什么 | 本例的设置与结果 |
| --- | --- |
| 查最差视场的波前 | Optiwork v1.2.0 按原处方的五个光谱通道、五个物高计算。每个场波组合取 32 × 128 个瞳点，共 102,400 条采样光线。去除活塞和倾斜后，这组采样中的最大 RMS 波前为 **0.04793 λ**。 |
| 看全场像质 | 保持像面固定，查看点列图，再用 256 × 256 瞳采样绘制五个视场的 FFT MTF。原设计另用 Zemax 在 244 个视场点复核波前和光斑，报告的最坏 RMS 波前为 **0.04804 λ**。 |
| 出零件图 | 在 **Manufacturing → Build Drawings** 按镜片生成 13 张图样，再用 **Export Drawings** 导出多页 PDF、逐片 PNG 和可编辑 DXF。图样供工程审查，制造公差及工艺要求由设计方和加工方确认。 |

要复算，先取得与处方一致的 `C79-80` 和 `CAF2` 玻璃数据，再打开 F 版 ZMX。保留原文件的五个光谱通道及权重，其中实际波长为 354.990、355.000 和 355.010 nm。两组波前数字各自对应上表的视场网格。[下载 F 版 ZMX][zmx355] · [各视场图表与验证范围][uv355plots] · [查看第 5 片的 Optiwork 加工图界面](assets/cases/uv355-drawing.png)

## 266 nm 晶圆检测三物镜如何处理装配截光？

三路光轴以 −45°、0°、+45° 指向同一晶圆场点，共用 **4 mm 物方线视野**。每路 16 片，沿各自光轴从物面到首面顶点的距离为 30 mm，切边前物方 NA 为 0.700。前组为相邻镜筒留出安装空间后，中央通道实际通过的瞳面呈非圆形。

**先复算旋转母处方。** 解压示例，导入 `CH0DUV.agf`，打开 `UV266-CH0.owx` 并按 F5。示例使用原项目的熔融石英和氟化钙数据，已在 v1.4.0 空白工作目录中验证打开和追迹。[下载 OWX 与配套材料库][case266]

**再看装配后的实瞳。** 原项目交付包提供封装参数、实瞳复现脚本和三维模型。按实际通光区域计算，中央通道在 266 nm、101 个视场点中的最坏 RMS 波前为 **0.05405 λ**。在像方 100 lp/mm，弧矢和子午方向的全场最低光学 MTF 分别为 **0.532、0.698**。两侧通道的验收项目为通光、接缝和装配干涉。[三路装配图与交付包][uv266] · [中央通道像质和装配验收报告][uv266report]

## 248 nm 投影物镜只调焦，光斑能缩小多少？

这个 21 片、42 个折射面的公开案例改编自 Optiland 的 UVProjectionLens。物方 NA 为 0.133，三个物高为 0、12、24 mm。适合第一次使用优化器时复现，因为只需改变共同像面的位置。[示例文件与 Python 客户端][py] · [原始处方所据专利][patent]

1. 从示例包的 `uv-projection/Glasscat` 导入 `PROJECTION.AGF`，打开 `UVProjection-21.owx`。
2. 在 **Optimization → Find Best Focus** 设置像面搜索半范围 0.10 mm、迭代 24 次，运行预览。各镜面的曲率、厚度和镜组间距保持固定。
3. 本例像面移动 **+5.38 µm**。以三个视场的质心 RMS 光斑半径计算等权均方根，结果由 **2.994 µm 降至 1.902 µm**，缩小 **36.5%**。可用 32 × 128 的瞳采样逐场复核，边缘视场由 4.467 µm 降至 2.871 µm。

## 如何选择优化目标？

- **已有结构精修**。指定可变曲率、厚度、空气间隔或镜组位置，设置参数边界和评价函数，预览优化前后的处方及像质，再决定是否应用。
- **固定片数寻找新结构**。在 **Fixed Lens Count Search** 中允许更换玻璃、改变曲率、厚度、气隙和分组。**Spot first** 优先压低最差视场的多色 RMS 光斑半径（µm）。**Wavefront first** 优先压低各视场、各波长中的最大 RMS 波前（λ）。两项指标都重要时，可以为另一项设置上限，防止改善一项时另一项超标。
- **无人值守优化**。开启 **Run unattended**，填写目标值、时间预算或最大轮数。局部搜索停滞时可更换起点并保留已验证的最好处方。达到目标或用完预算后，可检查结果并恢复已保存的任务。支持的光斑候选粗筛可用 CUDA，最终候选由 CPU 加密追迹复核。[优化策略与停止条件][v130]

## 宽视场 Huygens MTF 的三软件对照

A_005 宽视场镜头在 **40° 视场、486 nm、像方 10 lp/mm** 的弧矢 MTF 如下。三款软件使用同一处方、材料和像面。Optiwork 与 Zemax 的 Huygens 设置均为 1024 × 1024 瞳采样、512 × 512 像面采样，像素间距 1.25 µm。

| Optiwork v1.4.0 Huygens | Zemax Huygens | CODE V 原生衍射 MTF |
| ---: | ---: | ---: |
| 0.20669 | 0.21390 | 0.20801 |

自备 A_005 处方时，可在 **Image Quality → Spot & MTF → MTF** 将方法切到 **Huygens**，按上述条件复算。CPU 和 OpenCL GPU 均可离线运行，GPU 加速子波的网格累加。版本说明另列有采样和像面窗口诊断、CPU/GPU 计时及直接求和对照。[Huygens 验证数据][v140]

## 工程与自动化接口

Optiwork 主要处理同轴顺序折射系统。按项目需要可查看光线扇形图、场曲、畸变、Zernike 或 Seidel 像差。同轴球面系统可对曲率、厚度和空气间隔做公差灵敏度及蒙特卡洛分析。跨软件核对波前时，还需统一参考球、去倾斜方式、瞳采样和谱权重。含多色 `OPDX` 的评价函数请核对共同倾斜参考的定义。[处方交换与跨软件验证][v131]

批量分析可在 **Tools → Python / AI API** 启动本地接口。便携版的 `_internal/python-client` 中包含 Python 客户端。也可用 `Optiwork.exe --api-schema --api-output schema.json` 导出当前接口定义。下面的例子打开自己的镜头，计算轴上波前图。

```python
from pathlib import Path
from optiwork_api import Client

workspace = Path("OptiworkData").resolve()
client = Client.from_info(workspace / "Config" / "api-endpoint.json")
session = client.new_session()
try:
    session.open(Path("my-lens.zmx").resolve())
    wavefront = session.image_quality("wavefront_map", {"fieldIndex": 0})
    print(wavefront["data"]["computed"])
finally:
    session.close()
```

[下载 v1.4.5 OpenAPI 文件][schema] · [带脚本的波前示例][py] · [历史版本与下载][releases]

[win]: https://github.com/wufansaber/optiwork-releases/releases/download/v1.4.5/Optiwork-1.4.5-Windows-x64.zip
[v145]: https://github.com/wufansaber/optiwork-releases/releases/tag/v1.4.5
[v140]: https://github.com/wufansaber/optiwork-releases/releases/tag/v1.4.0
[case266]: https://github.com/wufansaber/optiwork-releases/raw/refs/heads/main/examples/UV266-Optiwork.zip
[glass]: https://github.com/polyanskiy/refractiveindex.info-database
[uv355]: https://github.com/wufansaber/objective-lens/blob/66541d89c6a1beb444238373b791b52578479638/README.md
[zmx355]: https://github.com/wufansaber/objective-lens/raw/66541d89c6a1beb444238373b791b52578479638/UV355_5mm_final/UV355_13ELEMENT_849p99_5MM_ENGINEERING.zmx
[uv355plots]: https://github.com/wufansaber/standalone-optics/tree/v1.0.0/examples/uv355-5mm
[uv266]: https://github.com/wufansaber/objective-lens/tree/66541d89c6a1beb444238373b791b52578479638/exports/UV266_4mm_NA070_WD30
[uv266report]: https://github.com/wufansaber/objective-lens/blob/66541d89c6a1beb444238373b791b52578479638/exports/UV266_4mm_NA070_WD30/交付/验收报告.md
[py]: https://github.com/wufansaber/optiwork-releases/releases/download/v1.0.0/Optiwork-1.0-Python.zip
[patent]: https://patents.google.com/patent/US5831776A/en
[v130]: https://github.com/wufansaber/optiwork-releases/releases/tag/v1.3.0
[v131]: https://github.com/wufansaber/optiwork-releases/releases/tag/v1.3.1
[schema]: https://github.com/wufansaber/optiwork-releases/releases/download/v1.4.5/Optiwork-1.4.5-API-Schema.json
[releases]: https://github.com/wufansaber/optiwork-releases/releases
