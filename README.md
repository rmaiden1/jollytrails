# Jolly Trails

Static HTML/CSS/JS recreation of [jollytrails.com](https://www.jollytrails.com) — hiking trip reports, gear reviews, and outdoor knowledge (knots, navigation, shelter).

## Contents

- **Home**, **Hikes**, **Gear**, **Knowledge** section indexes
- Individual post pages from the WordPress export
- Step-by-step photo galleries for knots and gear
- Privacy policy and site chrome matching the original brand

## Local preview

```bash
npx serve .
# or
python3 -m http.server 8080
```

## GitHub Pages

1. Repo Settings → Pages → Source: **Deploy from a branch**
2. Branch: `main` / folder: `/` (root)
3. Save — site will be at `https://rmaiden1.github.io/jollytrails/`

## Images

Place media under:

- `images/gear/` — from gear1.zip / gear2.zip
- `images/knowledge/` — from Knowledge.zip
- `images/hikes/` — from Canada.zip, China.zip, Japan.zip, etc.
- Brand logos already expected under `images/`

Without the image folders, pages still render; galleries show broken-image placeholders until media is added.
