# Rimage supplier site — setup & SEO guide

A fast, static, SEO-structured site targeting your keywords:
**rimage media kit, rimage dvd/film, rimage, robotic cd burner, disc publisher.**

## Files
- `index.html` — homepage (brand + "robotic cd burner" / "disc publisher")
- `rimage-disc-publishers.html`
- `robotic-cd-dvd-burner.html`
- `rimage-media-kit.html`
- `rimage-thermal-film.html`
- `service-repair.html`
- `contact.html` — enquiry form
- `style.css`, `robots.txt`, `sitemap.xml`

## STEP 1 — Replace the placeholders (do this everywhere)
Search-and-replace across all files:
- `TheDiscPublisher.com` → your company name
- `www.thediscpublisher.com` → your real domain (in every file, plus robots.txt & sitemap.xml)
- `sales01.fasb@gmail.com` → your email
- `+60 12-225 3259` / `+60122253259` → your phone/WhatsApp
- The "R" logo box in the header — swap for your logo `<img>` if you have one
- Product specifics (model names like "Professional 5xxx") → the models you actually carry

Tip: any code editor (VS Code) can replace across all files at once.

## STEP 2 — Make the contact form actually send
Right now the form doesn't submit anywhere. Two easy options:
- **Netlify Forms** (free): the form already has `data-netlify="true"`. Host on Netlify and submissions appear in your dashboard + email. Remove the `onsubmit="return false"` from the `<form>` tag in contact.html.
- **Formspree**: set the form `action` to your Formspree endpoint URL.

## STEP 3 — Host it (all free, all fast)
Pick one:
- **Cloudflare Pages** or **Netlify** — drag the folder in, connect your domain.
- **GitHub Pages** — push the folder to a repo, enable Pages.
Static = fast load = better ranking. No WordPress needed.

## STEP 4 — Tell Google it exists (this is what gets you indexed)
1. Create a free **Google Search Console** account.
2. Verify your domain.
3. Submit `sitemap.xml`.
4. Set up a **Google Business Profile** (huge for local "near me" + brand trust).

## How ranking actually works here — manage expectations
- **Realistic wins:** "rimage media kit", "robotic cd burner", "disc publisher", "rimage thermal film", "rimage service Malaysia". These have buyer intent and weak local competition.
- **Hard:** ranking #1 for just **"rimage"** — the manufacturer owns that brand term. You can still appear for "rimage Malaysia / supplier / reseller".
- Ranking is **not instant** — expect weeks to months. It speeds up with: real backlinks (B2B directories, partners), genuine content, and Google Business Profile reviews.

## To strengthen ranking after launch
1. Add 2–3 real photos of actual units per page (rename files e.g. `rimage-disc-publisher.jpg`, fill alt text).
2. Replace placeholder model names with real specs — Google rewards specific, accurate content.
3. Get listed on Malaysian B2B directories with a link back to your site.
4. Add a short FAQ to each page answering real customer questions (great for SEO).
5. Keep the contact form prominent — that's your enquiry engine.
