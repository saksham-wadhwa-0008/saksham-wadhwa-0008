# Profile README Specification (`saksham-wadhwa-0008/saksham-wadhwa-0008`)

## Architecture & Camo Compatibility
GitHub sanitizes all SVGs served inside README markdown through its **Camo** image proxy. To ensure every banner renders reliably in both light and dark GitHub themes without broken fonts or stripped elements:

1. **Zero `<script>` and zero inline event handlers**.
2. **Zero external `@import` or remote URLs inside SVG `<style>` blocks**. Only native OS system sans (`-apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif`) and monospace (`ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace`) stacks are permitted.
3. **Pure SVG primitives + inline CSS `@keyframes`** (`kadamBreath`, `apexFloat`, `nucleusPulse`, `pulseRing`, `pulseDot`) so motion survives Camo sanitization cleanly.
4. **Dual-Theme `<picture>` wrappers** pairing `-dark.svg` and `-light.svg` variants via `media="(prefers-color-scheme: dark)"` and `media="(prefers-color-scheme: light)"`.
5. **Exact Vector Brand Geometry**:
   - Kadam banners use the exact 4-primitive paths from `/Applications/Projects/brand/kadam-mark-colour-light.svg` and `kadam-mark-colour-dark.svg`.
   - AKMERA banners use the exact Levitating Quantum Apex mark paths from `/Applications/Projects/AKMERA/akmera_mark_white.svg` (without corporate-entity wordmarks).

## Public Privacy Guardrails
- No personal phone numbers (strictly excluded across markdown, SVGs, and PDF links).
- No confidential client quotes, invoices, or unapproved brand names.
- Pre-incorporation sister venture positioning for AKMERA (`Independent Engineering & Product Studio · Pre-Incorporation Collective · Independent Sister Venture to Kadam`).
- Zero em dashes and zero cliché AI buzzwords.
