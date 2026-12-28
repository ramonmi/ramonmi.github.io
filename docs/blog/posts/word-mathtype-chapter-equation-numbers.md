---
date: 2026-12-10
authors:
  - ramonmi
categories:
  - Microsoft Office
tags:
  - Word
  - MathType
  - 公式编号
  - 论文排版
---

# Word 中插入带章节号的右编号 Mathtype 公式

论文里的公式通常需要独立成行，公式本身在版心居中，编号靠右并带上章节号，例如第 1 章第一条公式显示为“(1-1)”，第 3 章第二条公式显示为“(3-2)”。如果公式和编号靠空格或手动输入数字排版，调整页边距、插入新公式后都很难维护。

本文以 Windows 桌面版 Word 和 MathType 7 加载项为例，设置按章重置的公式编号，保存公式字号预置便于格式化，并通过公式段落样式的制表位让公式居中、编号右对齐。

<!-- more -->

## 准备章节编号

先让 Word 的章标题具有自动编号，MathType 在对于的章节通过 *插入下一章* 或 *插入下一个分节符* 保证公式中的章节编号和标题章节编号对应：

1. 将章标题应用“标题 1”样式。
2. 在“开始 → 多级列表”中选择或定义与标题样式关联的编号，使一级标题按章递增。
3. 检查标题实际显示的章号是连续的数字。不要只在标题文字前手动输入数字。

本文只把一级标题作为章号。如果论文用二级标题作为公式编号的分隔级别，应在 MathType 中选择对应级别，并按学校模板调整显示格式。

## 设置 MathType 章节分隔符

打开 Word 的“MathType”选项卡，在“章 & 节”菜单中插入章节分隔符。分隔符告诉 MathType 章节从哪里开始，并在新章重置公式计数。

1. 将光标放在第一章标题之后正文内容之前，选择“MathType → 章 & 节 → 插入分隔符...”，选择“章 → 新的章 → 章编号设为1”，点击确定即可插入“**公式章 1 节 1**”。
    - 在文档中首次插入右编号公式时，如果 MathType 提示文档尚无章节分隔符，也可以确认由它在文档开头创建。
2. 每到一个新章，在章标题之后正文内容之前，选择“插入下一章”插入“**公式章 (下一章) 节 1**”。
3. 若后续在章节之间插入或删除章节，检查分隔符位置与标题编号是否仍对应。

下图示例是在 MathType 的“章 & 节”菜单中选择插入分隔符...。设置菜单中的“新的章 → 章编号”为 1，用于建立章节边界。

![MathType 章与节菜单中插入第一章](https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/thesis-equation-chapter.png){ loading=lazy width="900" }

下图示例是在 MathType 的“章 & 节”菜单中选择插入下一章。插入的“(下一章)”分隔符将文章内容推进到下一个章号。

![MathType 章与节菜单中插入下一章](https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/thesis-equation-chapter-next.png){ loading=lazy width="900" }

!!! note "先插入分隔符再编号"
    MathType 需要先知道章节边界，才能生成按章重置的公式编号。第一章的分隔符通常位于文档开头，之后每章都要有相应分隔符。

## 设置公式编号格式

在 Word 的“MathType”选项卡中打开“插入编号 → 格式化”，选择简单格式，取消勾选“节编号”并勾选“章编号”，“公式编号”保持勾选。将附件设为圆括号，将分隔符设为连字符，预览应为 `(1-1)`。

![MathType 公式编号格式设置为章节号和公式号](https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/thesis-equation-format.png){ loading=lazy width="900" }

也可以使用高级格式，输入 `(#C1-#E1)`。其中 `#C1` 表示一级章节号，`#E1` 表示该章中的公式序号，前后括号和中间的连字符是固定字符。

确认编号设置后，如果 MathType 提示插入公式编号时需要建立章节分隔符，可按提示在文档开头创建。也可以勾选“总是用第 1 章、第 1 节开始新文档”，让新文档默认从第一章、第一节起算。

![首次插入公式编号时设置章节和节的起始编号](https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/thesis-equation-number.png){ loading=lazy width="900" }

## 插入右侧编号公式

将光标放在公式所在段落，选择“MathType → 右编号”插入公式。MathType 会创建公式对象并把编号放在右侧。输入或编辑公式后，选中公式编号按 ++f9++ 更新编号，检查编号是否与所在章节匹配。

对新公式重复使用右编号命令即可。公式编号由 MathType 管理，不要手动覆盖编号文字。调整章节分隔符或公式顺序后，可通过“MathType → 插入编号 → 更新”刷新编号。

## 引用公式

将光标放在需要插入引用的位置，例如“如式”“所示”之间，选择“Mathtype → 插入引用”，随后双击对应的公式编号即可。

![MathType 公式插入引用](https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/thesis-equation-cite.png){ loading=lazy width="900" }

## 设置并保存公式字号

MathType 公式使用自己的字号设置。编辑任意一个 MathType 公式，打开“大小 → 定义”，设置完整字号以及下标、子下标、符号等相对大小。下面的数值只是界面示例，实际应按学校模板指定的正文字号和公式规范设置。

![MathType 定义公式字号及上下标比例](https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/thesis-equation-size.png){ loading=lazy width="900" }

设置好之后，可选中“用于新公式”，让后续新建的公式使用该字号。若要把设置保存成可重复调用的文件，在 MathType 窗口选择“预置 → 公式预置 → 保存到文件”，为预置文件选择易识别的名称和位置。

![将 MathType 公式预置保存到文件](https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/thesis-equation-save.png){ loading=lazy width="900" }

插入新公式前，在 MathType 中选择“格式化 → 公式预置 → 从 Mathtype 预置文件加载...”，再选择保存的 `.eqp` 预置文件。

![在 Word 中选择 MathType 预置文件并应用公式格式](https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/thesis-equation-preset-size.png){ loading=lazy width="900" }

对于已经插入的公式，也可以在 Word 的“MathType → 格式化公式”对话框中指定 MathType 预置文件，并选择应用范围。设置为“用于新公式”可统一之后插入的公式；对已有公式的整体格式化则按对话框中的范围执行，完成后抽查分式、上下标和大型符号。

![在 Word 中选择 MathType 预置文件并应用公式格式](https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/thesis-equation-format-size.png){ loading=lazy width="900" }

## 调整公式段落样式的制表位

公式编号通常使用 `MTDisplayEquation` 样式。修改样式为这个段落样式设置两个制表位，就能让公式落在版心中央，同时让编号贴近版心右边界。

这两个制表位数值对应示例文档的版心宽度。纸张大小、页边距、装订线或字体变化后，版心宽度也会变化。可在“布局 → 页面设置”中确认纸张和页边距，再按版心宽度调整两个位置：居中位于版心宽度的一半，右对齐位于版心右边界。

以下图为例，纸张宽度 21 厘米，页边距内侧和外侧均为 3 厘米，装订线 1 厘米，则版心宽度为 \(21 - 3 - 3 - 1 = 14\) 厘米。

![检查纸张大小和页边距以确定版心宽度](https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/thesis-equation-page.png){ loading=lazy width="900" }

设置完成后插入一条较短公式和一条较长公式，确认短公式仍在版心中央、编号靠右且未与公式重叠。长公式如果超出版心，需单独调整断行或公式结构。

1. 在 Word“开始”选项卡打开样式窗格，找到 `MTDisplayEquation`，右键选择“修改”。
2. 选择“格式 → 制表位”。清除原有居中和右对齐制表位，即图中的居中位置 `20.19` 字符和右对齐位置为 `40.48` 字符制表位
3. 设置一个居中制表位，输入 7 厘米，和一个右对齐制表位，输入 14 厘米，按“设置”确认后会自动转换为字符数。
4. 在样式修改窗口选择应用范围。若希望后续文档也采用此样式，可选“基于该模板的新文档”，并确认保存模板。

![修改 MTDisplayEquation 样式并打开制表位设置](https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/thesis-equation-style.png){ loading=lazy width="900" }

![为公式样式设置居中和右对齐制表位](https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/thesis-equation-tab-size.png){ loading=lazy width="900" }

## 更新与检查

章节标题、公式顺序或页面设置发生变化后，检查以下内容：

- 每章都设有与标题层级匹配的 MathType 章节分隔符。
- 第一章的首条公式显示为 `(1-1)`，第三章第二条公式显示为 `(3-2)`。
- 同一章新增公式后，后续公式序号顺延；进入新章后序号从 1 开始。
- 公式段落仍应用 `MTDisplayEquation` 样式，公式居中、编号右对齐。
- 公式字号与模板要求一致，尤其检查上下标、分式和大型符号。

章节或公式移动后，使用 MathType 的编号更新功能刷新序号，并从文档前部到后部抽查编号。导出 PDF 前再检查公式与编号是否被分页、裁切或重叠。
