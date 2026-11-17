# Giorgia Ricciato — sito web

One-page website for Dott.ssa Giorgia Ricciato, Biologa Nutrizionista in Rome. Italian by default, with an English toggle. Plain HTML/CSS/JS in a single file, no build step.

## Before going live

All copy is stock text for now. Replace:

- **Contact details, Albo number, P.IVA, address:** the `CONFIG` object at the top of the `<script>` in `index.html`.
- **Italian copy:** directly in the HTML.
- **English copy:** the `EN` object in the same script (keys match `data-i18n` attributes).
- **Photos:** every `.ph` element is a placeholder; swap it for an `<img>`.
- **Testimonials:** the three quotes are samples and must become real reviews or be removed.
- **Prices, hours, credentials:** placeholders.
- **Legal pages:** add `privacy.html` and `cookie.html` (GDPR).
- **Contact form:** currently opens the visitor's email app. Swap for Formspree / Netlify Forms to receive submissions directly.

## Hosting

Any static host works (GitHub Pages, Netlify, Vercel). Open `index.html` locally to preview.
