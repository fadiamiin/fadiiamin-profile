# fadiamin.com — Vercel + GitHub deployment

Static site: no build command, no framework. Root = this folder.

## Option A — GitHub connected to Vercel (recommended)
1. Create a GitHub repo, e.g. `fadiamin-com` (private or public).
2. Push this folder:
   ```bash
   cd fadiamin-new
   git init && git add . && git commit -m "New fadiamin.com black & white editorial site"
   git branch -M main
   git remote add origin https://github.com/<YOUR-USERNAME>/fadiamin-com.git
   git push -u origin main
   ```
3. Vercel Dashboard → Add New → Project → Import that GitHub repo.
4. Framework Preset: **Other**. Build Command: *(empty)*. Output Directory: *(empty / root)*.
5. Deploy. Every `git push` to `main` then auto-deploys to production; other branches get preview URLs.
6. Project → Settings → Domains → add `fadiamin.com` and `www.fadiamin.com`, follow Vercel DNS instructions at the registrar (A record / CNAME shown there). Set www as primary (site canonical is https://www.fadiamin.com/).

## Option B — Vercel CLI (no GitHub)
```bash
npm i -g vercel
cd fadiamin-new
vercel        # preview deployment
vercel --prod # production
```

## Before go-live checklist
- [ ] Contact form currently only shows a thank-you message — connect a backend (FormSubmit to info@myskies.net, or Vercel serverless + Resend) before launch.
- [ ] Full Arabic translation of body sections (hero/kicker/lead already AR/EN toggle).
- [ ] Confirm education/credentials rows and dates; MSc removed everywhere.
- [ ] After domain switch: submit https://www.fadiamin.com/sitemap.xml in Google Search Console + Bing Webmaster.
- [ ] Keep old site backup until new one is verified live.
