# 🌌 Zentauri — Technical Wiki

Welcome to the official technical documentation for **Zentauri**, the modern, ultra-fast scholarly Markdown editor.

> [!NOTE]
> Zentauri is a native desktop editor built on the **Tauri v2** framework. It combines a lightweight, blazingly fast **Rust backend** with a responsive **Vue 3 frontend**, providing a specialized authoring environment for academic writing, knowledge graphing, and high-quality PDF publishing.

---

## 🏛️ Core Pillars

| Pillar | Technology | Goal |
| :--- | :--- | :--- |
| 🦀 **Rust-First Architecture** | Tauri, Rust, SQLite | Maximum performance, low memory footprint, and native OS integration |
| 📝 **Scholarly Editing** | Vue 3, CodeMirror 6, Markdown-It | Split-pane editing, auto-repair, and specialized academic metadata |
| 🖨️ **Native PDF Export** | Typst (`typst-as-lib`) | Instant, high-quality PDF typesetting without headless browsers |
| 🕸️ **Knowledge Graph** | SQLite Indexing, `v-network-graph` | Visual, interactive mapping of interconnected markdown files |

---

## 📌 Wiki Documentation Index

### 1. 📐 [System Architecture](System-Architecture)
A deep dive into Zentauri's Rust-first file handling, IPC communication, SQLite workspace indexing, and the transition away from heavy Node.js/Chromium dependencies.

### 2. 📝 [Editor Features & Scholarly Extensions](Scholarly-Features)
Details on the integrated academic tooling: IAST & Devanāgarī metadata extraction, custom container blocks (`::: grammar-box`), equation rendering, Mermaid diagrams, and the interactive Knowledge Graph.

---

> [!TIP]
> Use the **Sidebar navigation** on the right to jump directly to any topic.
