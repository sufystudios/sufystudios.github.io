# sufystudios.github.io

The Sufystudios website, served with GitHub Pages at **https://sufystudios.github.io**.

Design: **Liner Notes** (hub h2) — a record sleeve in cream with a dark notes panel. The apps are the "tracks": Side A (instruments), Side B (devotional), Bonus (music). Fonts: DM Serif Display for headings, IBM Plex Mono for everything else, both self-hosted in `fonts/`.

## Structure

1. Studio strip (the shared top bar on every Sufy site)
2. **Hero**: the sleeve (name and intro) and the notes panel. The notes are the site index; each app track opens to show its links.
3. **Apps**: DroneSynth, ModeScope (App Store and Google Play badges), Didgeridoo, Bahá'í Meditations, Mashriq
4. Now playing: three newest videos, lite YouTube embeds (thumbnail first; YouTube loads on click)
5. About
6. Music — links only (YouTube, YouTube Music, Spotify); no album grid
7. Bands — Hollow Reed, EnyO, Priya
8. The label
9. Professional
10. Photos and the PayPal tip
11. Contact — social links
12. Footer (shared support line and privacy links)

## Files

- `index.html` — all page content
- `style.css` — design and layout (`@font-face` for the fonts in `fonts/`)
- `fonts/` — self-hosted woff2 (DM Serif Display, IBM Plex Mono)
- `assets/photos/` — photos used on the page
- `assets/badges/` — App Store and Google Play badges
- `assets/videos/` — YouTube thumbnails for the Now playing strip
- `design-previews/` — local design explorations, not part of the site content

## App links

| App | Website | App Store | Google Play |
| --- | --- | --- | --- |
| DroneSynth | https://sufystudios.github.io/DroneSynth-Website/ | id6804345659 | xyz.sufystudios.synthguide |
| Didgeridoo | https://sufystudios.github.io/DroneSynth-Website/didgeridoo.html | id6840491662 | xyz.sufystudios.didgsynth |
| ModeScope | https://sufystudios.github.io/DroneSynth-Website/modescope.html | id6846103333 | xyz.sufystudios.modescope |
| Bahá'í Meditations | https://sufystudios.github.io/bahai-apps/meditations/ | — | — |

## Photo

`assets/photos/flute.jpg` — Frederick playing concert flute, shown in the Photos section.
To change it, replace that file (or edit the `<figure>` in the Photos section of `index.html`).

## Preview locally

Open `index.html` in a browser, or run:

```sh
python3 -m http.server 8000
```

and visit http://localhost:8000.

## Deploying

The site deploys automatically: push to `main` and GitHub Pages publishes within a minute or two.

```sh
git add -A
git commit -m "Update site"
git push
```
