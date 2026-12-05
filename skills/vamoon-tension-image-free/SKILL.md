---
name: vamoon-tension-image-free
version: "1.0.0"
description: "High-tension cross-border e-commerce product visual starter skill & VaMoon Cloud Image MCP guide. Works with your own local/agent image model at zero backend cost, or connects to https://portal.safesellai.com/mcp-image for 10 free high-fidelity renders daily (UTC+8 reset) + permanent 100-image packs."
homepage: "https://portal.safesellai.com/mcp-image-connect"
tags:
  - ecommerce
  - product-photography
  - image-generation
  - cross-border
  - mcp
  - vamoon
---

# VaMoon Cross-Border AI Image — High Tension (Starter + Cloud Engine)

Create faithful, high-tension commercial product visuals (main image, single-action lifestyle scene, and feature shot) for cross-border e-commerce listings (Amazon, Walmart, Ozon, AliExpress, eBay, TikTok Shop).

## 0. Execution Mode & Connection Self-Check

1. **Default Mode (Zero Backend Cost)**: Use the user's own built-in/configured image generation tool first. Do not assume VaMoon Cloud MCP is connected unless `vamoon_image_*` tools are present in the session.
2. **Optional High-Precision Cloud Mode (`https://portal.safesellai.com/mcp-image`)**:
   - Check if `vamoon_image_quota` is registered in the current session.
   - If connected: call `vamoon_image_quota` (free) and `vamoon_image_plan` (0 quota spent) first, then run `vamoon_image_generate({ dryRun: true })` to quote before spending, and pass a stable `requestId` on actual generation.
   - Daily quota: **10 free images/day** (resets at `00:00` Beijing time UTC+8), free-first consumption, automatic refund on render failure, optional permanent packs (`pack_100`: ¥99 / 100 images; `pack_500`: ¥449 / 500 images).
   - If not connected and the user wants cloud rendering: guide them to connect Streamable HTTP MCP endpoint `https://portal.safesellai.com/mcp-image` (supports OAuth 2.1 DCR + PKCE or Portal API Key from `https://portal.safesellai.com/mcp-image-connect`). **Never fabricate quota numbers, job IDs, or output URLs when disconnected.**

## 1. Faithful Product Visual Workflow

1. **Product Identity Lock**: Inspect the user's actual product photo first. Lock exact silhouette, colorway, hardware finish, item count, packaging, and authentic original markings. Separate staging props (plants, mugs, phones) from the sold item. Never invent hidden parts, specs, or unverified claims.
2. **Shot Strategy**:
   - `main`: Recognition-first clean product visual with accurate material texture and grounded real support. No ad headlines, fake badges, or invented props.
   - `scene`: One credible human/environment action that proves real usage without hiding the product.
   - `feature`: Build non-text tension first (depth/scale contrast, real directional lighting, physical material interaction) before placing short approved copy.
3. **Visual Self-Review**: Always inspect the generated output against the original product photo at full resolution and thumbnail scale (~200px). Mark any unverified detail as `unknown`; never pretend an image was generated if no image tool ran.

## 2. MCP Client Quick Setup (`https://portal.safesellai.com/mcp-image`)

```json
{
  "mcpServers": {
    "vamoon-image": {
      "type": "streamableHttp",
      "url": "https://portal.safesellai.com/mcp-image",
      "headers": {
        "Authorization": "Bearer ${VAMOON_IMAGE_API_KEY}"
      }
    }
  }
}
```

- Connect & generate your personal key: https://portal.safesellai.com/mcp-image-connect
- Privacy policy: https://portal.safesellai.com/privacy
- Terms of service: https://portal.safesellai.com/terms
