# sufystudios.github.io

The Sufystudios website, served with GitHub Pages at **https://sufystudios.github.io**.

## Files

- `index.html` — all page content (About, Music, Bands, Label, Professional, Apps, Photos, Contact)
- `style.css` — design and layout
- `assets/photos/` — photos used on the page

## Adding photos

Put image files in `assets/photos/` using these names (jpg or png, any size):

| File | Caption on the page |
| --- | --- |
| `studio.jpg` | In the studio |
| `live.jpg` | Live |
| `band.jpg` | With the band |
| `portrait.jpg` | Portrait |
| `label.jpg` | Sufystudios HQ |
| `apps.jpg` | Building apps |

To use other names or add tiles, edit the `<figure>` blocks in the Photos section of `index.html`.
Until a file exists, its tile shows a "＋" placeholder.

## What to personalize

Search `index.html` for `TODO`:

- **About** — your bio
- **Music** — real releases (or embed a Bandcamp/Spotify player)
- **Bands** — band names, your role, genres
- **Label** — what Sufystudios does
- **Professional** — status, services, availability
- **Apps** — app names and descriptions
- **Contact** — email and social links

## Preview locally

Open `index.html` in a browser, or run:

```sh
python3 -m http.server 8000
```

and visit http://localhost:8000.

## Deploying

The site is deployed automatically: push to `main` and GitHub Pages publishes within a minute or two.

```sh
git add -A
git commit -m "Update site"
git push
```
