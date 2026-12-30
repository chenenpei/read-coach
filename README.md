<p align="center">
  <a href="https://read-coach-landing.pages.dev/">官网</a> · <strong>简体中文</strong> · <a href="./README.en.md">English</a>
</p>

<p align="center">
  <img src="./docs/images/read-coach.png" alt="Read Coach" width="96" height="96" />
</p>

<h1 align="center">Read Coach（阅读教练）</h1>

**和AI一起，读出自己的见解**

Read Coach 是为喜欢独立思考的读者准备的。

他们读书时，既想弄懂作者为什么这样想，也会问自己：我同意这个观点吗？为什么？

- **真正读懂每一章**：遇到不理解的段落，你可以直接在书页上提问。读完一章，再和阅读教练聊一聊，试着用自己的话讲清楚作者的观点。
- **把新知识用到生活中**：阅读教练会引导你把书里的观点和自己的经历联系起来，想想在工作和生活中可以怎样用上这些知识。
- **留下自己的思考**：引用原文时，Read Coach 会把问答整理成页边笔记。每次精读结束后，你还会得到一份保存在电脑上的 Markdown 笔记。

<p align="center">
  <img src="./docs/images/zh-CN/bookshelf.png" alt="Read Coach 书架界面" width="100%" />
</p>

---

## 核心体验

### 边读边问，随时从页边笔记回到原文

- **选中文字就能提问**：遇到让你好奇或引起共鸣的句子，选中它就能在当前页面向助手提问。
- **把几段原文放在一起提问**：你可以先摘录几段文字，再请助手帮你比较它们的异同。
- **自动整理页边笔记**：当你引用原文提问时，Read Coach 会把这次问答整理成一条简短的页边笔记。以后点击笔记，就能回到对应的段落。

<p align="center">
  <img src="./docs/images/zh-CN/inline-companion.png" alt="Read Coach 随读问答与页边笔记界面" width="100%" />
</p>

### 读完一章之后，有位阅读教练陪你深入思考

- **分四步讨论这一章**：阅读教练会结合你的页边笔记，先陪你读懂这一章，再和你聊聊它与你已有的知识有什么联系、怎样用到生活中。最后，你们会一起回顾这一章的收获。
- **选择适合你的精读方式**：你可以选择「阅读教练」「魔鬼代言人」「费曼学习法」或「苏格拉底对话」。你也可以自己编写精读指引（Skill），导入后按喜欢的方式讨论。
- **随时补充想法**：你可以回到之前的阶段继续讨论，之后的进度也会保留。

<p align="center">
  <img src="./docs/images/zh-CN/chapter-coaching.png" alt="Read Coach 章节精读界面" width="100%" />
</p>

### 合并精读

车站旁的咖啡馆把两张桌子换成了取餐台。社区和校园里的咖啡馆也该这么做吗？

- 点击「开始本节精读」旁的箭头，选择「合并多个小节…」，就能把**同一本书里不相邻的小节**放在一起讨论。比如，选中第 1、3、5 节，和教练一起比较这三家咖啡馆。
- 打开选中的任意一节，都能回到同一场讨论，接着上次的进度聊。精读结束后，Read Coach 会把这几节的讨论整理成**一份 Markdown 笔记**。

<p align="center">
  <img src="./docs/images/zh-CN/combined-coaching.png" alt="在合并精读中选中第 1、3、5 节，比较车站、社区和校园里的咖啡馆" width="100%" />
</p>

### 更轻松地阅读外语书籍与长文

- **由你决定何时翻译**：打开外语书时，你会先看到原文。需要翻译时，再为当前章节开启双语阅读。
- **四种排版随时切换**：你可以左右对照或逐段对照着读，也可以主要读原文，需要时再展开译文。如果你更习惯读译文，也能随时查看对应的原文。
- **离线查看与导出**：译文会保存在电脑上，离线也能阅读。你可以把翻译好的章节导出为 Markdown、EPUB，或一个包含原书插图的 HTML 文件。

<p align="center">
  <img src="./docs/images/zh-CN/bilingual-reading.png" alt="Read Coach 双语对照阅读界面" width="100%" />
</p>

### 把书和笔记都留在本地

- **导入书籍和文章**：你可以把 PDF、EPUB、Markdown 或 HTML 文件直接拖到书架上。也可以粘贴网页链接，把文章保存到电脑上，方便以后离线阅读。
- **选择笔记保存位置**：精读结束后，Markdown 笔记默认保存在 `~/ReadCoach/`。你也可以把笔记直接保存到 Obsidian 笔记库中。
- **把笔记发到 flomo**：发送前，你可以先预览和修改卡片，确认后再发送。
- **继续使用你熟悉的 AI 助手**：Read Coach 会自动检测电脑上已安装的 **Antigravity、Codex、OpenCode 或 Gemini CLI**。使用 Codex 或 OpenCode 时，Read Coach 会将阅读会话与日常会话分开保存。首次连接时，你可能需要重新登录。你无需在 Read Coach 里另填 API 密钥。使用额度和费用取决于你选择的 AI 服务。

---

## 下载与安装

打开 [GitHub Releases](https://github.com/chenenpei/read-coach/releases)，展开最新版本的 **Assets**，根据操作系统和处理器选择安装包。下表列出了各安装包的文件名结尾。

| 系统 | Intel 或 AMD 64 位（x64） | ARM 64 位（arm64） |
| --- | --- | --- |
| macOS | `darwin-amd64.dmg`（Intel） | `darwin-arm64.dmg`（Apple 芯片） |
| Windows 预览版 | `windows-amd64.zip` | `windows-arm64.zip` |
| Linux 预览版 | `linux-amd64.tar.gz` | `linux-arm64.tar.gz` |

不确定自己的电脑用的是哪种处理器？

- **Mac**：打开苹果菜单，选择「关于本机」，查看芯片或处理器名称。
- **Windows**：打开「设置 → 系统 → 系统信息」，查看「系统类型」。
- **Linux**：运行 `uname -m`。如果显示 `x86_64`，请选择 x64 版。如果显示 `aarch64`，请选择 arm64 版。

安装前，你可以把下载文件的 SHA-256 校验值与同一版本的 `SHA256SUMS.txt` 中对应的值进行比较。如果两者不一致，请勿打开文件。

- **macOS**：打开磁盘映像，将 Read Coach 拖入「应用程序」文件夹。Read Coach 目前尚未通过 Apple 公证。如果系统提示无法验证开发者，请先核实下载来源和文件完整性。只有在确认应用可信后，才考虑按照 [Apple 官方说明](https://support.apple.com/zh-cn/102445) 在「系统设置 → 隐私与安全性」中选择「仍要打开」。如果系统提示应用已损坏或含有恶意软件，请停止安装。
- **Windows**：将压缩包完整解压后，双击 `Read Coach.exe`。使用桌面版需要安装 Microsoft Edge WebView2 运行时。
- **Linux**：解压后，在解压目录中运行 `./read-coach`。桌面版需要 GTK 4.14 或更高版本和 WebKitGTK 6.0。如需使用浏览器模式，请运行 `./read-coach --web`。你还可以运行 `./install.sh`，将 Read Coach 添加到当前用户的应用菜单。

## 哪些数据会离开电脑？

Read Coach 会把书架信息、导入的文件副本、阅读进度、对话、页边笔记和译文保存在你的电脑上。即使不连接 AI，你也可以阅读本地文件。

**在电脑上运行的 AI 助手也可能使用云端模型。** 使用随读问答、精读或翻译时，助手可能会把你的问题、原文选段、章节全文、相关笔记和对话发送给模型服务商。

如果材料中包含敏感信息，使用 AI 前请先了解服务商会如何处理这些内容，并确认你有权将它们发送给对方。

导入网页时，Read Coach 会访问相应的网站。如果你使用 flomo 同步，Read Coach 会在你确认后把卡片内容发送到 flomo。

## 反馈

欢迎在 [GitHub Issues](https://github.com/chenenpei/read-coach/issues) 提出建议或报告问题。

报告问题时，请告诉我们你使用的应用版本、操作系统、处理器架构和文件格式，并说明出现问题之前你做了哪些操作。

反馈会公开显示。提交前，请隐去账号、密钥、私人笔记和书籍原文。
