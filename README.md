# Hourglass Ministries — Website Demo

A modern, white-themed static website demo for **Hourglass Ministries**, built from content and imagery on [hourglassministries.com](https://www.hourglassministries.com/).

## Pages

| Page | Description |
|------|-------------|
| `index.html` | Home — hero, about preview, meetings, publications |
| `about.html` | Welcome story & ministry history (since 1976) |
| `meetings.html` | Event types + meeting request form (demo) |
| `publications.html` | Books & recordings with links to the live store |
| `support.html` | Prayer, giving, connections + newsletter signup |

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Stack

- Static HTML / CSS / JS (no build step)
- Fonts: Fraunces + Sora (Google Fonts)
- Assets under `assets/images/` sourced from the live Wix site

## Note

Forms are front-end demos only. Product purchases and real contact flow through the live Hourglass Ministries site.
