# 声跃可行性研究

[项目首页](README.md) · [开发顺序](PROGRESS.md) · [测试方案](BENCHMARK.md)

**研究日期为 2026-12-16，目标设备仅限 StepX Neo。** 首版优先验证离线短指令和可见目标。[首轮真机记录](PHASE1.md)已覆盖独立点击、短时收音和 Amoo 唤起。[第二阶段](PHASE2.md)已验证固定样式的随机按钮，跨应用泛化仍待验证。[第三阶段](PHASE3.md)已用 Vosk 验证离线滚动和换向，短词漏停仍是主要障碍。

## 两条独立路径的验证设计

**手机能否自己执行动作？** 在 Neo 上安装声跃和独立测试应用，由用户启用无障碍服务。断开调试连接后，让声跃在另一应用中先点击一个已知控件，再换成随机目标。第一次只验证执行权限。实际计时从随机实验开始。

**Amoo 能否把操控交给声跃？** 对照手动打开、Amoo 按应用名打开、Amoo 指定入口三种情况。前台开始收音后返回测试应用，检查首句是否缺字、是否变成静音、停止后是否释放麦克风。只有能传入指定任务、收到对应结果并能取消，才称为双向协作。

## 哪些能力有依据

| 能力 | 证据与判断 | 如果不满足预期 |
| --- | --- | --- |
| 跨应用点击 | [Android 无障碍服务](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService)支持读取窗口与派发手势。[节点点击](https://developer.android.com/reference/android/view/accessibility/AccessibilityNodeInfo.AccessibilityAction#ACTION_CLICK)与坐标手势需分开测量 | 对无可用节点的页面试视觉定位。若系统不允许执行手势，视觉识别本身无法解决点击权限 |
| 纯视觉 | [MediaProjection](https://developer.android.com/media/grow/media-projection)需要每次会话获得授权。只分享单个窗口时看不到其他应用 | 先测授权后的首帧和帧间隔，再加图标与 OCR。无法读取的画面暂停操作，不沿用旧坐标 |
| Amoo 唤起 | [通用原子能力](https://studio.stepx.com/connectors/ic_atomic_472)描述了按名称或指定 Activity 打开应用。本次声跃测试包遇到错误 40002，参数与回传尚未验证 | 保留独立启动入口。先验证从 Amoo 进入控制会话，再评估是否可委托单次动作 |
| 实时收音 | [录音连接器](https://studio.stepx.com/connectors/ic_atomic_990003)列出录音控制，未见实时音频订阅。[Android 音频共享](https://developer.android.com/media/platform/sharing-audio-input)可能让录音进程收到静音 | 让声跃在可见界面获得授权并启动[麦克风前台服务](https://developer.android.com/develop/background-work/services/fgs/service-types#microphone)，等待有效声音后再提示可说话 |
| 离线中文操控 | [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)支持关键词检测和流式识别。适合先比较“停”的快速检测与完整转写 | 先分析漏停、同音词、序号和指代错误，分别优化识别、词典和状态记录，避免把定位错误归因于语音 |
| 可选云端能力 | [Step Plan 语音接口](https://platform.stepfun.com/docs/zh/step-plan/integrations/audio-api.md)提供实时会话与转写。账户权益、网络延迟和实际效果待测 | 独立评估，基础操控无需配置云端密钥。离线成绩不混入联网结果 |

## 借鉴 Freefall 的范围

保留 [实时事件处理](https://github.com/walidboulanouar/freefall/blob/main/src/freefall/live/agent.py)、[控件优先定位](https://github.com/walidboulanouar/freefall/blob/main/src/freefall/live/resolve.py)、执行后检查和取消机制。Freefall 会使用模型作决策，声跃拟用本地规则和会话状态处理常见动作。开放式任务能否获得同等理解能力仍需验证。

例如“打开第二个”只在列表已停止、候选范围唯一时执行。列表刷新后作废旧目标，重新定位。语音中间结果可用于提前查找，听到纠正或取消就丢弃候选。执行器只接受当前会话中仍然有效的一次动作。

## 什么时候值得训练

先测现成模型和规则的基线。若耗时主要来自等画面，优先改采集；若按钮已找到却点错，先查坐标转换和目标失效。仅在误差集中于口音、短词或特定图标时训练对应小模型。将不同录音会话和页面布局分开用于训练与测试，比较同一台 Neo 上的首次命中率、误触发、P95 和耗电，再决定是否替换。
