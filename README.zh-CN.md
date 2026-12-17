[English](./README.md) | 简体中文

# AMZ666 亚马逊选品 MCP

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/amz666-ai/amz666-mcp)
[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-ai.amz666%2Famz666--mcp-FF6A00?style=flat)](https://registry.modelcontextprotocol.io/v0.1/servers?search=amz666)
[![Glama MCP](https://img.shields.io/badge/Glama-MCP_Server-111111?style=flat)](https://glama.ai/mcp/servers/amz666-ai/amz666-mcp)
[![LobeHub MCP](https://img.shields.io/badge/LobeHub-MCP_Directory-000000?style=flat)](https://lobehub.com/mcp/amz666-ai-amz666-mcp)

![AMZ666 亚马逊选品 MCP](https://open.amz666.ai/og-cover.png)

**面向 Amazon 美国站的官方远程 Streamable HTTP MCP 服务：一站覆盖商品调研、差评分析、ABA 排名趋势、Google 趋势对齐、1688 以图找货与美国站 FBA 费用估算。**

无需本地部署、无需配置浏览器抓包，在 Cherry Studio、豆包工作、WorkBuddy、Claude Code / Desktop、Codex、Cursor、Antigravity、Qoder 中填入连接地址即可开箱即用。

- **官网与控制台**：[https://open.amz666.ai](https://open.amz666.ai)
- **MCP 服务地址**：`https://open.amz666.ai/mcp`
- **新人体验**：注册即赠 **15 点**免费体验额度，按次透明计费（**0–3 点/次**），无订阅月费，点数长期有效。

---

## 核心特性

- **远程 Streamable HTTP**：统一接入 `https://open.amz666.ai/mcp`，支持 URL 拼入密钥（`https://open.amz666.ai/mcp/<YOUR_API_KEY>`）或 `Authorization: Bearer <YOUR_API_KEY>` 请求头鉴权。
- **0–3 点按次透明计点**：调用前清晰标明点数，`get_review_images`、`calculate_fba_fee`、`amz666_quota`、`amz666_redeem` 均为 **0 点免费**。
- **异常自动退点**：执行超时、上游异常或未完成确认的失败调用自动全额退回点数，不扣冤枉点。
- **不留存 Prompt**：不保存用户的选品提示词与对话内容，不用于任何模型训练。

---

## 工具清单（13 个业务工具 + 2 个账户工具）

### 市场调研

| 工具名 | 计点 | 站点覆盖 | 说明 |
| --- | --- | --- | --- |
| `get_asin_detail` | 1 点 / 次 | 美国站（最完整含容灾），他国站（基础查询） | 按 ASIN 获取标题、五点、价格、星级、评分分布、品牌、BSR、月销量、主图与公开 top 评论。 |
| `search_products` | 1 点 / 次（`serp` 2 点） | 美国站（支持 `serp` 与完整字段），他国站（基础查询） | 按关键词搜索亚马逊前台商品列表；`mode="serp"`（仅 US）返回广告位与自然位名次。 |
| `list_bestsellers` | 1 点 / 次 | 仅美国站 | 获取美国站前台实时畅销榜（Best Sellers）或新品榜（New Releases），每页最多 50 条（支持第 1–2 页）。 |
| `get_product_reviews` | 2 点 / 页 | 仅美国站 | 按 ASIN 分页读取美国站评论原文（每页 10 条），支持星级筛选（`all` / `critical` / `positive` / `1`–`5`）、排序、变体口径、Vine 标记与带图筛选。 |
| `get_review_images` | **0 点（免费）** | 仅美国站 | 根据 `get_product_reviews` 返回的实拍图链接加载买家评论真实图片画面。 |

### ABA 与趋势

| 工具名 | 计点 | 站点覆盖 | 说明 |
| --- | --- | --- | --- |
| `get_aba_rank_trend` | 1 点 / 次 | 仅美国站 | 查询 1–5 个精确关键词在美国站 ABA 周榜的搜索频率排名走势（数值越小越热）、同比均值及前三点击/成交 ASIN 份额。 |
| `get_aba_weekly_leaderboard` | 1 点 / 次 | 仅美国站 | 发现美国站 ABA 周榜热词（`top`）、飙升词（`rising`）与近 8 周新上榜词（`new`），含点击分类与品牌（最多 50 条）。 |
| `get_google_trends` | 3 点 / 次 | 仅美国站 | 查询美国 Google Trends 逐周相对热度，并与亚马逊 ABA 周排名对齐季节性波峰波谷与秩相关度。 |

### 1688 找货（人民币 CNY）

| 工具名 | 计点 | 站点覆盖 | 说明 |
| --- | --- | --- | --- |
| `search_1688` | 1 点 / 次 | 全站点适用 | 按中文关键词与 CNY 价格区间在 1688 搜索货源，返回分档价、起订量、销量与工厂评分。 |
| `search_1688_by_image` | 2 点 / 次 | 全站点适用 | 按参考图片链接（如竞品主图）在 1688 以图搜图，找外观相似同款货源与报价。 |
| `get_1688_product` | 1 点 / 次 | 全站点适用 | 按 1688 商品 ID 或完整链接查看材质属性、阶梯价以及各 SKU 规格真实价格、库存与单件重量。 |
| `get_1688_shop_items` | 1 点 / 次 | 全站点适用 | 按店铺 `memberId` 查看指定 1688 工厂或店铺在售商品列表、价格与销量。 |

### 成本测算与账户管理

| 工具名 | 计点 | 站点覆盖 | 说明 |
| --- | --- | --- | --- |
| `calculate_fba_fee` | **0 点（免费）** | 仅美国站（不含服装与危险品） | 按公制或英制包装尺寸、重量与预计售价估算美国站 FBA 配送费（美元 USD）。 |
| `amz666_quota` | **0 点（不计点）** | 账户 | 查询当前账户剩余点数、累计消耗与近期流水明细。 |
| `amz666_redeem` | **0 点（不计点）** | 账户 | 在 AI 对话内直接兑换福利码或充值兑换码。 |

### 站点覆盖边界说明

- **美国站（US）**：支持全部 13 个业务工具，数据最完整（含评论原文与实拍图、SERP 广告位、前台榜单、ABA 周榜与趋势、Google 趋势对齐、美国站 FBA 费用估算）。
- **其他亚马逊站点**：支持 `get_asin_detail` 与 `search_products`（`mode="default"`）基础查询，部分字段可能缺失。
- **1688 找货**：不限亚马逊站点，采购侧统一以人民币（CNY）计价。

---

## 8+ AI 客户端快速接入

1. 访问 [https://open.amz666.ai](https://open.amz666.ai) 注册登录，自动领取 **15 点**新人体验额度并复制 API Key。
2. 将下方配置中的 `<YOUR_API_KEY>` 替换为你的密钥即可。

### 桌面工作台

#### Cherry Studio
- **服务器名称**：`amz666`
- **传输类型**：`streamableHttp`
- **URL**：`https://open.amz666.ai/mcp/<YOUR_API_KEY>`

#### 豆包工作
- **服务名称**：`amz666`
- **连接方式**：`Streamable HTTP`
- **服务地址 (URL)**：`https://open.amz666.ai/mcp/<YOUR_API_KEY>`

#### WorkBuddy
- **服务名称**：`amz666`
- **通信协议**：`Streamable HTTP`
- **MCP 地址**：`https://open.amz666.ai/mcp/<YOUR_API_KEY>`

### AI 编程与 Agent 工具

#### Claude Code / Claude Desktop
**Claude Code（终端一行命令）**：
```bash
claude mcp add --transport http amz666 "https://open.amz666.ai/mcp/<YOUR_API_KEY>"
```

**Claude Desktop（`claude_desktop_config.json`）**：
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

#### Antigravity（`~/.gemini/config/mcp_config.json`）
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

#### Cursor / Grok Build（`~/.cursor/mcp.json`）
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

#### Qoder（`~/.qoder/mcp.json`）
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

> 其他任何支持 **Streamable HTTP** 的 MCP 客户端均可直接连接 `https://open.amz666.ai/mcp` 并传入 `Authorization: Bearer <YOUR_API_KEY>`。配置完成后可调用一次免费的 `amz666_quota` 验证连通性。

---

## 三大实战选品 Prompt

### 1. 竞品详情与差评分析排雷

![亚马逊差评分析实战演示](https://assets.amz666.ai/open-web/demos/case-reviews-v2-poster.webp)

```text
帮我分析美国站 ASIN B0XXXXXXXX：
1. 调用 get_asin_detail 查看价格、评分分布、BSR 与五点卖点。
2. 调用 get_product_reviews（star="critical", pages=1, sort="recent"）拉取近期 1~3 星差评原文。
3. 挑选 3~5 张有代表性的差评实拍图链接，调用 get_review_images 查看真实问题画面。
4. 汇总前 5 大买家痛点并附上评论原文依据，给出产品改进建议。
```

### 2. ABA 排名趋势与 Google 趋势季节性验证

```text
帮我评估美国站关键词 "portable neck fan" 的需求走势与季节性：
1. 调用 get_aba_rank_trend 查询 ["portable neck fan", "neck fan"] 的 ABA 周榜排名趋势与前三点击/成交份额。
2. 调用 get_google_trends 查询 "portable neck fan" 的美国站 Google 趋势，并对比 ABA 峰值波谷对齐情况。
3. 总结旺季启动时间、当前热度变化方向，以及头部点击是否高度集中。
```

### 3. 1688 以图找货与美国站 FBA 费用估算

```text
帮我测算美国站 ASIN B0XXXXXXXX 的供应链成本与 FBA 费用：
1. 调用 get_asin_detail 获取主图链接、售价与包装尺寸重量。
2. 用主图链接调用 search_1688_by_image 在 1688 以图找货，选出最匹配的工厂链接调用 get_1688_product 核对各 SKU 规格价与单件重量。
3. 调用 calculate_fba_fee 结合包装尺寸重量与目标售价估算美国站 FBA 配送费（美元）。
```

---

## 运营主体、支持与免责声明

- **运营主体**：Plus Innovation Network Company Limited（香港商业登记证号：`77925691`）
- **客服邮箱**：[support@amz666.ai](mailto:support@amz666.ai)
- **开源协议**：[MIT](./LICENSE)
- **独立第三方声明**：AMZ666 为 Plus Innovation Network Company Limited 独立运营的第三方亚马逊选品研究工具，与 Amazon.com, Inc. 或 1688.com 无任何关联、授权或赞助关系。FBA 费用计算结果基于公开费率规则估算，仅供成本测算参考，不代替亚马逊官方实际称重与扣费。
