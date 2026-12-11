---
date: 2026-11-13
authors:
  - ramonmi
categories:
  - AI Agents
tags:
  - Microsoft 365
  - Office
  - Claude
  - Word
  - Excel
  - PowerPoint
---

# 在 Microsoft Office 中使用 AI Agent

写文档、分析表格、制作演示文稿时，常见的 AI 工作流是在 Office 和聊天窗口之间复制粘贴。另一种思路是把助手放进 Word、Excel 或 PowerPoint，让它在当前文件的上下文中协助处理任务。

本文整理 Claude for Microsoft 365 及其他办公助手的入口、安装思路和使用边界。工具能读取和修改什么、是否支持指定模型或自定义 API，仍要以实际版本、账号权限和组织策略为准。

<!-- more -->

## 先分清：聊天助手和办公 Agent

普通聊天助手可以根据粘贴的内容提出建议，但通常不知道文档的完整结构。Office 加载项则运行在办公应用中，有机会利用应用提供的接口读取或修改内容：例如在 Word 中提出文本修改，在 Excel 中处理单元格和公式，或者在 PowerPoint 中编辑幻灯片。

这不意味着所有加载项都能操作所有对象，也不意味着跨应用共享上下文一定开启。选择工具时，应分别确认应用支持范围、文档访问权限、账号与订阅要求，以及具体操作是否需要人工确认。

## Claude for Microsoft 365

[Claude for Microsoft 365](https://claude.com/claude-for-microsoft-365) 将 Claude 集成到 Office 工作流中。官方介绍了 Word、Excel 和 PowerPoint 等应用内的使用场景，例如在 Word 中以修订方式编辑、在 Excel 中处理公式，以及在 PowerPoint 中制作或调整演示文稿。

| 应用 | 可以尝试的任务 | 人工检查重点 |
| --- | --- | --- |
| Word | 根据现有文档润色段落、整理结构、处理批注 | 修订内容、事实、引用、样式和编号 |
| Excel | 解释公式、检查数据、建立分析模型 | 公式引用、单位、缺失值和计算结果 |
| PowerPoint | 按资料制作提纲、调整页面内容 | 数字来源、图表、版式和母版 |

Word 的修订功能适合把 AI 当作协作者：先要求它提出修改，再逐条检查、接受或拒绝。即使修改以修订形式呈现，也不代表事实、引文和格式一定正确。重要文件应先保存副本。

官方还介绍了跨应用延续上下文的能力，例如从表格分析过渡到报告或演示文稿。具体能否访问其他文件、哪些上下文会被共享，取决于产品版本、登录方式和授权；不要把它理解成可以无条件读取电脑上的所有文件，或所有打开的文件都会自动同步。

### 安装和开始使用

1. 从 [Microsoft Marketplace 的 Claude for Microsoft 365 页面](https://marketplace.microsoft.com/en-us/product/wa200010725) 查看发布者、支持的应用和版本，再按页面指引获取加载项。组织账号可能需要管理员部署或批准。
2. 在 Word、Excel 或 PowerPoint 的加载项入口打开插件。可选择[登录 Claude 官方订阅](#claude-official-login)，也可参考[通过网关使用其他模型](#claude-word-gateway)。订阅、地区、组织策略和可用功能可能变化，安装前后都应以官方说明及实际界面为准。
3. 用一份不含敏感信息的副本测试，明确告知助手操作范围和期望结果。例如：

    > 请审阅当前文档的摘要，仅提出语言和结构上的修改；保留原有数据、引用及标题编号，不要自行补充事实。完成后说明修改了哪些内容。

4. 在 Word 中检查修订和批注；在 Excel 中抽查公式及关键结果；在 PowerPoint 中逐页核对内容和版式，再决定是否保存或分享。

Marketplace 还可找到分别面向 [Word](https://marketplace.microsoft.com/en-us/product/wa200010453)、[PowerPoint](https://marketplace.microsoft.com/en-us/product/WA200010001) 和 [Excel](https://marketplace.microsoft.com/en-us/product/WA200009404) 的 Claude 加载项条目。单应用条目与统一入口的安装和账号要求不一定相同，应查看各自的说明，避免将商店显示的兼容列表直接等同于所有版本都能正常使用。

### 使用 Claude 官方订阅登录 { #claude-official-login }

在加载项欢迎界面选择 **Log in**，按提示使用符合条件的 Claude 官方账号登录；如没有账号，可查看 **Sign up** 入口和官方订阅说明。账号、订阅方案、支持地区和组织权限均需满足产品要求，具体以登录界面及官方说明为准。

如果计划使用其他模型，不选择 **Log in**，而是参考[以 Claude for Word 为例连接网关](#claude-word-gateway)。

### 如果需要使用其他模型

Claude Office 插件可使用符合条件的 Claude 官方账号和订阅；但在中国大陆，官方服务的地区可用性和支付条件会让直接订阅变得困难。具体以 [Claude 支持地区](https://www.anthropic.com/supported-countries)和账号实际可用的订阅方式为准，不应将网关视为绕过地区限制或服务条款的保证。

有用户希望通过自定义 Provider 接入其他模型：在模型名受限制、只能选择 Claude 官方模型名的配置场景中，客户端发出的名称与上游模型名可能不一致。这时需要**模型映射或别名**；如果双方使用的 API 协议也不同，还需要**协议转换**。Claude for Word 的截图展示了 Gateway 地址和 Token 入口；不同加载项、版本及账号的支持范围可能不同。能填写网关地址不代表任意网关和上游模型都已经验证兼容。

| 目标上游 | 需要考虑的问题 | 网关的作用 |
| --- | --- | --- |
| DeepSeek API | [官方 API](https://api-docs.deepseek.com/guides/anthropic_api) 支持 Anthropic 格式，但客户端发送的模型名和目标模型仍需匹配 | 可通过别名将 Claude 名称映射到指定 DeepSeek 模型；官方接口也有自动映射，未必需要网关 |
| OpenAI OAuth / Codex | 客户端使用 Anthropic 格式，而上游使用 Codex Responses 相关接口 | 需要支持相应方向的协议转换，并将 Claude 名称路由到可用的上游模型 |

DeepSeek 当前文档说明，其 Anthropic 兼容接口对部分 Claude 模型名会自动映射到 DeepSeek 模型。因此，如果插件能够直接访问该接口，且默认映射满足需求，**不一定需要单独部署代理**；想指定其他映射或上游接口不提供别名时，可再考虑网关。上游自动映射的目标、计费和兼容范围可能变化，应以官方文档为准。

``` mermaid
flowchart LR
  A[Claude Office 插件] -->|Claude 模型名| B[CLIProxyAPI 或 magpie]
  B -->|模型映射| C[DeepSeek Anthropic 接口]
  B -->|模型映射和协议转换| D[OpenAI OAuth / Codex]
```

这是一张**条件性接入示意图**：前提是插件允许配置可访问的自定义服务地址和凭据，网关版本支持对应上游及转换方向，且账号和服务条款允许该用法。浏览器、桌面端和服务端请求的网络位置可能不同，本机地址不一定可达；流式输出、工具调用和文件处理也需要分别测试。

可以优先考虑 [CLIProxyAPI 和 EasyCLIProxyAPI](model-alias-and-api-proxy.md#cliproxyapi)，也可以评估 [magpie](model-alias-and-api-proxy.md#magpie)。前者适合需要配置兼容接口与模型路由的场景；后者提供供应商、Agent 和本地网关的集中管理。OAuth 接入不等于 OpenAI 官方 API 密钥，也不代表所有订阅都授权第三方网关使用。

#### 以 Claude for Word 为例连接网关 { #claude-word-gateway }

以下截图展示 Claude for Word 中的网关入口。先启动 CLIProxyAPI 或 magpie，配置可用的上游和必要的模型别名，确认网关允许插件访问，并准备访问**网关自身**的地址和 Token。网关的配置方法分别见 [CLIProxyAPI / EasyCLIProxyAPI](model-alias-and-api-proxy.md#cliproxyapi) 和 [magpie](model-alias-and-api-proxy.md#magpie)。

1. 在 Word 中打开 Claude 加载项。在欢迎界面选择 **Cloud provider or gateway**，而不是用于 Claude 官方账号登录的 **Log in**。

    ![Claude for Word 欢迎界面中的 Cloud provider or gateway 入口](<https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/ScreenShot_2026-12-11_185715_095.png>){ loading=lazy width="900" }

2. 在“Connect another way”中选择 **Gateway**。在 **Gateway URL** 填写 CLIProxyAPI 或 magpie 提供的网关地址，在 **Token** 填写访问该网关的密钥，再选择 **Continue**。

    ![Claude for Word 网关地址与 Token 输入界面](<https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/12/ScreenShot_2026-12-11_185735_803.png>){ loading=lazy width="900" }

3. 连接后使用不含敏感信息的文档测试简单请求，再检查修订、流式输出和工具调用是否正常；结合网关日志或上游用量核对实际调用的模型。不要仅凭连接成功就认定所有 Office 功能兼容。

!!! warning "接入前检查"
    网关地址和 Token 不等同于上游模型服务的地址和 API Key；地址格式以网关及插件实际要求为准。插件运行的环境必须能访问网关，浏览器安全策略和组织网络策略也可能影响连接。仅本机使用时优先限制本机访问，不要将无认证网关暴露到公网。

实际接入时还要核对插件发送的模型名与网关别名、协议转换方向、组织策略及上游服务条款。即使可以填写地址，也不能保证任意模型、账号或第三方服务都能工作；OAuth 订阅不必然授权第三方网关使用。网关和上游可能接触文档内容，应先确认隐私政策与实际费用。

### 与独立 AI 工作空间怎么选

直接在 Office 中工作，优点是保留已有文档、表格或演示文稿的编辑和审阅流程；如果最终成果要交给团队继续使用原文件，这尤其方便。独立 AI 工作空间则可能更适合先收集资料、组织想法或创建初稿，再导入 Office。

Claude 也在发展自己的办公工作流：其[产品介绍](https://claude.com/product/overview)展示了让 Claude 制作文档、表格和演示内容的场景。它与 Office 加载项是不同的使用入口，不能把生成办公文件直接等同于已经推出独立的 Word、Excel、PowerPoint 替代应用；具体产品及可用情况应以官方发布为准。

!!! note "关于插件的后续支持"
    独立工作流的发展不代表 Microsoft 365 加载项已经停止维护。[官方产品页面](https://claude.com/claude-for-microsoft-365)仍介绍该加载项，但未来的生命周期和支持计划需要以 Anthropic 公告为准。依赖插件的团队宜保留可编辑的原始文件与备选工作流。

比较时不要只看能否生成文字：还要测试修订、公式、图表、母版和协作权限是否符合实际工作流。跨文件的大批量处理也不应假定单个 Office 加载项已经覆盖。

## 其他可关注的工具

``` mermaid
flowchart LR
  A[办公任务] --> B[Office 加载项]
  A --> C[独立 AI 工作空间]
  B --> D[Sally Suite]
  B --> E[ChatGPT 官方]
  B --> F[CoreGPT]
  C --> G[生成初稿或办公文件]
```

上图按使用入口区分工具，不表示这些产品的模型、订阅或功能相同。选择时除了看效果，还要核对发布者、支持的平台、费用和数据去向。

### Sally Suite

[Sally Suite](https://sallybot.cn/introduction) 是基于 Agent 的办公助手平台，提供 Microsoft Office 和 WPS Office 插件。其官网列出的 Office 支持范围包括 Word、Excel、PowerPoint 和经典版 Outlook；WPS 支持文档和表格，安装与具体功能应以对应版本说明为准。

它支持 DeepSeek、Kimi、MiniMax、GLM 等国产模型，也允许添加自己的模型。除了通用写作助手，官网还介绍了面向学术写作、数据分析、演示文稿、公式和图表等任务的专用 Agent；各 Agent 支持的软件不同，选择前应查看具体支持范围和模型配置说明。

### ChatGPT 与 Office

[ChatGPT 官方 Office 插件](https://marketplace.microsoft.com/en-us/product/WA200010215)支持 Word、Excel 和 PowerPoint，可在办公应用中协助处理文档、表格和演示文稿。安装后，官方文档要求使用具有相应权限的 **ChatGPT 账号登录**。

ChatGPT 官方插件通过 OpenAI 账号使用，不支持配置其他模型或自定义 Provider。选择名称包含 ChatGPT 的其他加载项时，应核对发布者：第三方插件的登录、计费和模型支持可能不同。

### CoreGPT

[CoreGPT](https://coregptapps.com/) 是面向 Microsoft 365 和 Google Workspace 的第三方 AI 助手。官网展示了在 Word 侧边栏起草文本、在 Excel 中协助生成公式、在 PowerPoint 中制作幻灯片等场景，适合希望在熟悉的办公应用中完成初稿和常规编辑的用户。

根据 [CoreGPT 帮助中心](https://help.coregptapps.com/getting-started/overview)，它提供 OpenAI、Anthropic 和 Google 的模型；在 Word、Excel、Google Docs 和 Sheets 中，用户可以选择模型，其他应用则由产品为任务选择模型。可用模型受应用及套餐影响。

CoreGPT 使用自己的订阅和模型列表，不支持自定义 Provider；支持多家模型并不意味着可以将任意兼容 API、第三方网关或模型接入。具体可用模型、订阅和数据处理政策应以 CoreGPT 的说明为准。

**综合推荐 Claude for Microsoft 365 和 Sally Suite**：前者适合重视 Office 原生编辑与审阅、希望使用 Claude 工作流的用户；后者支持 Office、WPS 和多种国产模型，更适合需要国产模型或同时使用 WPS 的场景。Claude 的第三方网关兼容性仍需按下文测试，具体选择还应考虑账号、费用与数据安全。

安装任何加载项之前，尤其要检查它申请的文件权限、服务商的数据留存与使用政策，以及是否允许处理单位或客户资料。不要向不可信的插件提供 API 密钥或敏感文档。

## 参考

- [Claude for Microsoft 365](https://claude.com/claude-for-microsoft-365)
- [Claude for Microsoft 365：Microsoft Marketplace](https://marketplace.microsoft.com/en-us/product/wa200010725)
- [CoreGPT 官网](https://coregptapps.com/)
- [Sally Suite 产品介绍](https://sallybot.cn/introduction)
- [Claude 产品介绍](https://claude.com/product/overview)
- [Claude 支持的国家和地区](https://www.anthropic.com/supported-countries)
- [DeepSeek：Anthropic API 兼容接口](https://api-docs.deepseek.com/guides/anthropic_api)
