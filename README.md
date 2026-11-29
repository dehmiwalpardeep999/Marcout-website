# Marcout website

Static site: `index.html` + `assets/`. No build step. Works on Vercel, Hostinger, or any host.

## Replacing assets

Every file in `assets/` is a labelled placeholder. **Replace each one with your real file using the exact same name and format.** No code changes are needed.

| File(s) | What goes there | Size | Format |
|---|---|---|---|
| `brand/logo.svg` | Marcout wordmark (dark) | ~150×30 viewBox | SVG |
| `brand/favicon.svg` | Browser tab icon | square | SVG |
| `hero/hero-01 … hero-16.webp` | Client store screenshots, ad dashboards, creatives (mix dark + light) | 1280×800 | WebP |
| `projects/project-01 … 04.webp` | Case study cover image | 1600×1200 (4:3) | WebP |
| `projects/project-01 … 04-logo.svg` | Client logo, **white**, sits on the cover | any | SVG |
| `testimonial/client.webp` | Client headshot | 400×400 | WebP |
| `lab/lab-01 … lab-10.webp` | Ad creatives, reel covers, banners | 960×600 | WebP |
| `services/service-01 … 04.mp4` | Looping abstract video, one per service (Performance, Web, SEO, Social) | 1600×1200, 5–10 s, muted, < 3 MB | MP4 (H.264) |
| `services/service-01 … 04.webp` | First frame of each video (shows while loading) | 1600×1200 | WebP |
| `team/pardeep.webp`, `harsh.webp`, `akhil.webp`, `savi.webp` | Team portraits, same background/lighting | 800×1000 (4:5) | WebP |
| `team/signature.svg` | Pardeep's signature, dark on transparent | any | SVG |
| `logos/*.svg` | Client logos, single colour (dark) | ~28 px tall when shown | SVG |

### Changing names or counts
All text and file lists live in the `<script>` near the bottom of `index.html`:
- Case study names/categories: `const P=[...]`
- Team: `const TM=[...]`
- Client logos: `const BR=[...]` (`['Display name','file-name']` → `assets/logos/file-name.svg`)
- Hero / lab image count: `Array.from({length:16}…)` and `{length:10}`

### Converting images to WebP
Use squoosh.app, or with Python: `pip install pillow`, then
`python -c "from PIL import Image; Image.open('in.jpg').save('out.webp', quality=82)"`

## Deploy: Vercel
1. github.com → New repository `marcout-site` → **Upload files** → drag in `index.html` and the `assets` folder → Commit
2. vercel.com → Add New → Project → import `marcout-site` → Framework preset **Other** → Deploy
3. To change assets later, upload the new files to GitHub and Vercel redeploys automatically.

## Deploy: Hostinger
1. hPanel → Websites → marcout.com → File Manager → `public_html`
2. Back up the existing files (Compress → Download), then move them into an `old-site` folder
3. Upload `index.html` and the `assets` folder into `public_html`
4. hPanel → Performance → Cache Manager → Purge all
