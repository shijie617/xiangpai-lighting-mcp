# Xiangpai Lighting B2B Factory Remote MCP Server

Official Remote MCP Server for **Zhongshan Xiangpai Lighting Co., Ltd.** (`https://www.xiangpailighting.com/api/mcp`), a direct decorative lighting OEM/ODM factory in Henglan, Zhongshan, China specializing in natural Spanish alabaster chandeliers, solid brass wall sconces, and hospitality lighting packages.

## Remote Endpoint

- **Streamable HTTP (JSON-RPC 2.0, MCP 2025-03-26)**: `https://www.xiangpailighting.com/api/mcp`
- **Authentication**: None required (public read-only catalog/spec/sizing tools + rate-limited B2B RFQ tool)
- **Discovery Manifest**: `https://www.xiangpailighting.com/.well-known/mcp.json`
- **OpenAPI Spec**: `https://www.xiangpailighting.com/openapi.json`
- **llms.txt**: `https://www.xiangpailighting.com/llms.txt`

## Available Tools

1. `search_lighting_catalog` — Search live published chandeliers, pendants, wall sconces, ceiling lights, table & floor lamps by keyword, category, material (Spanish alabaster, solid brass, crystal, glass), or hospitality space.
2. `get_product_specs` — Fetch full B2B technical specs by slug, product ID, or factory SKU (110V–240V, ETL/cETL/CE/SAA policy, MOQ 5 pcs mixable, 20–25 days production).
3. `calculate_fixture_sizing` — Built-in hospitality & residential fixture sizing calculator with dual-unit (in / cm) outputs, 45%–60% alabaster lumen compensation, ADA 4-inch corridor rules, and matching live products.
4. `get_brand_and_trade_info` — Direct factory capabilities, MOQ, sampling (7–10 days), mass production (20–25 days), ISPM-15 export crating & 3%–5% spare panels.
5. `submit_custom_rfq` — Submit a custom B2B project RFQ directly to the factory engineering team (rate-limited to 3/hour per IP).
