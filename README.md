# Quest Construction — Roof Underwriter

A self-contained web tool that helps a salesperson price a roofing job and instantly see whether it makes money. Pick a roof system, fill in labor and material quantities, enter the customer's quote, and the tool shows the net profit, margin, and a health verdict in real time. It also has a "price to a margin" slider, a payment schedule, admin-locked pricing, and save/print.

This repo contains **three visual designs of the same tool** plus a showcase page to compare them.

## View it

Open **`index.html`** — a showcase that previews all three designs live and lets you open any one full screen. No build step or server required; just open the file in a browser. (If you enable **GitHub Pages** on this repo, `index.html` becomes the live site.)

## Files

| File | What it is |
|------|------------|
| `index.html` | Showcase / comparison page for the three designs |
| `bright-board.html` | **Bright Board** — white canvas, bold color-blocked section groups, big type |
| `warm-studio.html` | **Warm Studio** — warm cream, black sidebar, amber + soft pastels, results rail |
| `monochrome-studio.html` | **Monochrome Studio** — sage canvas, near black-and-white, big black profit card |

Each design is a single, standalone HTML file (HTML + CSS + JavaScript inline). The calculator logic is identical across all three; only the look differs.

## Notes

- **Saved deals** use the browser's local storage, so they stay on the device/browser they were saved in.
- **Admin / pricing lock:** material prices (and labor on new construction) are locked until you click **Admin**. To require a code, set `ADMIN_PIN` near the top of the `<script>` in each file.
- **Sales tax** is set to 8.5% via `TAX_RATE` in the same script; change it there if needed.
- Fonts load from Google Fonts, so the designs look best with an internet connection.

---
Prepared June 2026 · Quest Construction
