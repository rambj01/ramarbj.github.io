# Ramar BJ — MagicBook Portfolio (Static)

An interactive **flip‑book portfolio** for Ramar BJ, a web developer from Dindigul,
Tamil Nadu. This is a fully static conversion of the original MagicBook WordPress
theme — the book‑flip interface, animations, portfolio grid, category filters and
contact section are preserved, but **nothing here needs WordPress, PHP or MySQL**.
It can be hosted on any static host, including GitHub Pages.
---

## Technology stack

- **HTML5 / CSS3** — single‑page `index.html` with the original MagicBook styling.
- **JavaScript (vanilla + jQuery 3.7.1)** — the book‑flip engine (`script.min.js`,
  `plugins.min.js`), jQuery UI, Isotope (portfolio filtering), FlexSlider, ColorBox
  and the WPBakery (`js_composer`) front‑end layout script.
- **Font Awesome 4.7** icons and Google Fonts (Roboto, Raleway, Marvel, …).
- **No build step.** There is no Vite/Tailwind/Node toolchain — the files are served
  exactly as they sit on disk.
- **Formspree** (optional) for the contact form — see *Contact form configuration*.

## Project structure

```
magicbook-fashion/
├── index.html                      # The entire site (the flip book)
├── README.md
├── .gitignore
└── assets/
    ├── css/
    │   └── cf7.css                 # Contact-form field styling
    ├── img/                        # Portfolio screenshots, cover, profile photo
    │   ├── 2014/09/
    │   └── 2015/05/
    ├── magicbook/                  # The MagicBook theme (CSS, JS, fonts, images)
    │   ├── css/magicbook.min.css
    │   ├── style.css
    │   ├── font-awesome/
    │   ├── img/necessity/          # page-corner.png, nav-prev/next.png, loader
    │   ├── img/patterns/           # chalkboard background texture
    │   └── js/                     # script.min.js, plugins.min.js, pushy.js, colorbox…
    ├── magicbook-addon/            # Theme add-on CSS/JS
    ├── js_composer/                # WPBakery layout CSS/JS + FlexSlider
    └── vendor/                     # jQuery, jQuery UI, polyfills, block-library CSS
```

> **Why the folder names?** Each stylesheet references its own fonts/images with
> relative paths (`url(../fonts/…)`). The asset *sub‑trees* were moved intact into
> `assets/` so every one of those internal references still resolves — this is why
> you won't find a single `wp-content/` path left in `index.html`, yet the original
> CSS works untouched.

## Local testing

The site must be served over HTTP (opening `index.html` via `file://` breaks some
relative requests). From the project folder:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000/>. Any static server works equally well
(`npx serve`, `php -S localhost:8000`, the VS Code *Live Server* extension, etc.).

**Verified during conversion** (served over HTTP, at the domain root *and* under a
repository sub‑path):

- Page loads; all CSS, JS, fonts and images return **200** (no 404s, no console errors).
- Book cover renders, **Read Me** opens the book, page‑flip navigation works.
- Portfolio grid, Isotope filters (ALL / WordPress / Web Flow / Figma) and item links present.
- Responsive with **no horizontal overflow** at 1920, 1366, 1024, 768, 390, 375 and 320 px; the mobile (Pushy) menu appears on small screens.
- The map points to Dindigul, Tamil Nadu.

## Contact form configuration

The form (*Contact* page of the book) is wired for **Formspree** but ships with a
**placeholder** endpoint, so it does not send anything yet. To enable it:

1. Create a free form at <https://formspree.io/> and copy your form ID
   (looks like `xvojkbzq`).
2. In `index.html`, find:
   ```html
   <form id="contact-form" action="https://formspree.io/f/your_form_id" method="POST" …>
   ```
   and replace `your_form_id` with your real ID, e.g.
   `action="https://formspree.io/f/xvojkbzq"`.
3. Reload and send a test message. On success the form resets and shows a
   confirmation; on failure it shows an inline error.

Until a real ID is set, submitting shows *"Contact form is not configured yet"* —
it never pretends to deliver mail. The form already includes validation, a sending
state, a honeypot anti‑spam field and double‑submit protection.

## How to update portfolio projects

Portfolio items live in `index.html` inside `.portfolio-container` blocks. Each item:

```html
<div class="portfolio-item audio">            <!-- category class (see note) -->
    <img src="assets/img/2014/09/matmorris.png" alt="Official Matt Morris">
    <div class="mask">
        <a href="https://officialmattmorris.com/" target="_blank">
            <h4>Official Matt Morris</h4>
            <p>…short description…</p>
        </a>
    </div>
</div>
```

- **Image:** point `src` at a file in `assets/img/…` and update the `alt` text.
- **Link / title:** edit the `href` and `<h4>`.
- **Filter category:** the filter buttons map to three underlying classes —
  `audio` → **WordPress**, `video` → **Web Flow**, `costume` → **Figma**
  (the button labels are set in the `.portfolio-filters` lists). Add one of those
  classes to place an item under a filter. If you rename a filter button, keep its
  `data-filter` value (`.audio`/`.video`/`.costume`) matching the item classes.

## How to manage images and assets

- Put new images in `assets/img/` and reference them with a **relative** path
  (`assets/img/…`) — never a leading `/`, so the site keeps working under a
  GitHub Pages sub‑path.
- Theme graphics (book corner, nav arrows, loader) are in
  `assets/magicbook/img/necessity/`.
- Optimise large JP/PNG files before adding them; images lazy‑load where sensible.

## GitHub repository setup

```bash
# from the project folder (already a git repo with a backup on `master`)
git add -A
git commit -m "Static MagicBook portfolio"
git branch -M main
git remote add origin https://github.com/<your-username>/ramar-bj-portfolio.git
git push -u origin main
```

> The repo already contains a **`master`** branch holding the untouched original
> scrape as a backup, and the conversion work on **`static-conversion`**. Review the
> branches and pick whichever you want as your default before pushing.

## GitHub Pages deployment

1. Push the repo to GitHub (above).
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch.**
3. Choose the branch (e.g. `main`) and folder **`/ (root)`**, then **Save**.
4. Your site publishes at `https://<username>.github.io/<repo-name>/`.

All asset paths are **relative**, so the site works whether it is served at a domain
root or under `/<repo-name>/` — this was tested explicitly. No `404.html` or SPA
routing is required because it is a single page.

## Known limitations / remaining manual steps

- **Contact form** needs a real Formspree ID (see above) before it can send mail.
- **Map** uses Google's keyless embed centred on *Dindigul* (city‑level, so it does
  not expose the exact residential address shown in the contact text).
- **Social icons** in the contact section are intentionally left as `#` placeholders
  — no profile URLs were invented. Replace the `href="#"` values with real profiles
  when available.
- **Nav arrows** (`nav-prev.png` / `nav-next.png`) were missing from the original
  scrape and have been regenerated as simple chevrons; swap them for custom art if
  you prefer.
- A few decorative theme assets referenced by the minified CSS for features this
  page doesn't use (e.g. Fancybox loader, default portfolio cover) were not present
  in the scrape; they are only requested by unused styles, so no broken images appear.
- Portfolio item descriptions still contain some *Lorem ipsum* placeholder text from
  the original theme — replace with real copy when ready.
- `og:image` uses a relative path; set an absolute URL once the production domain is
  known for reliable social‑media previews. A `<link rel="canonical">` was
  intentionally left out until the final URL is decided.

## License / credits

Built on the **MagicBook** theme (FocuxTheme). Portfolio content © Ramar BJ.
