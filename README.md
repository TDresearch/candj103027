# Carmina & Jayson — wedding website

A one-page wedding website: the invitation, The Day, Dress Code, Accommodation and Good to Know.
It is plain HTML with its pictures and fonts in this folder, so it runs on GitHub Pages as is. No build step.

## Put it on GitHub Pages

1. Sign in to github.com and create a new repository, for example `carmina-jayson`.
   On a free GitHub account the repository needs to be **Public** for Pages to work.
2. In the new repository choose **Add file → Upload files**. Drag in everything that is *inside* this folder
   (`index.html`, `art`, `fonts`, `.nojekyll`, `README.md`), so `index.html` sits at the top of the repository,
   not inside another folder. Click **Commit changes**.
   Your computer may hide `.nojekyll` because its name starts with a dot. The site works without it.
3. Open **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**,
   pick the branch **main** and the folder **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/carmina-jayson/`.
   The same page shows the address once it is ready.

To use your own domain (for example `carminaandjayson.com`), enter it under **Settings → Pages → Custom domain**
and follow GitHub's DNS instructions.

## Change what guests see

Near the bottom of `index.html` there is a short settings block:

```js
const CONFIG = {
  websiteLive: true,      // false = only the save-the-date part (names, date, place)
  showPreviewBar: false   // true = a small switcher at the bottom to preview both phases
};
```

Edit it on GitHub (open `index.html`, click the pencil), commit, and the live site updates in about a minute.

## What's in the folder

- `index.html` — the whole page: text, styles and the small script for the phases and the phone menu.
- `art/` — the greenery ceiling, the three disco balls and the gown lineup.
- `fonts/` — Josefin Sans, Macondo Swash Caps, Pinyon Script and Princess Sofia, all free under the
  SIL Open Font License (licence texts included).

## About The Rose Atelier

The names, the date and the section headings use The Rose Atelier, but they are drawn into `index.html` as
shapes. The font file itself is **not** in this folder. Keep it that way unless you buy PeachCreme's Webfont
licence: a public repository lets anyone download every file in it.
