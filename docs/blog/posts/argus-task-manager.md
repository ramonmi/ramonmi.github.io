---
date: 2026-12-13
authors:
  - ramonmi
categories:
  - Windows
tags:
  - Rust
  - Argus
  - GPUI
  - 任务管理器
---

# Argus：用 Rust 重写 Windows 任务管理器，回看刚才谁占满了 CPU

电脑突然卡了十几秒，风扇转得飞快。等按下 ++ctrl+shift+esc++，CPU 占用已经掉回个位数。此时再按 CPU 排序，排在第一位的很可能已经换了个程序。

[Argus](https://argustask.com/) 是一款面向 Windows 10 和 11 的开源任务管理器。它用 Rust 调用 Windows 原生接口，用 GPUI Kit 绘制界面。除了看当前进程，还能把曲线拨回卡顿发生的那一分钟，查看当时哪些程序最忙。

<!-- more -->

## 先看现在：整机用了多少，单个进程又用了多少？

<figure markdown="span">
  ![Argus 进程页上方的资源曲线和下方的应用分组](<https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/argus-processes.png>){ loading=lazy width="900" }
  <figcaption>Argus 的进程页。上方是最近一分钟的负载，下方可以展开应用组，右侧显示本机配置。图源：<a href="https://github.com/Ray-lea/Argus">Argus 项目主页</a>。</figcaption>
</figure>

看图中两个数字：顶部显示整机用了 **12.3 GB** 内存，下面 `argus.exe` 这一行显示 **17.8 MB**。这两个数的含义不同。

按 Argus 的[统计口径](https://github.com/Ray-lea/Argus/blob/main/docs/guide/metrics.md)，顶部用物理内存总量减去可用量；进程行显示的是**专用工作集**，也就是该进程独占且此刻驻留在物理内存中的部分。把所有行加起来，还缺共享页面、内核、驱动等开销。17.8 MB 也只是这张截图里的一个瞬时读数，不代表常驻上限。

再看下面的 `rust-analyzer.exe`，单这一行就用了约 1 GB。想知道[代码编辑器](zed-vs-winc.md)到底用了多少内存，就得先确定是否要把语言服务器算进去。Argus 的[三种进程视图](https://github.com/Ray-lea/Argus/blob/main/docs/guide/processes.md)正好能帮上忙：

- **按应用**：先看浏览器、编辑器等应用组各占多少，展开后再找大户。
- **进程树**：沿父子关系查看编辑器启动了哪些辅助程序，例如语言服务器和编译器。
- **列表**：平铺所有进程，按 CPU、内存或磁盘读写排序，用 PID 区分同名实例。

## 再看刚才：把曲线和进程对上

<figure markdown="span">
  ![Argus 历史页叠加显示 CPU 使用率与温度并列出最忙的进程](<https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/argus-history.png>){ loading=lazy width="900" }
  <figcaption>蓝线是 CPU 使用率，橙线是温度。图下方能看到 rustc、Edge 和 rust-analyzer。图源：<a href="https://github.com/Ray-lea/Argus/blob/main/docs/guide/history.md">Argus 历史页指南</a>。</figcaption>
</figure>

假设刚才一边编译项目，一边用 [rustyfiles](rustyfiles.md) 解压文件，机器突然卡住。两个任务都结束后，可以这样回看：

1. 打开**历史**，先看最近 5 分钟。如果事情发生在午休期间，把范围切到 3 小时，再用滚轮放大那一段。
2. 把 CPU 使用率、磁盘读写放到不同轨道上。点一下卡顿时的峰值，查看下方当时最忙的进程。
3. 再点峰值前后的平稳区间。如果 `rustc.exe` 只在峰值附近排到 CPU 前列，而磁盘写入一直很高，就有必要把编译和解压分开复测，别仅凭两条同时上升的曲线断定原因。

这里有个前提：**卡顿发生时 Argus 已经在运行**。它可以缩到托盘继续记录，默认保留 30 天。通常每 5 秒记录一组数据，默认每组只保留各项资源占用靠前的约 20 个进程；最近 10 分钟的逐次采样另存在内存中。事后才第一次打开它，无法补回先前的进程记录。

## 除了结束任务，还能查什么？

| 遇到的问题 | 在 Argus 里怎么找 |
| --- | --- |
| 表格关掉了，文件仍然不能改名 | 把文件或文件夹拖入窗口，查看占用它的进程。先保存工作，再正常关闭对应程序 |
| 本地开发服务提示端口已占用 | 在连接页按端口查找对应的 TCP 或 UDP 端点，核对进程名和 PID |
| 同一个程序开久了越来越慢 | 查看句柄数和子进程是否持续增加，结合泄漏提示排查。提示只是线索，不是诊断结果 |
| 风扇很响，想知道 CPU 是否过热 | 在性能页查看频率、温度和功耗。CPU 温度需要开启内核传感器，部分读数还取决于硬件支持 |

## 它自己启动得够快吗？

[项目方的对照测试](https://github.com/Ray-lea/Argus/blob/main/docs/start/comparison.md)测的是从点击到目标画面完整出现的时间，冷启动则从启动程序开始计时。下面选取同一台相对空闲的 Ryzen 9 9950X 台式机上的中位数，系统为 Windows 11，两款程序均以管理员身份运行。

| 操作 | Argus 0.8.0+1736 | 系统任务管理器 |
| --- | ---: | ---: |
| 冷启动 | 739 ms | 2970 ms |
| 从进程页切到 CPU 性能页 | 30 ms | 204 ms |
| 按 PID 排序 | 52 ms | 871 ms |
| 从最小化恢复 | 177 ms | 253 ms |

在这台电脑上，冷启动相差两秒多，从最小化恢复却只差 76 ms。如果平时一直把监控工具放在托盘里，能回看错过的峰值，比冷启动快多少更有用。

## 先试用，再决定是否替换

[官方发布页](https://github.com/Ray-lea/Argus/releases)提供 x64 和 ARM64 版本，可以先用免安装版，保留系统任务管理器的入口。需要长期回看时再让 Argus 常驻，留意它在自己电脑上的 CPU、内存和历史记录占用。

如果想让 ++ctrl+shift+esc++ 和任务栏菜单也打开 Argus，可以按[替换与恢复说明](https://github.com/Ray-lea/Argus/blob/main/docs/guide/settings/task-manager.md)设置。这项功能需要特权服务。偶尔查一次文件占用，没必要为此更改系统入口。
