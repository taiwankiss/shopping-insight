# Shopping Insight

**Everything I Bought.** A scroll-driven, single-page report on nine and a half years of online shopping (2017.01 – 2026.09): 732 orders, 895 items, NT$428,904.

Big running type and numbers carry the story through ten scenes: title, overview, categories, price bands, years, special moments, sale days, category shifts, takeaways and data notes. Each scene arrives with its own transition as you scroll.

## Stack

- Plain HTML, CSS and JavaScript in one file, no libraries, no build step
- One sticky stage driven by a single scroll timeline; canvas for the 895-dot price chart
- With "reduce motion" turned on, the page becomes a normal, static layout

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page |
| `icon.svg`, `favicon.png`, `apple-touch-icon.png`, `icon-512.png` | Icons |
| `cart_wire.glb`, `cart_wire.glb.txt`, `blender/cart_wire.py` | The 3D cart from the previous version, no longer used by the page |

## Run locally

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765.

Amounts are converted at 1 CNY = 4.65 TWD and exclude cancelled orders.
