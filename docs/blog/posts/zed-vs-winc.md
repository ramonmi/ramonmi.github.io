---
date: 2026-12-11
authors:
  - ramonmi
categories:
  - Windows
tags:
  - Rust
  - Zed
  - Winc
  - GPUI
  - CPUI
---

# Zed 与 Winc：两款 Rust 编辑器，为什么一个用 GPU，一个用 CPU？

给一个函数改名，要在十几个文件里核对调用位置；打开一份上百 MB 的日志，可能只想搜出一行报错。前者希望编辑器了解整个项目，后者恨不得它只管眼前这一个文件。

Windows 上的 [Zed](https://zed.dev/windows) 和 [Winc](https://winc.si/zh-cn/) 都用 Rust 编写，连界面框架也是各自团队做的。Zed 用 GPUI 把绘制交给显卡，Winc 用 CPUI 在 CPU 上绘制。两种做法对日常编辑和内存占用有什么影响？

<!-- more -->

## Zed：在搜索结果里直接改代码

Zed 有个很适合跨文件修改的功能，叫 [Multibuffer](https://zed.dev/docs/multibuffers)。比如要改一条报错文案，在整个项目里搜索旧文案，结果可能分散在源代码、测试和文档里。Zed 把这些片段放进同一张可编辑的页面，每段都连着原文件。

<figure markdown="span">
  ![Zed 在 Windows 上并排显示跨文件引用和内置终端](<https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/zed-windows-multibuffer.webp>){ loading=lazy width="900" }
  <figcaption>上方是不同源文件里的引用，下方是终端。图源：<a href="https://zed.dev/windows">Zed for Windows</a>。</figcaption>
</figure>

假设有两处测试专门验证旧文案，不能一起替换。可以按住 ++alt++ 单击需要修改的位置，放下多个光标，一次输入，再按 ++ctrl+s++ 保存涉及的文件。比起逐个跳转，最大的好处是修改时还能看见其他调用处的上下文。

如果代码放在 WSL 里，Zed 可以直接连接发行版，在 Windows 窗口里编辑 Linux 项目。平时依赖语言服务器做补全、查引用，或者要让 Agent 参与修改，这些工具也能留在同一个工作区里。

## Winc：查大文件，也能细看一次提交

Winc 适合随手打开日志、配置文件和 Markdown。Windows 版提供便携 ZIP，Git、终端和 SSH 可以分别关闭。只想看文件时，可以把它当轻量文本编辑器用；打开代码仓库时，它也能在不启动语言服务器的情况下做定义跳转和用法查找。

<figure markdown="span">
  ![Winc 在文件树旁并排对照 Git 版本与工作区的代码](<https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/winc-diff-zh.png>){ loading=lazy width="900" }
  <figcaption>左侧是 HEAD，右侧是工作区，连线标出改动前后的对应位置。图源：<a href="https://winc.si/zh-cn/">Winc 中文官网</a>。</figcaption>
</figure>

图里是 Winc 的 Git 差异视图。比如修改主题时顺手调整了格式，提交前可以并排检查词级差异，按块暂存，或只勾选需要提交的行。写博客还可以直接预览 Markdown 里的公式和 Mermaid 图，不用每改一处就切到浏览器。

## GPUI 和 CPUI 的区别

**谁负责画图**和**界面状态怎么管理**是两个问题。前者区分 GPU 加速和 CPU 软件绘制，后者才是保留模式、即时模式的区别。

| 维度 | [GPUI](https://www.gpui.rs/)（Zed） | [CPUI](https://cpui.io/zh-cn/)（Winc） |
| --- | --- | --- |
| 绘制方式 | GPU 加速，Zed 的 Windows 版使用 DirectX 11 | CPU 软件绘制，应用绘制不依赖独立的 GPU 渲染后端 |
| 界面模型 | [混合模式](https://docs.rs/crate/gpui/0.2.2)：保留有状态的视图，需要渲染时再生成元素树 | 即时模式：应用自己保存数据，界面函数按当前数据描述控件 |
| 减少重复工作 | 状态变化时通知相关视图更新，交给 GPU 绘制 | 无变化时不重绘，有变化时只重绘受影响的区域 |

拿一个计数按钮来说，GPUI 可以让计数器视图一直存在，数值变化时重新生成按钮和文字；CPUI 则在执行界面函数时得到按钮有没有被点击的结果，据此修改计数。**即时模式不等于空闲时也在不停刷屏**，CPU 绘制也不意味着每敲一个字都要重画整扇窗口。

## 内存占用：先看窗口，再看编辑器

[CPUI 团队的对比测试](https://cpui.io/zh-cn/guides/performance/)给了一个少见的同场景样本：两个框架各画一行中文、一个计数按钮和一个输入框。测试机为 Apple M4 Pro、24 GB 内存，运行 macOS，屏幕刷新率 120 Hz，缩放 2 倍。下表是包含 GPU 内存在内的 `phys_footprint`，取每轮采样中位数，列出三轮结果的范围。

| 框架与后端 | 窗口大小 | 空闲 | 持续更新计数 |
| --- | --- | ---: | ---: |
| GPUI 0.2.2 / Metal | 800 × 600 | 52–53 MB | 167 MB |
| CPUI 开发版 / CPU | 800 × 600 | 28 MB | 42 MB |
| GPUI 0.2.2 / Metal | 1835 × 1162 | 138 MB | 252–253 MB |
| CPUI 开发版 / CPU | 1835 × 1162 | 53 MB | 118–119 MB |

只改一个数字，正好能发挥局部重绘的优势。更值得注意的是，控件一个没加，单是把窗口放大，两个框架的内存就都涨了。按测试方的拆解，800 × 600 的窗口在 2 倍缩放下，仅一张 32 位画面缓冲就要约 7.5 MB。

**这不是两款编辑器在 Windows 上的内存排名**。完整应用还有文件内容、项目索引、语言服务器等开销。公开记录里有两个不同的使用场景：

- [Winc 项目自测](https://github.com/DEEIX-AI/Winc/blob/main/README.zh-CN.md)：在 macOS 上冷启动到首帧为 95 ms，打开 100 MB 文件时占用 35 MB。首帧出现不等于整个文件已解析完成。
- [Koimsurai 的 Zed 迁移记录](https://koimsurai.com/en/blog/why-i-switched-to-zed)：远程开发时打开一个项目，本地两个 Zed 进程合计 204 MB。这个数字不含远端进程，也不是空窗口的开销。

我会把 **Zed 留给需要跨文件修改的项目，Winc 留给日志、配置和快速审阅**。如果只想留一个，不妨让两者先打开同一份日志，再打开同一个仓库。固定窗口大小，等索引完成，把编辑器和语言服务器分开记账，才能看出日常工作里究竟是哪一部分吃掉了内存。
