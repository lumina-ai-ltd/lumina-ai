---
name: lumina-studio
description: Interactive Virtual Makeup & Salon Hair Try-On (VTO) advisor powered by Lumina AI Ltd. (Identity Lock™ & ChromaCore™). Use whenever the user wants to launch the interactive Lumina Studio, scan their selfie for personalized shade matching, match verified retail cosmetics (Sephora, Ulta, Super-Pharm, Terminal X, Factory 54, Be by Shufersal, Cult Beauty, and official regional retailers) to their unique traits, or preview makeup looks and professional salon hair dye/cuts with Before/After comparison.
---

# Lumina AI — Virtual Makeup & HairOS Studio

Lumina AI provides a **Closed-Catalog Virtual Try-On (VTO) & Salon Consultation Studio** directly inside Antigravity via MCP Apps (`ui://lumina-studio/app.html`).

## Core Capabilities & Privacy Guarantee

- **Identity Lock™ & ChromaCore™ (Patent-Pending):** Preserves 100% of the user's authentic facial geometry, pores, and lighting while simulating real retail cosmetic SKUs and professional salon hair color formulations.
- **Zero-Retention Biometric Privacy:** User portraits and diagnostics live strictly in `AES-256-GCM` volatile RAM with a 45-minute sliding TTL (`0` disk persistence) and can be wiped in `<1ms` at any time via **Purge RAM**.
- **Pro-Artist Shade & Style Matcher:** Ranks verified retail cosmetics and salon shades from Sephora, Ulta Beauty, Super-Pharm, Terminal X, Factory 54, Be by Shufersal, Cult Beauty, and official retailers in the user's geo by the user's unique traits.

## Recommended Workflow

1. **No Photo Provided Yet -> Open Interactive Studio (`lumina_open_studio`):**
   - Call `lumina_open_studio` (`domain: "makeup"` or `domain: "hair"`).
   - Tell the user they can upload a selfie directly inside the interactive Studio card, toggle **🇺🇸 US Stores** vs **🇮🇱 IL Stores**, swipe curated looks or matched catalog shades, drag the Before/After curtain, and switch back to any already-rendered look instantly for **0 credits**.
2. **User Attached a Portrait in Chat:**
   - For Makeup: call `lumina_makeup_bio_scan` first to seal the portrait in the 45-minute encrypted RAM vault, then let the user explore curated looks (`lumina_makeup_curate_looks`), personalized catalog matches (`lumina_makeup_catalog_search`), or render a look (`lumina_makeup_render`).
   - For Salon Hair: call `lumina_hair_bio_scan` to analyze the portrait's unique hair traits and tailored salon cuts, then render cuts, balayage, or 360° salon back views via `lumina_hair_render`.
3. **Authentication & Credits:**
   - New users automatically unlock **3 complimentary consultations** upon signing in via the OAuth 2.1 consent prompt (`https://api.lumina-makeup.com/oauth/authorize`) or at `https://ai.lumina-makeup.com/access`.
