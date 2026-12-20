# 声跃 · VoxLeap

> [!IMPORTANT]
> **许可更新｜MIT + No Claude（MITNC-1.0）**
>
> JIAYU STUDIO 对本项目自有且有权重新授权的内容采用 [MITNC-1.0](https://github.com/the-shop/mitnc/blob/main/LICENSE) 作为重新发行的许可，范围包括经核实后重新发布的历史版本，不只限于今后开发的版本。请以每份发行包随附的许可文件为准。已依法取得的旧版副本仍适用取得时的许可，第三方组件继续适用各自的许可。
>
> **Licensing update:** MITNC-1.0 applies to newly issued copies of eligible JIAYU STUDIO material, including historical versions when reissued with the new license. This notice does not revoke existing grants or change third-party licenses.

专为 **StepX Neo** 设计的实时语音操控应用，由 JIAYU STUDIO 独立开发。

> “往下滑……停。过了，往回一点。打开第二个。”

从悬浮球开启声控，说“帮我打开相册，再点一下相册，接着打开计算器”。看到提示后核对目标，单独说“确认”或“取消”。完成后说“记为任务一”。下次说“执行任务一”，声跃会重新查找当前页面的入口。

**2026-12-16 · 声跃**　0.6.0 已在 StepX Neo 上学会并重放 3 个导航任务。语音打开 15 款应用，13 款识别到所测页面的具体功能。12 次合成停止口令都停稳，尾音至停稳的中位耗时为 130 毫秒。暂无公开安装包。

[0.6.0 任务学习与跨应用实测](V060.md) · [0.5.0 十款应用与连续语音实测](V050.md) · [0.4.0 视觉与停止实测](V040.md) · [0.3.0 跨应用实测](V030.md) · [0.2.0 整机操控](V020.md) · [0.1.0 使用与实测](V010.md) · [3.6 语音实测](PHASE36.md) · [Freefall 核心移植实验](FREEFALL.md) · [第三阶段语音实测](PHASE3.md) · [第二阶段实测与适用范围](PHASE2.md) · [阶段一实测](PHASE1.md) · [开发顺序与进度](PROGRESS.md) · [可行性研究](FEASIBILITY.md) · [了解延迟测试](BENCHMARK.md) · [StepX Neo 研究所](https://github.com/JiayuStudio/stepx-neo-lab#stepx-neo-开发研究)

## 设计目标

- **边说边操作**　同步处理语音和画面，允许随时打断、纠正或取消。
- **优先在手机上处理**　日常操作使用离线语音识别、文字识别和小型声学模型。
- **看清目标再执行**　优先读取屏幕控件，遇到自绘按钮时再用文字和图标识别。页面变化后重新确认目标。
- **独立运行**　日常使用无需电脑或 ADB。悬浮球开关本地收音，已取消 Amoo 接入。

## 下一步

补测真人轻声、背景对话和动态页面，扩大能稳定重放的跨应用任务范围。

交互设计参考 [Freefall](https://github.com/walidboulanouar/freefall) 的实时语音、屏幕感知和工具调用流程。声跃针对 Neo 从零实现。
