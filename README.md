# idrisfunnel

Swedish landing page for the memecoin bot and the 150 000 kr giveaway. One static page, no build step.

- `index.html` – the front page: the blue version (MW), with its own video `assets/vsl-mw.mp4`
- `g3/index.html` – the lime/green version, served at `/g3`, with its own video `assets/vsl.mp4`
- `mw/index.html` – only a redirect, so old `/mw` links land on the front page
- `assets/` – the photos and Telegram screenshots

## Before it goes live

Open `index.html` and `g3/index.html` (they are separate copies, each with its own `WHATSAPP_NUMBER` setting) and fill in:

1. **WhatsApp number** – at the bottom of the file, change `WHATSAPP_NUMBER` (digits only, with country code, e.g. `4670…`). The number in there now is a placeholder.
2. **Video** – already in place. The front page uses `assets/vsl-mw.mp4` + `assets/vsl-mw-poster.jpg`; `/g3` uses `assets/vsl.mp4` + `assets/vsl-poster.jpg`. To swap one, replace the two files with new ones of the same names.
3. **Placeholders in square brackets** – search for `[` to find them: `[SISTA DAG]`, `[STARTDATUM – SLUTDATUM]`, `[FÖRETAGSNAMN]`, `[ORG.NR]`, `[ADRESS]`, `[E-POST]`, `[ÖVRIGA VILLKOR]`.
4. **Footer links** – Integritetspolicy, Villkor, Tävlingsvillkor and Kontakt point to `#`. Link them to real pages.

## Hosting

Any static host works (GitHub Pages, Netlify, Vercel, Cloudflare Pages). Point it at the repo root.
