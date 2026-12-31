# 英语资料

Codex 使用 FFmpeg 分段听录音、macOS Vision 提取课堂照片文字，使用 marked 和 Chromium 排版。Antigravity 接续维护 `.review/tablet5.cjs` 学术出版排版脚本与 `.review/check5.py` 字体映射及逐页核验脚本。pypdf、pdfplumber 与 macOS PDFKit 用于核对字体、文字、尺寸、书签和页内链接。中间资料放在已忽略的 .review 目录，原始课堂材料保留在本地。

# 工科数分

Codex 使用 FFmpeg 分段听取课堂录音，用 marked 检查 Markdown 结构。原始录音保留在本地。

# 线性代数

Antigravity 使用 TeX Live 2025 XeLaTeX（`STIX Two`、`IBM Plex`、`Songti SC` / `Hiragino Sans GB` 及 `Fandol` 回退、`tcolorbox`、`TikZ`）维护 `线代/线性代数逐讲题解与笔记.tex` 单源双版排版，生成 B5 逐讲全解版与 4:3 iPad 题答分离版 PDF，并用 PyMuPDF（`fitz`）、`pypdf` 与 macOS PDFKit 核验页数、边界、链接、书签与文本完整性。
