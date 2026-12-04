# idrisfunnel

Swedish landing page for the memecoin bot and the 150 000 kr giveaway. One static page, no build step.

- `index.html` – the whole page (styles and script are inside it), lime version
- `mw/index.html` – the same page in blue, served at `/mw`. It has its own `WHATSAPP_NUMBER` setting and its own placeholders
- `assets/` – the photos and Telegram screenshots

## Before it goes live

Open `index.html` (and `mw/index.html`, which is a separate copy) and fill in:

1. **WhatsApp number** – at the bottom of the file, change `WHATSAPP_NUMBER` (digits only, with country code, e.g. `4670…`). The number in there now is a placeholder.
2. **Video** – already in place (`assets/vsl.mp4`, with `assets/vsl-poster.jpg` as the still frame). To swap it, replace those two files with new ones of the same names. The blue `/mw` page has its own video: `assets/vsl-mw.mp4` and `assets/vsl-mw-poster.jpg`.
3. **Placeholders in square brackets** – search for `[` to find them: `[SISTA DAG]`, `[STARTDATUM – SLUTDATUM]`, `[FÖRETAGSNAMN]`, `[ORG.NR]`, `[ADRESS]`, `[E-POST]`, `[ÖVRIGA VILLKOR]`.
4. **Footer links** – Integritetspolicy, Villkor, Tävlingsvillkor and Kontakt point to `#`. Link them to real pages.

## Hosting

Any static host works (GitHub Pages, Netlify, Vercel, Cloudflare Pages). Point it at the repo root.
