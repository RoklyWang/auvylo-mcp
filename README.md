# Auvylo MCP Server — Deterministic Four Pillars (BaZi) & Western Astrology
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-roklywang-auvylo-mcp-684b8fbd/badge.svg)](https://www.tensorblock.co/mcp/servers/github-roklywang-auvylo-mcp-684b8fbd)


Official **Model Context Protocol (MCP)** remote server manifest and integration guide for **[Auvylo](https://auvylo.com)** — a chart-grounded Four Pillars of Destiny (BaZi / Saju) and Western astrology platform available across 25 languages on the [Web](https://auvylo.com/en/) and [Android (Google Play)](https://play.google.com/store/apps/details?id=com.astrosaju.app).

- **Remote MCP Endpoint (Streamable HTTP JSON-RPC, `2025-11-25`)**: `https://api.auvylo.com/mcp`
- **Official MCP Registry ID**: [`io.github.RoklyWang/auvylo-mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.RoklyWang/auvylo-mcp)
- **API & MCP Documentation**: [https://auvylo.com/api-docs/](https://auvylo.com/api-docs/)
- **Developer API Key Console**: [https://auvylo.com/developer](https://auvylo.com/developer)
- **OpenAPI 3.1 / GPT Actions Schema**: [`openapi-gpt-actions.json`](./openapi-gpt-actions.json) (`https://api.auvylo.com/openapi-gpt-actions.json`)

---

## Why Use an Ephemeris & Calendar MCP Instead of Pure LLM Prompting?

Large language models routinely miscalculate **solar-term pillar boundaries (*Lichun* / 24 solar terms)**, **civil timezone offsets**, and **planetary longitudes** when asked to compute birth charts from memory.

Auvylo's remote MCP endpoint gives Claude, ChatGPT, Cursor, and custom AI agents **deterministic, zero-hallucination astronomical and East Asian calendar coordinates**, while keeping multi-system relationship synthesis, 27-mansion Sukuyo compatibility, and interactive AI Persona reflection available on **[auvylo.com](https://auvylo.com)**.

---

## Exposed MCP Tools (Deterministic Calculation Tier)

All three MCP tools are read-only, deterministic math calculators (`readOnlyHint: true`, `idempotentHint: true`):

| Tool Name | System | Description |
|---|---|---|
| `calculate_saju_chart` | **Four Pillars (BaZi / 사주명리)** | Computes Year, Month, Day, and Hour stem-branch pillars, Day Master, Ten Gods, Twelve Phases, Five Elements distribution, strength, and active luck context with solar-term and timezone calibration. |
| `get_natal_chart` | **Western Astrology (Swiss Ephemeris)** | Computes planetary positions, zodiac signs, house cusps, angles (Sun / Ascendant), and major natal aspects. Never echoes stored precise latitude/longitude back to host transcripts. |
| `get_current_luck_cycle` | **Timing Cycles (대운 · 세운)** | Computes the active 10-year Great Luck (*Daewoon*) and current annual pillar for timing context. |

> **Looking for cross-system compatibility, 27-mansion Sukuyo (*An-Goe* / *Myeong*), or interactive AI Persona readings?**
> The remote MCP server intentionally exposes raw deterministic chart coordinates only. Full multi-system relationship cross-reading (Western Synastry × Four Pillars × 27/28-Mansion Sukuyo × Vedic Dasha) and ongoing AI Persona chat run directly on **[Auvylo](https://auvylo.com)**.

---

## Quick Start

### 1. Get a Free Developer API Key (or Connect via OAuth 2.1)

1. Sign in at **[https://auvylo.com](https://auvylo.com)** and open the **[Developer Console](https://auvylo.com/developer)**.
2. Create an `X-API-Key` (`ask_...`), or connect directly via **OAuth 2.1** (`WWW-Authenticate` discovery via `https://api.auvylo.com/.well-known/oauth-protected-resource`) in MCP clients that support remote OAuth.
3. **Free Developer Tier**: Includes **10 deterministic calculation requests / day** at `$0` cost (no credit card required).

### 2. Connect in Claude / Cursor / VS Code / MCP Clients

#### Direct Streamable HTTP Configuration (`mcp.json`)

```json
{
  "mcpServers": {
    "auvylo": {
      "type": "streamable-http",
      "url": "https://api.auvylo.com/mcp",
      "headers": {
        "X-API-Key": "ask_your_api_key_here"
      }
    }
  }
}
```

#### Local `stdio` Bridge (for older `stdio`-only clients via `mcp-remote`)

```json
{
  "mcpServers": {
    "auvylo": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://api.auvylo.com/mcp",
        "--header",
        "X-API-Key: ask_your_api_key_here"
      ]
    }
  }
}
```

### 3. Test Discovery (`tools/list`)

Discovery (`initialize` and `tools/list`) is publicly inspectable without an API key so MCP registries and inspectors can validate schemas:

```bash
curl -sS https://api.auvylo.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

---

## Reference Guides & Astronomical Methodology

To explore how Auvylo cross-reads deterministic chart coordinates in relationship and timing analysis:

- **English Home & Global Overview**: [https://auvylo.com/en/](https://auvylo.com/en/)
- **Western Synastry — Top 30 Planetary Aspects Guide**: [https://auvylo.com/en/synastry/](https://auvylo.com/en/synastry/) · [한국어 시너스트리 가이드](https://auvylo.com/synastry/)
- **Four Pillars (BaZi) Special Stars & Wonjin Reference**: [https://auvylo.com/en/saju-stars/](https://auvylo.com/en/saju-stars/)
- **3-Axis Cross-Compatibility Architecture (Synastry × Four Pillars × Sukuyo)**: [https://auvylo.com/astro/synastry-cross/](https://auvylo.com/astro/synastry-cross/)
- **27-Mansion Sukuyo *An-Goe* (安壞) Asymmetric Distance Guide**: [https://auvylo.com/sukyo/an-goe/](https://auvylo.com/sukyo/an-goe/)
- **27 × 28 Dual-Layer Sukuyo *Myeong* (命) Mirror Relationship Guide**: [https://auvylo.com/sukyo/myeong/](https://auvylo.com/sukyo/myeong/)
- **Japanese Portal (AI宿曜・四柱推命・西洋シナストリー)**: [https://auvylo.com/ja/](https://auvylo.com/ja/)

---

## Responsible Interpretation Boundaries

Auvylo is built for personal reflection and pattern exploration:
- **Unknown Birth Time Handling**: When `birth_time_precision` is `"unknown"`, time-sensitive house cusps and Hour-Pillar assertions should not be treated as fixed facts.
- **No Mind-Reading or Determinism**: Chart calculations describe astronomical and calendar structures—not medical, legal, psychological diagnosis, or proof of another person's private thoughts.

---

## Links & Policies

- **Website**: [https://auvylo.com](https://auvylo.com)
- **API Documentation**: [https://auvylo.com/api-docs/](https://auvylo.com/api-docs/)
- **Privacy Policy**: [https://auvylo.com/privacy](https://auvylo.com/privacy)
- **Terms of Service**: [https://auvylo.com/terms](https://auvylo.com/terms)
