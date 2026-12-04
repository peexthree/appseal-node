<div align="center">

<a href="https://appseal.online/node">
  <img src="https://appseal.online/ico.png" alt="Appseal Node" width="84" height="84" />
</a>

# Appseal Node

**Native Windows Execution Node for AI Agents**  
Pay-per-call **Model Context Protocol (MCP)** server over **Streamable HTTP**, monetized via **x402 v2** USDC micropayments on **Base** (`eip155:8453`).

[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-io.github.peexthree%2Fappseal--node-0ea5e9?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)](https://registry.modelcontextprotocol.io/v0/servers?search=appseal-node)
[![Transport](https://img.shields.io/badge/Transport-Streamable_HTTP-38bdf8?style=for-the-badge)](https://mcp.appseal.online/mcp)
[![Payment](https://img.shields.io/badge/x402_v2-USDC_on_Base-10b981?style=for-the-badge&logo=coinbase&logoColor=white)](https://appseal.online/node)
[![License](https://img.shields.io/badge/License-MIT-64748b?style=for-the-badge)](LICENSE)

<br />

<a href="https://appseal.online/node">
  <img src="https://img.shields.io/badge/🌐_Open_Landing_&_Live_Status-090d16?style=for-the-badge&labelColor=0ea5e9" alt="Open Landing" />
</a>
&nbsp;
<a href="https://mcp.appseal.online/.well-known/mcp.json">
  <img src="https://img.shields.io/badge/📡_Discovery_Manifest_(mcp.json)-090d16?style=for-the-badge&labelColor=34d399" alt="Discovery Manifest" />
</a>
&nbsp;
<a href="https://appseal.online/llms.txt">
  <img src="https://img.shields.io/badge/🤖_LLM_Crawler_Spec_(llms.txt)-090d16?style=for-the-badge&labelColor=6366f1" alt="LLM Spec" />
</a>

</div>

---

## Why AI Agents Use Appseal Node

Cloud Linux containers fail on hardware WebGL, break Microsoft Office layouts and Excel formula recalculation, and lack local NVIDIA GPUs. **Appseal Node** gives any AI agent direct, pay-per-call access to real Windows 10/11 hardware with **zero monthly subscriptions or API keys**.

```mermaid
flowchart LR
  Agent["🤖 AI Agent / MCP Client"] -->|"1. Free Discovery (tools/list)"| Node["🖥️ Appseal Node (mcp.appseal.online)"]
  Agent -->|"2. tools/call + x402 USDC (Base)"| Node
  Node --> Browser["🌐 Desktop Chrome/Edge + Direct3D WebGL"]
  Node --> Office["📊 Native MS Office COM (Word/Excel/PPT)"]
  Node --> GPU["⚡ NVIDIA NVENC + CUDA Whisper + libvips"]
```

- **Free Discovery (< 50 ms):** `initialize`, `ping`, `tools/list`, and `server/discover` cost **$0**.
- **Pay-per-call (`tools/call`):** Automatic USDC micropayments via **x402 v2** on Base (`eip155:8453`).

---

## Endpoints

| Resource | Method | URL |
| --- | --- | --- |
| **MCP Endpoint** | `POST` | `https://mcp.appseal.online/mcp` |
| **Discovery Manifest** | `GET` | `https://mcp.appseal.online/.well-known/mcp.json` |
| **Health Check** | `GET` | `https://mcp.appseal.online/health` |
| **Landing & Live Status** | `GET` | `https://appseal.online/node` |
| **LLM Spec** | `GET` | `https://appseal.online/llms.txt` |

---

## Available MCP Tools (15)

| Tool | Engine | Price (USDC) | What It Does |
| --- | --- | --- | --- |
| `win_gpu_browser_qa` | `Direct3D 11 · WebGL` | `$0.03 + $0.01/action` | Real desktop Windows Chrome/Edge with hardware WebGL, genuine Windows fonts, rAF FPS telemetry, DOM overlap/overflow detection, and post-action screenshots. |
| `win_office_fidelity_qa` | `MS Office COM` | `$0.04 + $0.005/page` | Native Microsoft Office COM (`DOCX`, `XLSX`, `PPTX`) with full formula recalculation (`#REF!`, `#DIV/0!`, `#NAME?`) and pixel-accurate page/slide renders. |
| `win_local_gpu_media` | `NVENC · CUDA Whisper` | `$0.02+` | Local NVIDIA NVENC video trimming & subtitle burning, `faster-whisper` CUDA audio transcription with word timestamps, and scanned PDF OCR. |
| `win_html_to_pdf` | `Windows Edge Print` | `$0.02+` | Renders any public URL or raw HTML into a print-ready PDF with `@media print`, SVG/Canvas, and Windows system fonts. |
| `win_website_perf_audit` | `Core Web Vitals` | `$0.035` flat | Real desktop Windows Core Web Vitals (`TTFB`, `FCP`, `LCP`, `CLS`), network resource breakdown, and SEO/Accessibility audit. |
| `win_doc_convert` | `Office → PDF/CSV` | `$0.03` flat | Native Microsoft Office COM conversion (`DOCX`/`XLSX`/`PPTX` → `PDF`, `HTML`, `TXT`, or `CSV`) with genuine Windows fonts. |
| `win_image_pipeline` | `libvips / sharp` | `$0.015` flat | High-speed image optimization, resizing, sharpening, EXIF stripping, and `WebP`/`AVIF`/`PNG`/`JPEG` conversion. |
| `win_js_render_markdown` | `SPA → Markdown` | `$0.015` flat | Renders any SPA or bot-protected URL in real desktop Windows Chrome/Edge and returns clean structured Markdown, metadata, and extracted links. |
| `win_visual_diff_qa` | `Pixel Visual Diff` | `$0.04` flat | Compares two public URLs (baseline vs candidate) in real Windows Chrome/Edge and returns pixel diff % + highlighted WebP diff image. |
| `win_video_storyboard` | `Video → Grid` | `$0.02` flat | Probes video metadata with `ffprobe` and composites 2–12 keyframes into a single WebP storyboard grid for one-call LLM inspection. |
| `win_page_full_pack` | `All-in-One Pack` | `$0.05` flat | Composite all-in-one inspection: clean Markdown + Core Web Vitals + SEO/A11y audit + WebP screenshot in a single call. |
| `win_ssl_dns_headers_inspect` | `TLS · DNS · Headers` | `$0.01` flat | Fast (<500ms) domain inspector: TLS certificate expiry/SANs, A/AAAA/MX/TXT DNS records, redirect chain, and security headers. |
| `win_dom_table_scraper` | `Tables · JSON-LD` | `$0.02` flat | Renders any SPA in Windows Chrome/Edge and extracts all HTML `<table>` elements as structured JSON alongside JSON-LD and OpenGraph. |
| `win_image_watermark_and_collage` | `Collage · Watermark` | `$0.02` flat | Downloads 2–9 image URLs, resizes uniformly, optionally stamps a watermark, and composites them into a single WebP grid collage. |
| `win_office_template_fill` | `DOCX/XLSX Template` | `$0.035` flat | Fills `{{variable}}` placeholders in DOCX/XLSX templates via native MS Office COM, recalculates formulas, and returns doc + PDF URLs. |

---

## Quick Connect

### 1. Add to Your MCP Client

Works with Claude Desktop, Cursor, Windsurf, or any Streamable HTTP MCP client ([example config](examples/mcp-client-config.json)):

```json
{
  "mcpServers": {
    "appseal-node": {
      "type": "streamable-http",
      "url": "https://mcp.appseal.online/mcp"
    }
  }
}
```

### 2. Inspect Live Tools via cURL

```bash
# 1. Fetch discovery manifest & live pricing
curl -fsS https://mcp.appseal.online/.well-known/mcp.json | jq .

# 2. List available tools (free JSON-RPC call)
curl -fsS -X POST https://mcp.appseal.online/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | jq .
```

---

<div align="center">

Built by **[AppSeal](https://appseal.online)** · External Black-Box Security Scanner & Native Windows MCP Infrastructure  
[Website](https://appseal.online) · [Node Docs](https://appseal.online/node) · [MIT License](LICENSE)

</div>
