# 插帧与 FSR 回退

## 后端选择（`--fg-type`）

源码里唯一成立的自动降级链就在插帧这一层：

| `--fg-type` | 行为 |
|---|---|
| `auto` | DLSS FG 本机支持就用 DLSS FG；DLSS FG 跑不了时，层内自动回落 FSR3 |
| `dlss` | 只请求 DLSS FG，不可用就不开插帧 |
| `fsr` | 只用 FSR3，不请求 DLSS FG |
| `fsr4` | PC 端 FSR 超分路线 |

## 两条硬约束（源码核实，别踩）

1. **超分本身没有 DLSS→FSR 的自动降级**：Streamline 整组加载失败时，才回退标题自带
   FidelityFX 720；不存在"DLSS 超分失败自动换 FSR 超分"。
2. **FSR3 插帧必须搭配 DLSS 超分**：没有 DLSS 超分时，标题自带 FidelityFX 路径会在
   启动屏 `0x80000003` 退出。不要在 `--dlss off` 时单独请求 FSR 插帧。

## 本机自检（不开标题）

`victory upscaler-check`：

| 检查项 | 结果 |
|---|---|
| Streamline 加载 / NVIDIA 签名 | 全过，sdk 2.14.16 |
| DLSS 超分 | supported（OS 19045、驱动 621.24.0 满足门槛） |
| DLSS 帧生成 | supported（HAGS 已开） |
| Reflex | supported |
| `--device` 交接后 DLSS 运算 | 三次正常，`[1706, 960] → [2560, 1440]` quality |
| `--present` 插帧 | 180 presents / 360 生成帧，`status 0x0` |

## 进游戏判定日志

```
FRAME GEN: DLSS, SUPPORTED HERE (F1 MENU: 2X-6X)
upscaling  DLSS on, frame generation on, scene at the quality scale (0.6666667)
```

本次插帧走的是 DLSS FG；FSR3 回退挂在 `auto` 链里，未触发。

## 帧生成的代价

1. **吃显存**：插帧需要预留约 1/5 显存预算，脚本会自动把 `TEXTURE_ROOM_PERCENT` 从 97
   降到 80。代价是纹理排队、远景贴图延迟加载甚至黑模，比纯 DLSS 时明显。
2. **只在窗口有焦点时生成帧**，切出去就停。
3. **不改善手感**：显示高帧率是"补"出来的，输入延迟仍是渲染帧的水平。
4. **快速转视角可能有边缘伪影**。
