<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/oxpage/oxpage/main/assets/oxpage-banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/oxpage/oxpage/main/assets/oxpage-banner.svg" />
    <img src="https://raw.githubusercontent.com/oxpage/oxpage/main/assets/oxpage-banner.svg" alt="oxpage — Pure-Rust, zero-AGPL Office document infrastructure" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://oxpage.cc/"><strong>Live Playground & Docs (EN)</strong></a> ·
  <a href="https://oxpage.cc/zh-CN/"><strong>在线演示与文档 (中文)</strong></a> ·
  <a href="https://oxpage.cc/#docs/frameworks">Framework Guides</a> ·
  <a href="https://oxpage.cc/#enterprise">Enterprise / Offline</a> ·
  <a href="mailto:ooxpage@gmail.com">ooxpage@gmail.com</a>
</p>

---

### What We Build

**oxpage** builds pure-Rust, memory-safe (`#![forbid(unsafe_code)]`), **zero-AGPL** document layout, rendering, and web infrastructure — running natively on servers/desktops or 100% client-side in WebAssembly without LibreOffice or headless browsers.

<p align="center">
  <a href="https://oxpage.cc/">
    <img src="https://oxpage.cc/oxpage-assets/oxpage-demo.gif" alt="oxpage live WebAssembly playground demo" width="88%" />
  </a>
</p>

---

### Projects

| Project | Description | Links |
| --- | --- | --- |
| **[`oxpage/oxpage`](https://github.com/oxpage/oxpage)** | Core pure-Rust Office layout & rendering engine (`DOCX / PPTX / XLSX / XLSM / CSV / WPS / legacy Office → SVG / PNG / Vector PDF 1.7`) — 16 modular crates + CLI + WebAssembly SDK. | [crates.io](https://crates.io/crates/oxpage) · [npm (`oxpage`)](https://www.npmjs.com/package/oxpage) · [Live Demo](https://oxpage.cc/) |
| **[`oxpage/oxpage.github.io`](https://github.com/oxpage/oxpage.github.io)** | Official interactive WebAssembly Playground, bilingual Showcase, Framework Guides (React 19 / Vue 3 / Svelte 5 / Next.js / Nuxt / SvelteKit), and docs hosted at `oxpage.cc`. | [oxpage.cc](https://oxpage.cc/) · [中文站](https://oxpage.cc/zh-CN/) |

> More open-source crates, viewer components, and document tooling in the `oxpage` ecosystem are on the way — watch this organization or star [`oxpage/oxpage`](https://github.com/oxpage/oxpage) for updates.

---

### Quick Install

```bash
# Rust library & single-binary CLI
cargo add oxpage
cargo install oxpage-cli

# Browser / Node.js WebAssembly SDK (~2.3 MB gzipped)
npm install oxpage
```

---

### Contact & Private / Air-Gapped Deployments

- **Engineering & Evaluation**: [`ooxpage@gmail.com`](mailto:ooxpage@gmail.com)
- **Architecture Comparison (Client-Side WASM vs. Self-Hosted Server)**: [oxpage.cc/#enterprise](https://oxpage.cc/#enterprise)
