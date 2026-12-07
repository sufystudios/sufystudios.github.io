# sufystudios.github.io

The Sufystudios website, served with GitHub Pages at **https://sufystudios.github.io**.

Design: **Wattle & Notes** (Woodland Warm family) — cream, olive and wattle gold, with hand-drawn SVG artwork (wattle blossom and quavers in the hero, an icon per app card).

## Structure

1. **Apps** (front and centre): DroneSynth, Didgeridoo, Bahá'í Meditations — each with website and store links
2. About
3. Music — links only (YouTube, YouTube Music, Spotify); no album grid
4. Bands — Hollow Reed, EnyO, Priya
5. The label
6. Professional
7. Photos
8. Contact — social links + PayPal tip

## Files

- `index.html` — all page content
- `style.css` — design and layout
- `assets/photos/` — photos used on the page
- `design-previews/` — local design explorations, not part of the site content

## App links

| App | Website | App Store | Google Play |
| --- | --- | --- | --- |
| DroneSynth | https://sufystudios.github.io/DroneSynth-Website/ | id6804345659 | xyz.sufystudios.synthguide |
| Didgeridoo | https://sufystudios.github.io/DroneSynth-Website/didgeridoo.html | id6840491662 | xyz.sufystudios.didgsynth |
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
