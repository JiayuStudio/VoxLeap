# 声跃可行性研究

[项目首页](README.md) · [开发顺序](PROGRESS.md) · [测试方案](BENCHMARK.md)

**研究日期为 2026-12-16，目标设备仅限 StepX Neo。** 首版优先验证离线短指令和可见目标。[首轮真机记录](PHASE1.md)已覆盖独立点击、短时收音和 Amoo 唤起。[第二阶段](PHASE2.md)已验证固定样式的随机按钮，跨应用泛化仍待验证。[第三阶段](PHASE3.md)已用 Vosk 验证离线滚动和换向，短词漏停仍是主要障碍。

## 0.5.0 连续语音与应用识别

用实际前台应用、控件角色和选中状态判断当前页面。控件不可见时，少数固定区域可以通过整组字形确认。自然语句按已识别的动作逐段处理，跨应用操作仍需逐步检查窗口和结果。仅取起声后 180 毫秒判断是否要停，离线实验中有 7 条近音或干扰语被误判。当前保留后续语音证据，详见[十款应用与连续语音实测](V050.md)。

## 0.4.0 视觉定位与独立停止

只在收到视觉口令时分析当前窗口。对比常用字形并估计规则布局，可以识别部分没有控件标签的界面。字形词表、画面对比度和布局决定适用范围。跨应用任务逐步检查目标窗口和实际状态。停止检测直接处理音频帧，滚动响应还受当前手势和显示帧影响。详见[视觉与停止实测](V040.md)。

## 0.3.0 连续操作与指代

在本地解析有明确顺序的口令，逐步核对前台应用。控件指代随页面失效，应用切换历史和控件指代各自计时。无法读取微信底栏控件时，改用整组字形验证。其他自绘区域仍以人工定位为主。详见[跨应用实测](V030.md)。

## 0.2.0 整机操控

本地读取可启动入口，按当前页面生成短中文标签和编号。没有标签的自绘区域可手动指定两级网格位置。此方法没有识别图像语义。详见[真机场景记录](V020.md)。

## 两条独立路径的验证设计

**手机能否自己执行动作？** 在 Neo 上安装声跃和独立测试应用，由用户启用无障碍服务。断开调试连接后，让声跃在另一应用中先点击一个已知控件，再换成随机目标。第一次只验证执行权限。实际计时从随机实验开始。

**悬浮控制能否独立运行？** 在其他应用中点悬浮球，检查收音、手势、关闭和再次开启。0.1.0 已取消 Amoo 接入。

## 哪些能力有依据

| 能力 | 证据与判断 | 如果不满足预期 |
| --- | --- | --- |
| 跨应用点击 | [Android 无障碍服务](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService)支持读取窗口与派发手势。[节点点击](https://developer.android.com/reference/android/view/accessibility/AccessibilityNodeInfo.AccessibilityAction#ACTION_CLICK)与坐标手势需分开测量 | 对无可用节点的页面试视觉定位。若系统不允许执行手势，视觉识别本身无法解决点击权限 |
| 纯视觉 | [MediaProjection](https://developer.android.com/media/grow/media-projection)需要每次会话获得授权。只分享单个窗口时看不到其他应用 | 先测授权后的首帧和帧间隔，再加图标与 OCR。无法读取的画面暂停操作，不沿用旧坐标 |
| 悬浮入口 | 无障碍悬浮窗提供开关，麦克风由前台服务管理 | [真机记录](V010.md) |
| 实时收音 | [录音连接器](https://studio.stepx.com/connectors/ic_atomic_990003)列出录音控制，未见实时音频订阅。[Android 音频共享](https://developer.android.com/media/platform/sharing-audio-input)可能让录音进程收到静音 | 让声跃在可见界面获得授权并启动[麦克风前台服务](https://developer.android.com/develop/background-work/services/fgs/service-types#microphone)，等待有效声音后再提示可说话 |
| 离线中文操控 | [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)支持关键词检测和流式识别。适合先比较“停”的快速检测与完整转写 | 先分析漏停、同音词、序号和指代错误，分别优化识别、词典和状态记录，避免把定位错误归因于语音 |
| 可选云端能力 | [Step Plan 语音接口](https://platform.stepfun.com/docs/zh/step-plan/integrations/audio-api.md)提供实时会话与转写。账户权益、网络延迟和实际效果待测 | 独立评估，基础操控无需配置云端密钥。离线成绩不混入联网结果 |

## 借鉴 Freefall 的范围

保留 [实时事件处理](https://github.com/walidboulanouar/freefall/blob/main/src/freefall/live/agent.py)、[控件优先定位](https://github.com/walidboulanouar/freefall/blob/main/src/freefall/live/resolve.py)、执行后检查和取消机制。Freefall 会使用模型作决策，声跃拟用本地规则和会话状态处理常见动作。开放式任务能否获得同等理解能力仍需验证。

例如“打开第二个”只在列表已停止、候选范围唯一时执行。列表刷新后作废旧目标，重新定位。语音中间结果可用于提前查找，听到纠正或取消就丢弃候选。执行器只接受当前会话中仍然有效的一次动作。

## 什么时候值得训练

先测现成模型和规则的基线。若耗时主要来自等画面，优先改采集；若按钮已找到却点错，先查坐标转换和目标失效。仅在误差集中于口音、短词或特定图标时训练对应小模型。将不同录音会话和页面布局分开用于训练与测试，比较同一台 Neo 上的首次命中率、误触发、P95 和耗电，再决定是否替换。
