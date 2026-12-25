# Allen Suarez - Portfolio Website

Personal portfolio website built with HTML, CSS (Bootstrap 5) and vanilla JavaScript.
Published with GitHub Pages at [allensuarez.com](https://allensuarez.com).

## Structure

```
.
├── index.html    # Page markup (sections: Home, About, Courses, Projects, Profile, FAQ, Contact)
├── styles.css    # Custom styles on top of Bootstrap (variables, cards, animations, responsive)
├── favicon.svg   # Site icon
├── CNAME         # Custom domain for GitHub Pages
└── img/          # Optimized WebP images (converted/resized, see notes below)
```

## Run locally

No build step. Open `index.html` in a browser, or serve the folder:

```powershell
npx serve .
# or
python -m http.server 8000
```

## Notes

- **Images:** keep them in WebP, resized to their displayed size (hero 1200px wide,
  carousel 900px, profile 480px). Convert with e.g. [Sharp](https://sharp.pixelplumber.nz/):
  `sharp(input).resize({ width: 1200 }).webp({ quality: 80 })`.
- **Anchor offset:** the fixed navbar is compensated with `scroll-padding-top`
  on `html` in `styles.css` (`--navbar-height`). Keep both in sync.
- **Animations:** `.fade-up` elements start hidden and get `.visible` from the
  IntersectionObserver in `index.html`. A `<noscript>` fallback keeps content
  visible if JS is disabled, and `prefers-reduced-motion` disables the animation.
- **Deploy:** push to the `main` branch; GitHub Pages serves it automatically.
