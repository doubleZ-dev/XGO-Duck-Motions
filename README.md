# XGO Duck Motions

双足版 XGO Duck 的倒立和铁山靠 ONNX 策略。首版提供模型权重，运行环境和控制程序由使用者配置。

[下载 v0.1.0](https://github.com/doubleZ-dev/XGO-Duck-Motions/releases/tag/v0.1.0)

| 模型 | 动作 | 输入与输出 |
| --- | --- | --- |
| [倒立 · 仿真版](https://github.com/doubleZ-dev/XGO-Duck-Motions/releases/download/v0.1.0/xgoduck_headstand_sim.onnx) | 站立、头部支撑、双腿抬起、落脚回站。364 帧，7.28 秒 | `obs [1,61]` → `action [1,14]` |
| [铁山靠 · V1](https://github.com/doubleZ-dev/XGO-Duck-Motions/releases/download/v0.1.0/xgoduck_tieshankao.onnx) | 右胯上顶、下顶和左右摆动，六个周期。实机控制段 445 帧，8.90 秒 | `obs [N,61]`、`start_echo_rad [N,14]` → `target_from_home_rad [N,14]`、`residual_memory [N,14]`、`pitch_memory [N,1]` |

**实机倒立用的是另一份权重。** Balance-3 沿用 DerWe 的原始模型，见 [实机倒立 ONNX](https://raw.githubusercontent.com/DerWe/xgoduck_runtime_arduino/38031b21d08fc9474beafa1afb0bdba4e8fbd4df/python/xgoduck_headstand.onnx) 和 [上游说明](https://github.com/DerWe/xgoduck_runtime_arduino/blob/38031b21d08fc9474beafa1afb0bdba4e8fbd4df/docs/headstand.md)。本仓库的倒立仿真版使用不同的时序输入，不可互换。

## 接口与验证范围

- 两个模型都以 50 Hz、float32 运行，关节顺序见 ONNX 元数据。倒立仿真版的 `obs[0,48]` 使用帧号 0–363，仅做过仿真验证。
- 铁山靠权重与 Dance Balance-1 使用的模型一致。首帧站立目标回显以弧度输入，后续保持不变。每帧将两项记忆输出回填至下一帧的 `obs[:,34:48]` 和 `obs[:,49:50]`，帧号位于 `obs[:,48]`。
- 实机曾出现后仰和后倒。倒立保护、踝部平衡补偿与回站控制均在模型外。请先在仿真中核对观测、零位和输出换算，勿将模型输出直接发送到舵机。

## SHA-256

```text
d32eee87f092d170b5e90ceee76ba4e40c3829c7abf394ac8ded22aea28e4a9e  xgoduck_headstand_sim.onnx
4f927337db8682096cd096327cb9aac0ca5793c66df24b7f37a272310b3ace8e  xgoduck_tieshankao.onnx
```

本仓库内的两份模型和文档采用 [MIT 许可](LICENSE)。外链中的第三方文件由各自作者提供。
