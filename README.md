English | [简体中文](./README.zh-CN.md)

# AMZ666 Amazon Research MCP

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/amz666-ai/amz666-mcp)
[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-ai.amz666%2Famz666--mcp-FF6A00?style=flat)](https://registry.modelcontextprotocol.io/v0.1/servers?search=amz666)
[![Glama MCP](https://img.shields.io/badge/Glama-MCP_Server-111111?style=flat)](https://glama.ai/mcp/servers/amz666-ai/amz666-mcp)
[![LobeHub MCP](https://img.shields.io/badge/LobeHub-MCP_Directory-000000?style=flat)](https://lobehub.com/mcp/amz666-ai-amz666-mcp)

![AMZ666 Amazon Research MCP](https://open.amz666.ai/og-cover.png)

**Official Remote Streamable HTTP MCP Server for Amazon US product research, customer review mining, ABA search trends, Google Trends alignment, 1688 sourcing, and US FBA fee estimation.**

Connect directly from Cherry Studio, Claude Code / Desktop, Codex, Cursor, Antigravity, Qoder, WorkBuddy, or Doubao Work — zero local installation, zero browser scraping setup, and instant pay-as-you-go access.

- **Website & Console**: [https://open.amz666.ai](https://open.amz666.ai)
- **MCP Endpoint**: `https://open.amz666.ai/mcp`
- **Starter Grant**: **15 free points** upon sign-up — **0–3 points per tool call**, pay-as-you-go with no subscription and non-expiring points.

---

## Why AMZ666 MCP?

- **Remote Streamable HTTP**: Hosted MCP endpoint (`https://open.amz666.ai/mcp`). Works out of the box with URL-embedded API keys (`https://open.amz666.ai/mcp/<YOUR_API_KEY>`) or `Authorization: Bearer <YOUR_API_KEY>`.
- **Transparent 0–3 Point Pricing**: Only pay for what you call. Free tools (`get_review_images`, `calculate_fba_fee`, `amz666_quota`, `amz666_redeem`) cost **0 points**.
- **Automatic Refund Guarantee**: Execution timeouts, upstream errors, or unconfirmed failures automatically refund points in full — you are never charged for failed calls.
- **Zero Prompt Retention**: Your research prompts and conversation context are never stored or used for model training.

---

## Tool Catalog (13 Business Tools + 2 Account Tools)

### Market Research

| Tool | Points | Coverage | Description |
| --- | --- | --- | --- |
| `get_asin_detail` | 1 pt / call | US (fullest + failover), other marketplaces (basic) | Fetch title, bullets, price, star rating, rating distribution, brand, BSR, monthly sales, photos, and public top reviews by ASIN. |
| `search_products` | 1 pt / call (`serp`: 2 pts) | US (`serp` & full), other marketplaces (basic) | Search Amazon listings by keyword. `mode="serp"` (US only) returns sponsored/organic rank positions. |
| `list_bestsellers` | 1 pt / call | US only | Fetch live Amazon US Best Sellers or New Releases rankings (up to 50 items per page, pages 1–2). |
| `get_product_reviews` | 2 pts / page | US only | Fetch paginated customer reviews (10 per page) with star filters (`all`, `critical`, `positive`, `1`–`5`), `recent`/`helpful` sort, variant scope, Vine badge, and media filter. |
| `get_review_images` | **0 pts (free)** | US only | Load actual customer review photos from image URLs returned by `get_product_reviews`. |

### ABA & Trends

| Tool | Points | Coverage | Description |
| --- | --- | --- | --- |
| `get_aba_rank_trend` | 1 pt / call | US only | Query weekly Amazon US Brand Analytics (ABA) search frequency rank history (lower rank = hotter), YoY comparison, and top-3 clicked ASIN shares for 1–5 exact keywords. |
| `get_aba_weekly_leaderboard` | 1 pt / call | US only | Discover Amazon US ABA `top`, `rising`, and `new` (8-week) search terms with top clicked categories and brands (up to 50 rows). |
| `get_google_trends` | 3 pts / call | US only | Query weekly US Google Trends relative interest and align seasonality against Amazon US ABA search rank (Spearman correlation & peak offset). |

### 1688 Sourcing (CNY)

| Tool | Points | Coverage | Description |
| --- | --- | --- | --- |
| `search_1688` | 1 pt / call | All marketplaces | Search 1688 suppliers by Chinese keyword and CNY price range, returning tiered pricing, MOQ, sales volume, and factory ratings. |
| `search_1688_by_image` | 2 pts / call | All marketplaces | Visual product search on 1688 using a reference image URL (such as an Amazon main photo) to find matching suppliers and CNY quotes. |
| `get_1688_product` | 1 pt / call | All marketplaces | Fetch 1688 product attributes, tiered pricing, and exact per-SKU prices, stock, and weights by item ID or offer URL. |
| `get_1688_shop_items` | 1 pt / call | All marketplaces | List products, prices, and sales volumes from a 1688 factory or shop using `memberId`. |

### Cost Estimation & Account

| Tool | Points | Coverage | Description |
| --- | --- | --- | --- |
| `calculate_fba_fee` | **0 pts (free)** | US only (excludes apparel & hazmat) | Estimate Amazon US FBA fulfillment fees in USD from metric or imperial package dimensions, weight, and selling price. |
| `amz666_quota` | **0 pts (free)** | Account | Check remaining points, total usage, and recent ledger entries. |
| `amz666_redeem` | **0 pts (free)** | Account | Redeem a promo or top-up voucher code directly inside your AI chat. |

### Marketplace Boundaries

- **Amazon US (`US`)**: Fullest data coverage, including customer reviews, review images, SERP ad positions, Best Sellers / New Releases, ABA weekly rank & leaderboard, Google Trends alignment, and US FBA fee estimation.
- **Other Amazon Marketplaces**: Basic lookup via `get_asin_detail` and `search_products` (`mode="default"`).
- **1688 Sourcing**: Applicable to all Amazon marketplaces; supplier quotes and tiered prices are in Chinese Yuan (CNY).

---

## Quick Setup (8+ AI Clients)

1. Sign in at [https://open.amz666.ai](https://open.amz666.ai) to receive **15 free starter points** and copy your API key.
2. Replace `<YOUR_API_KEY>` in any client configuration below.

### Desktop Workbenches

#### Cherry Studio
- **Name**: `amz666`
- **Type**: `streamableHttp`
- **URL**: `https://open.amz666.ai/mcp/<YOUR_API_KEY>`

#### Doubao Work (豆包工作)
- **Name**: `amz666`
- **Transport**: `Streamable HTTP`
- **URL**: `https://open.amz666.ai/mcp/<YOUR_API_KEY>`

#### WorkBuddy
- **Name**: `amz666`
- **Protocol**: `Streamable HTTP`
- **URL**: `https://open.amz666.ai/mcp/<YOUR_API_KEY>`

### AI Coding & Agent Clients

#### Claude Code & Claude Desktop
**Claude Code (CLI)**:
```bash
claude mcp add --transport http amz666 "https://open.amz666.ai/mcp/<YOUR_API_KEY>"
```

**Claude Desktop (`claude_desktop_config.json`)**:
```json
{
  "mcpServers": {
    "amz666": {
      "type": "http",
      "url": "https://open.amz666.ai/mcp/<YOUR_API_KEY>"
    }
  }
}
```

#### Codex
```bash
codex mcp add amz666 --url "https://open.amz666.ai/mcp/<YOUR_API_KEY>"
```

#### Antigravity (`~/.gemini/config/mcp_config.json`)
```json
{
  "mcpServers": {
    "amz666": {
      "serverUrl": "https://open.amz666.ai/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_API_KEY>"
      }
    }
  }
}
```

#### Cursor / Grok Build (`~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "amz666": {
      "url": "https://open.amz666.ai/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_API_KEY>"
      }
    }
  }
}
```

#### Qoder (`~/.qoder/mcp.json`)
```json
{
  "mcpServers": {
    "amz666": {
      "type": "streamableHttp",
      "url": "https://open.amz666.ai/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_API_KEY>"
      }
    }
  }
}
```

> Any other MCP client supporting **Remote Streamable HTTP** can connect to `https://open.amz666.ai/mcp` with `Authorization: Bearer <YOUR_API_KEY>`. After connecting, call `amz666_quota` (0 points) to verify connectivity.

---

## Real-World Workflow Prompts

### 1. Competitor & Review Pain-Point Mining

![Amazon Review Pain-Point Analysis Demo](https://assets.amz666.ai/open-web/demos/case-reviews-v2-poster.webp)

```text
Analyze Amazon US ASIN B0XXXXXXXX:
1. Call get_asin_detail to inspect its price, rating distribution, BSR, and bullets.
2. Call get_product_reviews (star="critical", pages=1, sort="recent") to fetch recent 1-3 star reviews.
3. Pick 3-5 representative review photo URLs and call get_review_images to inspect actual product defects.
4. Summarize the top 5 buyer complaints with direct review quotes and suggest actionable product improvements.
```

### 2. ABA Search Trend & Google Trends Seasonality Validation

```text
Validate demand and seasonality for the US keyword "portable neck fan":
1. Call get_aba_rank_trend for ["portable neck fan", "neck fan"] to check weekly rank trajectory and top-3 ASIN click/conversion shares.
2. Call get_google_trends for "portable neck fan" to compare Google search seasonality against ABA rank alignment.
3. Tell me when demand peaks, whether rank is improving or declining, and whether top clicks are concentrated.
```

### 3. Visual 1688 Sourcing + US FBA Fee Estimation

```text
Source and estimate unit economics for Amazon US ASIN B0XXXXXXXX:
1. Call get_asin_detail to get its main photo, selling price, and package dimensions/weight.
2. Use search_1688_by_image with the main photo URL to find matching 1688 factories, then call get_1688_product on the top candidate for exact SKU pricing and weight.
3. Call calculate_fba_fee with the package dimensions, weight, and target US selling price to estimate FBA fulfillment cost in USD.
```

---

## Operator, Support & Disclaimer

- **Operator**: Plus Innovation Network Company Limited (Hong Kong BRN: `77925691`)
- **Support**: [support@amz666.ai](mailto:support@amz666.ai)
- **License**: [MIT](./LICENSE)
- **Disclaimer**: AMZ666 is an independent third-party research tool operated by Plus Innovation Network Company Limited. It is not affiliated with, endorsed by, or sponsored by Amazon.com, Inc. or 1688.com. FBA fee outputs are estimates based on published rate rules and do not replace official Amazon measurements or billing.
