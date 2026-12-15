# 声跃开发进度

[项目首页](README.md) · [测试方法](BENCHMARK.md)

## 2026-12-16 · 完成首轮调研

研究了 [Freefall 的实时事件处理](https://github.com/walidboulanouar/freefall/blob/main/src/freefall/live/agent.py)和[目标定位](https://github.com/walidboulanouar/freefall/blob/main/src/freefall/live/resolve.py)。选定先验证点击和打断，再加入连续语音的开发顺序，方便分辨延迟出在听懂指令、找到目标还是执行动作。

| 方向 | 已完成 | 下一项真机验证 |
| --- | --- | --- |
| 屏幕操控 | 核对了 [Android 无障碍服务](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService)的控件读取和手势接口 | 断开调试连接，对随机出现的目标执行点击 |
| 语音 | 选出 [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) 作为离线识别候选 | 测试中文短指令、环境噪声和“停”的响应 |
| Amoo | 调研了按应用名和指定 Activity 启动的方式 | 验证能否唤起声跃，以及唤起后麦克风能否正常录音 |
| 视觉 | 确定独立测试看图定位的方案 | 隐去控件信息，比较图标与文字识别的准确率和延迟 |

## 里程碑

- [x] 明确首个使用场景及性能测量方法
- [ ] 在 Neo 上完成首次独立点击，公开基准数据
- [ ] 跑通离线语音滚动、停止和方向纠正
- [ ] 验证 Amoo 唤起及会话交接
- [ ] 完成纯视觉定位和连续跨页面操作测试
- [ ] 发布首个可安装测试版及已知限制
