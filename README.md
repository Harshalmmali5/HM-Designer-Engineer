# हर्षल एम. माळी — Vastu Designer & Engineer

Single-file business website (`index.html`) — no build tools, no dependencies. Marathi-first,
matching the HM flyer branding (cream background, HM green, deep blue).

## View locally

Double-click `index.html`.

## Add real project photos

1. Create a folder named `images` next to `index.html`.
2. Copy project photos into it (e.g. `project1.jpg`, `project2.jpg`, `project3.jpg`).
3. In `index.html`, find each placeholder block:
   ```html
   <div class="thumb">फोटो येथे टाका<br>(images/project1.jpg)</div>
   ```
   and replace with:
   ```html
   <div class="thumb"><img src="images/project1.jpg" alt="Project photo"></div>
   ```
   Add more `.folio` cards by copying an existing one.

## Publish on GitHub Pages (same steps as the portfolio site)

```cmd
cd C:\HM-Designer-Engineer
git init
git add .
git commit -m "HM  website"
git remote add origin https://github.com/<username>/HM-Designer-Engineer.git
git push -u origin main
```

Then: repo **Settings → Pages** → Deploy from a branch → `main` / root → Save.
Live at `https://<username>.github.io/harshal-mali-website/` in a minute or two.
(Repo must be public for free Pages hosting — and do NOT type anything in the
Custom domain box unless a real domain has been purchased.)

## Contact details used

- Phone / WhatsApp: 84591 41388 (links use +91 country code: `wa.me/918459141388`)
- Instagram: (https://www.instagram.com/harshal_mali_studio)
"# harshal-mali-website" 
