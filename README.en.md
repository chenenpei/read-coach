<p align="center">
  <a href="https://read-coach-landing.pages.dev/en">Website</a> · <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

<p align="center">
  <img src="./docs/images/read-coach.png" alt="Read Coach" width="96" height="96" />
</p>

<h1 align="center">Read Coach</h1>

**Read with AI. Think for yourself.**

Read Coach is for readers who keep asking why.

They want to understand the author’s reasoning and know why they agree or have doubts.

- **Understand every chapter deeply**: ask questions directly on the page when a passage makes you pause, and talk through each finished chapter in your own words until the core argument is clear.
- **Put new ideas to work in real life**: connect what you read to your past experience and decide how those ideas apply to your everyday work and life.
- **Keep what matters for the long run**: turn exchanges into margin notes anchored to the original text and plain Markdown files stored locally.

<p align="center">
  <img src="./docs/images/en-US/bookshelf.png" alt="Read Coach Bookshelf" width="100%" />
</p>

---

## Core Experience

### Ask questions while you read and keep margin notes anchored to the page

- **Highlight to ask immediately**: select any sentence that sparks a question or insight and ask directly on the page.
- **Combine multiple passages**: gather several quotes into a single, complete question.
- **Automatic margin notes**: every quoted exchange distills into a brief margin note linked to the exact paragraph—click it later to jump straight back to the source.

<p align="center">
  <img src="./docs/images/en-US/inline-companion.png" alt="Read Coach Companion and Margin Notes" width="100%" />
</p>

### Walk through each finished chapter with a dedicated reading coach

- **Guided four-stage dialogue**: Read Coach automatically brings in the margin notes you took while reading, then guides you step by step through understanding the chapter, connecting it to prior knowledge, applying it to real life, and wrapping up with a review.
- **Multiple coaching styles**: includes four built-in styles—Read Coach, Devil's Advocate, Feynman Technique, and Socratic Dialogue—and lets you import your own Skills.
- **Revisit earlier stages anytime**: step back to add thoughts to an earlier stage while keeping all forward progress intact.

<p align="center">
  <img src="./docs/images/en-US/chapter-coaching.png" alt="Read Coach Guided Chapter Coaching" width="100%" />
</p>

### Combine sections

The station café traded two tables for a pickup counter. Would that work at the neighborhood café or the campus café?

- Open the menu next to **Start coaching** and choose **Combine sections…**. You can choose sections from anywhere in the same book. Here, selecting sections 1, 3, and 5 lets you compare all three cafés with your coach.
- Open any selected section to pick up the same discussion where you left off. When you finish, you get **one Markdown note** covering all the sections you chose.

<p align="center">
  <img src="./docs/images/en-US/combined-coaching.png" alt="Sections 1, 3, and 5 selected for a discussion of the station, neighborhood, and campus cafés" width="100%" />
</p>

### Read foreign-language books and long articles comfortably

- **Translate only when you ask**: foreign-language books stay in their original text by default; enable bilingual translation for the current chapter whenever you want.
- **Four reading layouts**: switch between side-by-side, paragraph-by-paragraph, original-first (reveal translation on demand), and translation-first (reveal original on demand).
- **Offline cache and export**: translations cache locally so they open offline, and translated chapters export to Markdown, self-contained HTML with original illustrations, or EPUB.

<p align="center">
  <img src="./docs/images/en-US/bilingual-reading.png" alt="Read Coach Bilingual Reading" width="100%" />
</p>

### Keep your books and notes local

- **Supports common reading formats**: drop in PDF, EPUB, Markdown, local HTML, or save web links for offline reading.
- **Plain Markdown notes**: finishing a coaching session saves one Markdown note in `~/ReadCoach/` by default or directly in your Obsidian vault. You can preview and edit cards before sending them to flomo.
- **Reuse local AI tools you already have**: Read Coach automatically detects **Antigravity, Codex, OpenCode, and Gemini CLI** installed on your computer. It saves your Codex and OpenCode reading sessions separately from your everyday sessions. You may need to sign in again the first time you connect either assistant. No extra subscription or API key setup is required. Offline reading works without an assistant.

---

## Download and installation

Open [GitHub Releases](https://github.com/chenenpei/read-coach/releases), expand **Assets** under the latest release, and use the table below to choose the installer for your operating system and processor.

| System | 64-bit Intel or AMD (x64) | 64-bit ARM (arm64) |
| --- | --- | --- |
| macOS | `darwin-amd64.dmg` (Intel) | `darwin-arm64.dmg` (Apple silicon) |
| Windows preview | `windows-amd64.zip` | `windows-arm64.zip` |
| Linux preview | `linux-amd64.tar.gz` | `linux-arm64.tar.gz` |

Unsure which column to use? On a Mac, open the Apple menu → About This Mac. On Windows, check System type under Settings → System → About. On Linux, run `uname -m`. Choose the left column for `x86_64` and the right for `aarch64`.

You can compare the SHA-256 checksum of your download with the entry in `SHA256SUMS.txt` from the same release. If they differ, do not open the file.

- **macOS** — Open the disk image and drag Read Coach into Applications. Apple has not notarized this build. If macOS can’t verify the developer, check the download source and file integrity first. Only if you trust the app, follow [Apple’s instructions](https://support.apple.com/en-us/102445) for Open Anyway in System Settings → Privacy & Security. Stop if macOS reports damage or malware.
- **Windows** — Extract the entire archive and double-click `Read Coach.exe`. The desktop app requires the Microsoft Edge WebView2 Runtime.
- **Linux** — Extract the archive and run `./read-coach` from the extracted folder. The desktop app requires GTK 4.14 or later and WebKitGTK 6.0. For browser mode, run `./read-coach --web`. You can also run `./install.sh` to add Read Coach to your user’s application menu.

## What leaves your computer?

Read Coach stores your bookshelf, copies of imported files, reading progress, conversations, margin notes, and cached translations on your computer. You can read local files without connecting an AI assistant.

**An assistant running on your computer may still use a cloud model.** When you ask a question, start coaching, or request a translation, the assistant may send your questions, excerpts, entire chapters, relevant notes, and conversation history to its model provider. Data handling, usage limits, and fees depend on the service. Check your settings and permission to share sensitive material before using these features.

Importing a web page contacts the website. If you use flomo sync, the cards you confirm are sent to flomo.

## Feedback

Share ideas or report problems on [GitHub Issues](https://github.com/chenenpei/read-coach/issues). Include the app version, operating system, processor architecture, file format, and steps to reproduce the problem. Reports are public, so remove account details, credentials, personal notes, and book text before posting.
