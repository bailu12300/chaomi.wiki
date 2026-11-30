# GTA6 Xbox 版 · VIctory 转译层方案

在 **8GB 显存的 RTX 5060** 上，把泄露的 Xbox Series 版 GTA6 通过 VIctory 转译层跑起来，
并开上 **DLSS 超分 + 帧生成**。

- 输出 1920×1080，内部渲染 1280×720（Series S 档）
- 重载场景渲染约 16 fps → 插帧后显示 49 fps；轻载 20 → 61 fps
- 本维基只记录配置方法与实测数据，不含游戏本体、不含任何 dump 文件；使用前提是自己持有该版本 dump

## 实测环境

```
Windows 10 19045  |  i5-14490F  |  32 GB RAM  |  RTX 5060 8 GB
VIctory-NVIDIA    |  Streamline 2.14.16  |  NVIDIA 驱动 621.24
Series S 档 / 1080p 输出
```

## 目录

- [[快速开始]] — 一次性准备、路径变量、启动与成功判定
- [[档位与分辨率]] — DLSS 各档渲染比例、为什么 8GB 卡优先 performance、2K 是假 2K
- [[插帧与FSR回退]] — DLSS FG 优先、auto 自动回退 FSR3 的链路与两条硬约束
- [[统一内存按区改造]] — 高速区 / 低速区模型、环境变量、源码改动与边界
- [[低配准入开关]] — 8GB 卡稳住帧时间的内存准入与 CPU 合并开关清单
- [[实测数据]] — 各档帧率 / 帧时间 / 显存证据与测量方法
- [[排错对照]] — 常见现象、原因与处理
- [[自编译踩坑]] — main 快照渲染回归的现象、排查结论与编译基线选择
- [[图形启动器]] — 单文件 GUI：目录选择、DLSS/FSR 自动降级、插帧≤3×、纹理 70·80、预热与手动版本检查

## 相关项目

| 项目 | 说明 |
|---|---|
| [trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) | 上游转译层本体，本方案基于其官方 release 调参 |
| [codec-d/cool_fox](https://github.com/codec-d/cool_fox) | CGBJ 的渲染器，上游光线追踪结构构建器出处 |

> 仓库代码与脚本见 [bailu12300/chaomi](https://github.com/bailu12300/chaomi)。
