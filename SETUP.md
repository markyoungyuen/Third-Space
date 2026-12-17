# RIVET Third Space word cloud: setup

One file: `index.html`. No account and no backend. Phones post words to the free public relay ntfy.sh; the laptop listens.

## 1. Put it online (needed so guests' phones can open it)
- Easiest: https://app.netlify.com/drop and drag in `index.html`. You get a public https link.
- Or GitHub Pages: new repo, upload `index.html`, Settings > Pages.
- Open `index.html` in a text editor and set `PAGE_URL` in the CONFIG block to your link (no `?view=...`). The QR code uses it.

## 2. Links
- Laptop (keep private): `YOUR_LINK?view=display`
- Guests (QR on screen does this): `YOUR_LINK?view=submit`
- Fresh start on the day, hiding rehearsal words: `YOUR_LINK?view=display&since=2h` (or change `TOPIC` in CONFIG to a new random string).

## 3. Rehearse offline (no internet needed)
- Laptop: `index.html?view=display&local=1&seed=1`
- Phone view in another tab of the same browser: `index.html?view=submit&local=1`

## 4. Test the day before, on real phones
Use venue wifi or mobile data. Scan the QR, send a word, check it appears. A dot beside the word count shows the connection: green = connected, amber = reconnecting.

## During the event
- Click any word to remove it. Press R to restore all removed words (the screen says how many are hidden).
- Each phone can add 5 words. Words that no longer fit show as "+N more".
- Anyone who knows the topic name can post to it, so never share the `?view=display` link.
- Keep a few printed reflection postcards as a backup in case the wifi fails.

## Fonts
Headlines try Lorimer No 2 and body tries Trade Gothic Next LT Pro if they are installed on the laptop. Guests' phones see the embedded Archivo fallback. Putting the licensed fonts on phones needs a web-font licence.
