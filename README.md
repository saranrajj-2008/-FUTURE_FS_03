# ARUMUGAN CONSTRUCTION Website

A single-page website for ARUMUGAN CONSTRUCTION, a real estate development and construction company in Kumbakonam, Tamil Nadu. Built with plain HTML, CSS and a little JavaScript. No framework or build step.

## Project structure

```
.
├── index.html          # the whole site (HTML, CSS and JS in one file)
├── README.md
└── images/
    ├── hero.jpg        # hero background (villa)
    ├── site-works.jpg  # about section and "Building works" card
    ├── residential.jpg # gallery: residential
    └── commercial.jpg  # gallery: commercial
```

## Sections

1. **Home**: hero with call-to-action buttons and the 4.9 / 5 Google rating
2. **About us**: company introduction and approach
3. **Services**: six services (residential, house planning, building construction, real estate development, consultation, project management)
4. **Projects**: gallery of illustrative images
5. **Reviews**: seven Google reviews in a slow scrolling row (pauses on hover)
6. **Why Arumugan**: four reasons to choose the company
7. **Contact**: phone, address, WhatsApp and an enquiry form

## Run locally

Open `index.html` in any browser. Keep the `images` folder next to it.

For a local server instead:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy

Because it is a static site, any static host works.

**Vercel**
1. Push this folder to a GitHub repository.
2. Import the repository in Vercel.
3. Leave the framework preset as "Other" and deploy. No build command or output directory is needed.

**GitHub Pages**: push to a repository, then go to Settings > Pages and choose the main branch and the root folder.

## How to edit

| What | Where in `index.html` |
| --- | --- |
| Colors | CSS variables in `:root` (`--gold`, `--navy`, `--cream`, and so on) |
| Fonts | Google Fonts link in `<head>` (Space Grotesk and Manrope) |
| Phone number | Search for `9788968177` and update every match (`tel:` and `wa.me` links) |
| Address and map link | Search for `Dr Besant Road` and update the text and the Google Maps URL |
| Reviews | The `.rev` blocks inside `#marq` |
| Photos | Replace the files in `images/`, keeping the same names |

### Contact form

The enquiry form does not send email. On submit it opens WhatsApp (`wa.me/919788968177`) with the name, phone, email and project message pre-filled, and the visitor sends it from there. To change the number, update the `wa.me` links and the `window.open(...)` line in the script at the bottom of the file.

## Notes

- The gallery and about photos are **illustrative images**, not photographs of completed projects. The page says so. Replace them with real project photos when you have them.
- The photos were cropped from a screen recording, so they are lower resolution than ideal. Swap in full-size originals for a sharper result.
- Reviews are real Google reviews shown as written. Keep them accurate if you update them.
- Fonts load from Google Fonts, so they need an internet connection. The page falls back to system fonts if they fail to load.
- The marquee animation turns off for visitors who have "reduce motion" enabled.

## Contact

ARUMUGAN CONSTRUCTION
38A, Dr Besant Road, Anna Nagar, Kumbakonam, Tamil Nadu 612001, India
Phone / WhatsApp: 09788968177
