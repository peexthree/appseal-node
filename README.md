# Appseal Node

**Native Windows Execution Node for AI Agents** — a pay-per-call **Model Context Protocol (MCP)** server over **Streamable HTTP**, monetized via **x402 v2** USDC micropayments on **Base** (`eip155:8453`).

- **Landing & Docs:** https://appseal.online/node
- **MCP Endpoint (`POST`):** `https://mcp.appseal.online/mcp`
- **Discovery Manifest (`GET`):** `https://mcp.appseal.online/.well-known/mcp.json`
- **Health Check (`GET`):** `https://mcp.appseal.online/health`
- **LLM Crawler Spec:** https://appseal.online/llms.txt

---

## Why AI Agents Use Appseal Node

Cloud Linux containers fail on hardware WebGL, break Microsoft Office layouts and Excel formula recalculation, and lack local NVIDIA GPUs. **Appseal Node** gives any AI agent direct, pay-per-call access to real Windows 10/11 hardware with **zero monthly subscriptions or API keys**.

- **Free Discovery (< 50 ms):** `initialize`, `ping`, `tools/list`, and `server/discover` are completely free.
- **Pay-per-call (`tools/call`):** Automatic USDC micropayments via **x402 v2** on Base.

---

## Available MCP Tools (7)

| Tool | Category | Pricing (USDC) | Description |
| --- | --- | --- | --- |
| `win_gpu_browser_qa` | Direct3D 11 · WebGL | `$0.03 + $0.01/action` | Real desktop Windows Chrome/Edge with hardware WebGL, genuine Windows fonts, rAF FPS telemetry, DOM overlap/overflow detection, and post-action screenshots. |
| `win_office_fidelity_qa` | MS Office COM | `$0.04 + $0.005/extra page` | Native Microsoft Office COM engine (`DOCX`, `XLSX`, `PPTX`) with full formula recalculation (`#REF!`, `#DIV/0!`, `#NAME?`) and pixel-accurate page/slide renders. |
| `win_local_gpu_media` | NVENC · CUDA Whisper | `$0.02+` | Local NVIDIA NVENC video trimming & subtitle burning, `faster-whisper` CUDA audio transcription with word timestamps, and scanned PDF OCR. |
| `win_html_to_pdf` | Print Media | `$0.02+` | Renders any public URL or raw HTML into a print-ready PDF via Windows Edge/Chrome with CSS Paged Media and Windows fonts. |
| `win_website_perf_audit` | Core Web Vitals | `$0.035` flat | Real desktop Windows Core Web Vitals (`TTFB`, `FCP`, `LCP`, `CLS`), network breakdown, and SEO/Accessibility audit. |
| `win_doc_convert` | Office → PDF/CSV | `$0.03` flat | Native Microsoft Office COM conversion (`DOCX`/`XLSX`/`PPTX` → `PDF`, `HTML`, `TXT`, or `CSV`) with genuine Windows fonts. |
| `win_image_pipeline` | libvips / sharp | `$0.015` flat | High-speed image optimization, resizing, sharpening, EXIF stripping, and `WebP`/`AVIF`/`PNG`/`JPEG` conversion. |

---

## Quick Connect

### MCP Client Config (Streamable HTTP)

Add to your MCP client configuration (Claude Desktop, Cursor, Windsurf, or custom agent):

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

### Inspect Tools via cURL

```bash
# 1. Fetch discovery manifest & live pricing
curl -fsS https://mcp.appseal.online/.well-known/mcp.json | jq .

# 2. List available tools (free JSON-RPC call)
curl -fsS -X POST https://mcp.appseal.online/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | jq .
```

---

## Links

- Website & Node Status: https://appseal.online/node
- Security Scanner: https://appseal.online
- License (docs & client configs): [MIT](LICENSE)
