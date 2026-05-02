# 10 Steps to Love Your Body

Landing page for the ebook **10 Steps to Love Your Body** by Chris Young-Ginzburg of Grove Circle Healing.

## Files

- `index.html` — the landing page
- `styles.css` — styles (soft feminine palette, serif display + Inter body)
- `assets/cover.png` — book cover (rendered from page 1 of the PDF)
- `assets/author.jpg` — author photo
- `assets/hibiscus.jpg` — decorative crop of the cover hibiscus
- `10 Steps to Love My Body.pdf` — source ebook

## Wiring up checkout

The Buy buttons currently show a placeholder alert. To enable real checkout:

1. Create a [Stripe Payment Link](https://dashboard.stripe.com/payment-links) for the ebook ($9.99).
2. Open `index.html` and find this line near the bottom:
   ```js
   const STRIPE_PAYMENT_LINK = "";
   ```
3. Paste your Payment Link URL between the quotes (e.g. `"https://buy.stripe.com/abc123"`).
4. Save and re-deploy.

Stripe Payment Links handle the checkout, receipt, and (with a fulfillment tool like [Stunning](https://www.stunning.co), Zapier, or a custom webhook) email delivery of the PDF.

## Local preview

Just open `index.html` in your browser — no build step.

```bash
# Or, with a tiny dev server:
python3 -m http.server 8000
# Then visit http://localhost:8000
```

## Deploying

Any static host will do — GitHub Pages, Netlify, Vercel, Cloudflare Pages.

For **GitHub Pages**: in your repo settings, under Pages, set the source to the `main` branch root. The site will be live at `https://flowformstudio.github.io/10stepstoloveyourbody/`.
