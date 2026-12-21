# Ministries

Prayer resources for presenting and study.

## Contents

| Path | What it is |
|---|---|
| `index.html` | **Prayer Points scripture directory.** Every prayer point with its Bible references. Tap a reference to read the verse in a pop-up (BSB, KJV, WEB or NIV). Read all the verses for one prayer point, a whole section or the whole prayer at once, on the page or on Bible Gateway in a separate tab. Use **Arrange order** to drag prayer points into a new order (or move them with arrow buttons, even into another section, and reorder whole sections); presentation mode follows the new order. Each viewer's own arrangement is saved in their browser; the master order in `data/order.json` is what everyone sees. Includes a one-minute guided tour (add `#tour` to the address to open it straight away), full-screen presentation mode, text zoom, high contrast, an easy-read font, wider spacing and read-aloud. Open it in any browser; it needs no server. |
| `presentations/Prayer Points.pptx` | The Prayer Points PowerPoint deck: 62 prayer points in three sections. |
| `data/prayer-points.json` | The prayer points and their scripture references, by section. |
| `data/order.json` | **The master order** of sections and prayer points. Everyone who opens the page sees this order. Change it from the page (**Arrange order → Make this the master order**), or edit this file directly on the `main` branch. Points are listed by their number in the PowerPoint deck; a point moved in from another section is written like `"Bloodline curses 5"`. |
| `data/verses.json` | Verse text for every reference, in the BSB, KJV, WEB and NIV. |

## Viewing the directory online

The page is a single self-contained file, so it can be published with GitHub Pages: in the repository's **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`. It is available at `https://acgroup21.github.io/Ministries/`.

## Bible translations

- **BSB:** The Holy Bible, Berean Study Bible, BSB. Copyright © 2016, 2020 by Bible Hub. Used by permission. All rights reserved worldwide.
- **KJV:** King James Version, public domain.
- **WEB:** World English Bible, public domain.
- **NIV (1984 text):** Scripture quotations taken from The Holy Bible, New International Version® NIV®, Copyright © 1973, 1978, 1984, 2011 by Biblica, Inc.™ Used by permission. All rights reserved worldwide. Biblica allows up to 500 verses to be quoted without written permission, provided they are not a complete book and are less than 25% of the work; this page quotes 111 verses, about 19% of its text.
- **ESV** is not stored here; the page links to it on [Bible Gateway](https://www.biblegateway.com).
