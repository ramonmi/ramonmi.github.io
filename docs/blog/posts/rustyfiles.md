---
date: 2026-12-12
authors:
  - ramonmi
categories:
  - Windows
tags:
  - Rust
  - rustyfiles
  - GPUI
  - Pulse
  - Arke
---

# rustyfiles：能在 GPU 和 CPU 之间切换的 Windows 文件管理器

打开一台已经离线的 NAS，等几秒才知道连不上，这很正常。麻烦的是，等待期间连切回本地下载目录都做不到。

[rustyfiles](https://rustyfiles.com/) 用 Rust 重新实现了文件资源管理器的常用功能。它把磁盘操作移到后台，还改了 Zed 的 GPUI 渲染后端：在 Windows 上，即使显卡正忙着跑游戏或渲染视频，文件窗口也可以交给 CPU 来画。

<!-- more -->

## 先从一个项目文件夹说起

<figure markdown="span">
  ![rustyfiles 深色主题下的项目目录和侧栏固定文件夹](<https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/rustyfiles-projects.png>){ loading=lazy width="900" }
  <figcaption>设计稿、表格、视频和 PDF 放在同一个项目目录里。图源：<a href="https://rustyfiles.com/">rustyfiles 官网</a>。</figcaption>
</figure>

假设要把图中的项目整理成一份交付包。左边打开项目，右边打开交付目录，用双窗格挑文件，比在两个重叠的窗口之间拖放方便。几个功能正好可以连着用：

1. **先看内容**。选中 `pitch-deck.pdf`，按 ++space++ 调出 DirectLook，再用方向键切到下一个文件。图片、音视频、代码和压缩包也能预览。预览器单独运行，关闭预览后仍回到原来的目录。
2. **整理版本**。用颜色标签区分待确认和可交付的文件，批量改名。代码目录可以显示 Git 状态，方便核对哪些文件还在改动。
3. **检查压缩包**。ZIP、7z 和 RAR 可以像目录一样进入。只想确认里面有没有漏掉 PDF，不必先把整包解压到桌面。误改名或移错文件时，可以用 ++ctrl+z++ 撤销。

另一台电脑也装了 rustyfiles 的话，可以在同一局域网里用 **Ferry** 直接发送文件夹。首次配对时两边核对六位数字，传输中断后可以续传。图里右侧就是接收方看到的请求。

<figure markdown="span">
  ![Ferry 的设备列表、配对按钮和接收文件提示](<https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/rustyfiles-ferry.png>){ loading=lazy width="900" }
  <figcaption>Ferry 可以在附近的设备间传输文件，也能测试两台电脑之间的速度。图源：<a href="https://rustyfiles.com/">rustyfiles 官网</a>。</figcaption>
</figure>

## 读目录和画窗口，是两件事

大目录里最先需要的是文件名，图标、缩略图和右键菜单都可以稍后再取。rustyfiles 把列目录、加载图标和执行复制等工作放到界面线程之外。即使网络盘还没响应，窗口也能继续处理点击和键盘输入。**这缩短的是人等界面的时间**，并不会让断开的 NAS 更快连上。

另一个问题出在显卡上。[上一篇介绍的 Zed](zed-vs-winc.md) 用 GPUI 绘制编辑器。rustyfiles 也用了 GPUI 和 Longbridge 的 GPUI Kit，不过它在[项目依赖](https://github.com/gelenmedya/rustyfiles/blob/main/Cargo.toml)里替换了 GPUI 的 Windows 平台层，给同一扇窗口准备了两条绘制路径：

| 路径 | 由谁绘制 | 适用场景 |
| --- | --- | --- |
| Direct3D 11 硬件设备 | GPU | 日常浏览、滚动文件列表，让 CPU 留出余力处理其他任务 |
| Direct3D 11 WARP | CPU | 显卡吃紧或没有可用的硬件设备时，改由微软的软件光栅器绘制 |

按[渲染分支的设计说明](https://github.com/gelenmedya/gpui-pre-windows/blob/2db16dabfd5cba5b61da3ee512605d5e7150f6c8/FORK.md)，自动模式会监测负载，在旧设备继续绘制时准备好新设备，再切换整个窗口。两条路径运行同一套着色器。它和 Winc 的区别就在这里：Winc 从一开始就用 CPUI 画界面，rustyfiles 则保留 GPUI，只在需要时换掉绘制设备。

## 打开十万个文件，101 ms 是怎么测的？

下表摘自 [rustyfiles 官网的速度测试](https://rustyfiles.com/)。计时终点是**目录列表稳定显示**，不是读完十万个文件的内容。项目方还记录了打开目录后的进程私有内存。

| 文件管理器 | 空目录 | 含 10 万个文件的目录 | 私有内存 |
| --- | ---: | ---: | ---: |
| rustyfiles 1.1.5 | 52 ms | 101 ms | 52 MB |
| Arke 0.12 | 74 ms | 111 ms | 73 MB |
| Windows 文件资源管理器 | 972 ms | 1.15 s | 87 MB |
| Files 4.3 | 700 ms | 3.96 s | 278 MB |

测试机是 Ryzen 7 9800X3D、32 GB 内存、NVMe SSD，运行 Windows 11。项目方取三次中位数，主要测试在 2026 年 12 月 8 日完成，系统资源管理器的十万文件成绩来自 12 月 2 日。

这里最影响选择的条件是**程序是否已经在后台运行**。三款第三方工具都已常驻，系统资源管理器则启动了新进程，目录也已有系统缓存。改为从头启动程序后，rustyfiles 和 Arke 分别用了 237 ms 和 362 ms。偶尔才打开一次文件夹的用户，后面这组数字更有参考价值。

## rustyfiles、Pulse 和 Arke 怎么选

- **[rustyfiles](https://github.com/gelenmedya/rustyfiles)**：经常整理大目录、来回翻压缩包，或想在显卡满载时继续流畅操作文件窗口。Windows 版面向 Windows 11，支持 x64 和 ARM64。
- **[Pulse](https://github.com/jimmgreen/pulse)**：手里有大量中文命名的素材，可以用拼音首字母搜索，用照片墙筛图，再把素材、项目和交付目录存成三栏工作区。上表没有测 Pulse，不能据此推断它的内存占用。
- **[Arke](https://github.com/Koimsurai/Arke)**：同样用 Rust 编写，支持 Windows 10 和 11，提供单文件便携版。竖排标签、双窗格同步浏览和目录比较，适合经常核对两份目录的人。

如果只是在 rustyfiles 和 Arke 之间犹豫，表里的 10 ms 差距很难成为决定因素。可以先不接管 ++win+e++，拿自己最常用的照片目录和网络共享试一遍。rustyfiles 还把测速入口放在了 **Settings → Speed test**，方便在自己的磁盘上复测。
