# AGENTS.md

## 项目概览

- 项目名：ramonmi.github.io（Ramon's Notes）
- 类型：个人博客 / 笔记站点，部署在 GitHub Pages
- 站点地址：https://ramonmi.github.io/
- 仓库：https://github.com/ramonmi/ramonmi.github.io（`origin`，主干分支 `main`）
- 内容语言：中文为主，Markdown 写作
- 项目起始日期：2023-01-20

## 技术栈与架构

| 组件 | 说明 |
|---|---|
| 静态站点生成器 | [Zensical](https://zensical.org)（MkDocs 系，TOML 配置） |
| 构建配置 | 根目录 `zensical.toml` |
| 内容源 | `docs/`（Markdown） |
| 构建产物 | `site/`（已 gitignore，由 CI 生成） |
| 运行时 | Python >= 3.14（见 `.python-version`） |
| 依赖管理 | `uv`（`pyproject.toml` + `uv.lock`，dev 依赖 `zensical`） |
| 部署 | GitHub Actions（`.github/workflows/gh-pages.yml`） |

## 目录结构

```text
.
├── .github/workflows/gh-pages.yml   # CI/CD：push main 自动构建并部署
├── .vscode/settings.json            # Markdown 4 空格缩进
├── .gitattributes                   # * text=auto eol=lf
├── .python-version                  # 3.14
├── pyproject.toml                   # uv 项目元数据
├── uv.lock                          # 依赖锁文件
├── zensical.toml                    # 站点核心配置（导航/主题/扩展）
├── docs/                            # 内容源（Markdown）
│   ├── index.md                     # 首页
│   ├── about-me.md                  # 关于页
│   ├── assets/                      # favicon、logo 等静态资源
│   ├── blog/                        # Blog 插件入口与文章
│   │   ├── index.md                 # Blog 首页
│   │   └── posts/                   # 博客文章
│   └── ai-agents/                   # AI Agent 文档
└── site/                            # 构建产物（忽略）
```

## 核心配置（zensical.toml）

- site 元信息：`site_name`、`site_description`、`site_author`、`site_url`、`copyright`
- `docs_dir = "docs"`，`site_dir = "site"`，`use_directory_urls = true`
- `repo_url` / `edit_uri`：指向 GitHub 仓库，支持 "Edit this page"
- 导航：`nav` 显式定义，一级包括 Home / AI Agents / Blog / About；新增独立文档需同步更新 `nav`
- 主题：`variant = "modern"`，`language = "zh"`，favicon/logo 为 `assets/favicon.svg`
- 配色：三套 palette（跟随系统 / light / dark）
- 功能开关：`navigation.*`、`search.*`、`toc.*`、`content.*` 等大量特性（见 `[project.theme].features`）
- Markdown 扩展：admonition、attr_list、footnotes、toc、pymdownx 全家桶（highlight、superfences、tabbed、tasklist、emoji 等）、mermaid 自定义 fence、glightbox
- 社交媒体：`[project.extra.social]`（GitHub、Email）

### Blog 插件

- 插件在 `[project.plugins.blog]` 启用。博客入口是 `docs/blog/index.md`，文章放在 `docs/blog/posts/`。
- 新文章需在 front matter 中设置 `date`；可用 `categories` 分类，例如：
  ```yaml
  ---
  date: 2026-06-22
  categories:
    - Rime
  ---
  ```
- 在首页摘要结束处插入 `<!-- more -->`。Blog 首页会显示分隔符之前的内容和“继续阅读”链接；没有分隔符时会显示全文。
- `nav` 只添加 `blog/index.md` 入口，不逐篇列出文章。文章列表由插件显示在 Blog 首页正文中。

### Redirects 插件

- 插件在 `[project.plugins.redirects]` 启用，旧路径映射集中写在 `zensical.toml` 末尾的 `[project.plugins.redirects.redirect_maps]` 子表中，每条映射单独一行。
- 重命名或迁移 Markdown 页面时，若旧页面 URL 已发布，应保留从旧源路径到新源路径的映射，路径相对于 `docs/`，例如：
  ```toml
  [project.plugins.redirects.redirect_maps]
  "miscellaneous/old-page.md" = "blog/posts/new-page.md"
  ```
- 新目标使用 `docs/` 内的 Markdown 源路径，不写生成后的 HTML 路径；新增迁移时保持一条映射一行，便于审查和维护。

## 构建与部署

本地构建路径（依赖 uv 与 zensical）：

```bash
uv run zensical build --clean
```

CI 流程（`.github/workflows/gh-pages.yml`）：

1. push 到 `main` 触发
2. `actions/checkout` + `actions/setup-python`（Python 3.14） + `astral-sh/setup-uv`
3. `uv sync --all-extras --dev`
4. `uv run zensical build --clean`
5. `actions/upload-pages-artifact` 上传 `site/`，`actions/deploy-pages` 发布

## 开发约定

- 新增/修改文档：编辑 `docs/` 下 Markdown，必要时同步 `zensical.toml` 的 `nav`
- 静态资源放入 `docs/assets/`
- 提交信息遵循 Conventional Commits（见全局规范）
- 不在 `site/`、`.venv/`、`.cache/` 中提交内容（均已 gitignore）
- 不直接修改 `uv.lock`，依赖变更通过 `uv` 管理

## Zensical 依赖更新

更新 Zensical 时，根据是否需要调整 `pyproject.toml` 中的版本约束选择命令。不要手动编辑 `uv.lock`。

- 只升级锁文件中的 Zensical 版本，保留 `pyproject.toml` 当前约束：
  ```bash
  uv lock --upgrade-package zensical
  uv sync
  ```
- 需要调整最低版本约束时，用 `uv add` 更新项目依赖。例如：
  ```bash
  uv add "zensical>=0.0.50"
  ```
  将示例版本替换为目标最低版本；`uv add` 会更新 `pyproject.toml`、`uv.lock` 和项目环境。
- 需要放宽现有锁定并解析最新兼容版本，同时更新项目约束时：
  ```bash
  uv add --upgrade zensical
  ```
  `--upgrade` 可简写为 `-U`。该命令会更新 `pyproject.toml` 和 `uv.lock`，并同步项目环境。
- 更新后查看 `git diff -- pyproject.toml uv.lock`，再运行 `uv run zensical build --clean` 验证站点构建。

## 图片上传与引用

使用 Git Bash 调用 `scripts/image-upload.local.sh`，依赖 curl >= 7.87.0 和 jq。仅上传任务指定的图片，所有路径参数加双引号。

### 配置与存储规则

| 环境变量 | 用途 |
| --- | --- |
| `IMGBED_BASE_URL` | 必填，设为 `https://cloudflare-imgbed-81c.pages.dev` |
| `IMGBED_API_TOKEN` | 必填，由用户会话或运行环境注入；上传需 `upload` 权限，找回链接还需 `list` 权限 |
| `IMGBED_CHANNEL_NAME` | 可选，后台的具体通道名称；只有实际名称为 `Cloudflare R2` 时才设为该值 |
| `IMGBED_LIST_FOLDER` | 可选，仅覆盖查询目录，例如 `BlogImg/2026/09`；默认查询当月 |
| `IMGBED_REFERER` | 可选，图片检查时的来源页；默认博客根地址，用于防盗链检查 |

- Token 通过环境变量传入，不写入源码、文章、日志或 Git；不启用 `set -x` 或 `curl -v` 输出凭据。
- 固定 R2 通道（`uploadChannel=cfr2`），保持 `autoRetry=false`，避免失败后切换其他通道。
- 按 `Asia/Shanghai` 时区自动归档到 `/BlogImg/YYYY/MM`，例如 `/BlogImg/2026/10`；API 发送不带开头 `/` 的相对目录。
- 使用 `uploadNameType=origin` 保留源文件名；同月同名图片上传前确认是否重复，不添加随机前缀。

### 上传、验证与写入文章

在仓库根目录执行，Token 应已配置并导出；将示例路径与图片说明换成任务中的实际值：

```bash
export IMGBED_BASE_URL="https://cloudflare-imgbed-81c.pages.dev"
: "${IMGBED_API_TOKEN:?请先设置图床 API Token}"
export IMGBED_API_TOKEN

if image_url="$(bash "scripts/image-upload.local.sh" upload "docs/assets/example.png")"; then
    if bash "scripts/image-upload.local.sh" check "$image_url"; then
        bash "scripts/image-upload.local.sh" markdown "$image_url" "图片内容说明" 900
    fi
fi
```

`upload` 成功时仅输出一个 URL；脚本优先读取 `publicUrl`，否则使用 `src` 并按需补全图床域名。`check` 不携带上传 Token，验证 HTTP 成功状态及 `image/*` 类型。验证通过后，用 `apply_patch` 将 `markdown` 输出写入目标 `docs/` 文章，并预览图片与点击放大效果；不要自行猜测 URL。

图片引用示例（替换为上传返回的实际链接）：

```markdown
![图片内容说明](https://cloudflare-imgbed-81c.pages.dev/file/BlogImg/2026/10/example.png){ loading=lazy width="900" }
```

需要居中图注时使用 `<figure markdown="span">` 与 `<figcaption>`；当前未启用 `pymdownx.blocks.caption`，不直接使用 `/// caption`。

### 找回链接与失败处理

```bash
bash "scripts/image-upload.local.sh" list "源文件名" 0 20
IMGBED_LIST_FOLDER="BlogImg/2026/09" \
    bash "scripts/image-upload.local.sh" list "源文件名" 0 20
bash "scripts/image-upload.local.sh" --help
```

`list` 每行返回一个候选链接，多个结果需核对图片后选择；通过 `start`、`count` 分页，空结果不等于上传失败。超时或响应异常时，先查询是否已写入，避免直接重传。403 检查 Token 权限或防盗链，公开链接返回 HTML 时检查访问策略。脚本不实现分片上传。

API 与图片语法参考：

```text
https://cfbed.sanyue.de/en/api/upload.html
https://cfbed.sanyue.de/en/api/file.html
https://cfbed.sanyue.de/en/api/list.html
https://zensical.org/docs/authoring/images/
```

## Markdown 语法规范（Zensical）

> 来源：https://zensical.org/docs/authoring/markdown/ 及 Authoring 系列页面（admonitions、code-blocks、lists、footnotes、icons-emojis、diagrams、images、formatting、math、content-tabs、tooltips、buttons、grids、data-tables、frontmatter 等）
> 渲染引擎：Python Markdown（兼容 Material for MkDocs 语法），并支持 Python Markdown Extensions。

### 基本原则

- Zensical 使用 Python Markdown，与 Material for MkDocs 语法兼容
- 列表项多段落、admonition 等内容必须使用 **4 个空格**（或 Tab）缩进，2 空格不生效
- 换列表符号不会新建列表（如 `*` 换成 `-` 仍属同一列表），与 CommonMark 行为不同
- 页面内链接应指向 **Markdown 源文件**（相对路径），不要链接生成的 HTML；Zensical 会自动转换为正确 URL
- 优先使用相对链接，避免绝对路径（站点迁移 `site_url` 时无需改动）
- 避免同一目录同时存在 `README.md` 和 `index.md`（行为未定义）

### 页面标题优先级

1. `zensical.toml` 中 `nav` 定义的标题
2. Markdown front matter 中的 `title`
3. 页面内一级标题（`# ...`）
4. Markdown 文件名（兜底）

### Front matter（页面元数据）

```markdown
---
title: 页面标题
description: 页面描述（写入 HTML head meta）
icon: lucide/braces
status: new        # 需在 zensical.toml 的 [project.extra.status] 定义
template: my_homepage.html   # 自定义模板（需配置 overrides 目录）
---
```

### 代码块

- 围栏代码块（```python 等）由 Pygments 高亮
- 行号：```` ``` py linenums="1" ````（`linenums` 从 1 或不指定）
- 高亮指定行：```` ``` py hl_lines="2 3" ```` 或 `hl_lines="3-5"`（行号从 1 计）
- 行号锚点利于分享：```` ``` py linenums="1" ```` 可配合 `content.code.select` 选择行范围
- 复制/选择按钮（按代码块粒度，需启 `content.code.copy` / `content.code.select`）：
  ```` ``` { .yaml .copy } ````、```` ``` { .yaml .no-copy } ````、```` ``` { .yaml .select } ````、```` ``` { .yaml .no-select } ````
- 代码注解（`content.code.annotate`）：在注释中写 `# (1)!`，随后在代码后缩进 4 空格写注解内容
- 内联代码高亮：`` `#!python range()` ``（`#!` + 语言短代码）
- 嵌入外部文件：```` ``` title=".browserslistrc"
  --8<-- ".browserslistrc"
  ``` ````

### Admonitions（提示框）

- 基本语法：`!!!` + 类型关键字，内容缩进 4 空格
  ```markdown
  !!! note
      Lorem ipsum dolor sit amet...
  ```
- 自定义标题：`!!! note "自定义标题"`（标题可含 Markdown）
- 可折叠（配合 `pymdownx.details`）：`??? note` / `???+ note`（默认展开）
- 可嵌套：内部 admonition 再缩进
- 支持类型：`note`、`abstract`、`info`、`tip`、`success`、`question`、`warning`、`failure`、`danger`、`bug`、`example`、`quote`
- GitHub callouts（需启用 `pymdownx.quotes` 的 `callouts`）：
  ```markdown
  > [!NOTE]
  > 内容
  ```
  标记必须全大写：`[!NOTE]`、`[!TIP]`、`[!WARNING]`、`[!IMPORTANT]`、`[!CAUTION]`

### 列表

- 无序列表：`-`、`*`、`+` 可混用
- 有序列表：`1.` 开头，数字不必连续（可全写 `1.`，渲染时自动重排）
- 定义列表（`def_list`）：
  ```markdown
  `术语`
  :   定义内容
  ```
- 任务列表（`pymdownx.tasklist`）：
  ```markdown
  - [x] 已完成
  - [ ] 未完成
  ```
- 嵌套列表项须缩进 4 空格

### 表格

- 标准 Markdown 表格（Github 风格）：
  ```markdown
  | Method | Description |
  | ------ | ----------- |
  | GET    | Fetch      |
  ```
- 列对齐：`| :--- |` 左对齐、`| :---: |` 居中、`| ---: |` 右对齐
- 表格内可放图标、行内代码
- 排序表（可选，需 `tablesort` 脚本）：标准表格加 sortable 类后点击列排序

### 脚注

- 引用：`文本[^1]`
- 定义（单行）：`[^1]: 脚注内容`
- 定义（多行，缩进 4 空格）：
  ```markdown
  [^1]:
      Lorem ipsum dolor sit amet...
  ```
- 自动渲染在页面底部，自动添加返回链接；`content.footnote.tooltips` 可悬停显示

### 图标与 Emoji

- Emoji：`:smile:`（冒号包裹 shortcode，Twemoji 渲染）
- 图标：`:fontawesome-regular-face-laugh-wink:`（路径 `/` 换成 `-`）
- 图标加类/颜色：`:octicons-heart-fill-24:{ .heart }`（需 `attr_list`）
- 内置图标集：Lucide、Material、FontAwesome、Octicons、Simple Icons

### 图片

- 对齐（需 `attr_list`）：
  ```markdown
  ![标题](图片URL){ align=left }
  ![标题](图片URL){ align=right }
  ```
  （不支持居中；居中可用图片说明语法）
- 图片说明（需 `pymdownx.blocks.caption`）：
  ```markdown
  /// caption
  ![标题](图片URL)
  ///
  ```
- 懒加载标记：`![标题](图片URL){ loading=lazy }`

### 格式化

- 加粗文本后紧跟标点时，将标点放在闭合的 `**` 外，例如 `**加粗内容**：`；不要写成 `**加粗内容：**`，以避免 Zensical/Python-Markdown 解析异常。
- 高亮：`==标记文本==`
- 插入（下划线）：`^^插入文本^^`
- 删除线：`~~删除文本~~`
- 上标：`A^T^`
- 下标：`H~2~O`
- 键盘键：`++ctrl+alt+del++`

### 数学公式（已启用 `pymdownx.arithmatex` 与 MathJax 3）

- 块级：`$$ ... $$` 或 `\[ ... \]`（独占行）
- 行内：`$ ... $` 或 `\( ... \)`
- `zensical.toml` 将 `pymdownx.arithmatex` 配置为 `generic = true`，并通过 `extra_javascript` 加载 MathJax。
- `docs/javascripts/mathjax.js` 配置 MathJax 的行内与块级分隔符，并在 Zensical 页面导航后重新排版公式。
- `extra_javascript` 中应先加载 `javascripts/mathjax.js`，再加载 MathJax 3 CDN 脚本；本地配置需要先于 MathJax 库执行。

### Mermaid 图表（已配置 custom_fences）

````markdown
``` mermaid
graph LR
  A[Start] --> B{Error?}
  B -->|Yes| C[Hmm...]
```
````

- 官方支持类型：flowchart、sequenceDiagram、classDiagram、stateDiagram-v2、erDiagram
- 其他类型（pie、gantt、journey、gitGraph、requirementDiagram）可用但不保证移动端效果

### Content tabs（内容标签页，`pymdownx.tabbed`）

- 基本语法：`=== "标签名"`，内容缩进 4 空格
  ```markdown
  === "C"
      ``` c
      #include <stdio.h>
      ```
  === "Python"
      ``` python
      print("Hello")
      ```
  ```
- 可嵌套在其他块（admonition、blockquote）中
- `content.tabs.link` 启用后，全站同名标签联动

### 提示框/Tooltips（`abbr` + `attr_list` + `pymdownx.snippets`）

- 链接标题：`[悬停](https://example.com "提示文字")`
- 缩写定义：
  ```markdown
  HTML 规范由 W3C 维护。
  *[HTML]: Hyper Text Markup Language
  *[W3C]: World Wide Web Consortium
  ```
- 全站术语表：把 `*[缩写]: 定义` 放到独立文件（建议 `includes/abbreviations.md`，放在 `docs/` 外），再配置 `pymdownx.snippets.auto_append`

### 按钮（`attr_list`）

- 普通按钮：`[订阅](#){ .md-button }`
- 主按钮（填充）：`[订阅](#){ .md-button .md-button--primary }`
- 带图标：`[发送 :fontawesome-solid-paper-plane:](#){ .md-button }`

### Grids（网格，`attr_list` + `md_in_html`）

- 卡片网格：`<div class="grid cards" markdown>` … `</div>`，卡片用 `- :octicons-...:` 列表项
- Grid 布局：`<div class="grid" markdown>` … `</div>`

### 本项目已启用的扩展与特性

- 已启用：admonition、attr_list、def_list、footnotes、md_in_html、abbr、toc(permalink)、pymdownx.{arithmatex, betterem, caret, details, emoji, highlight, inlinehilite, keys, magiclink, mark, smartsymbols, superfences(mermaid), tabbed, tasklist, tilde}、glightbox
- 已启用主题特性：navigation.*、search.*、toc.follow、content.{tabs.link, tooltips, code.copy, code.select, code.annotate, action.edit, action.view, footnote.tooltips} 等
- 因此可直接使用：admonitions（含 `???` 折叠）、任务列表、定义列表、脚注、代码高亮/复制/选择/注解、内联代码高亮、图标/Emoji、Mermaid、内容标签页、MathJax 数学公式、格式化、按钮、grid、tooltips
- 未启用（需先配置）：`pymdownx.snippets`（外部文件嵌入/术语表 auto_append）、`pymdownx.quotes`（GitHub callouts）、`pymdownx.blocks.caption`（图片说明）、`zensical.directives`（变体/条件内容，Spark）、tablesort（排序表）
