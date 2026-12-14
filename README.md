# Kjøkken – kitchen dashboard app

A web app for the kitchen iPad with a clock, weather (MET), the power price (hvakosterstrommen.no) and departures (Entur) from Røa T-bane (line 2 towards Ellingsrudåsen) and Ullerntoppen.
It installs from Safari with its own icon and works for a while without internet.

Address once GitHub Pages is on: **https://pascal957.github.io/kjokken/**

## Put it online (GitHub Pages)

The files are already in this repository. To publish them:

1. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then click **Save**.
2. After 1–2 minutes the app is live at https://pascal957.github.io/kjokken/

## Install on the iPad

1. Open the address above **in Safari** (other browsers can't install it on the iPad).
2. Check that weather, price and departures load, and that the departures box shows Røa T-bane and Ullerntoppen.
3. Tap **Share** (the square with an arrow) → **Add to Home Screen** → **Add**.
4. Open the app from the new **Kjøkken** icon. It runs full-screen.
5. Settings → Display & Brightness → **Auto-Lock → Never**.
6. Lock rotation in landscape (Control Centre).
7. Optional: Settings → Accessibility → **Guided Access** keeps the iPad on the app. Start it with a triple-click on the Home button.

## Using it

- **Hold a finger on the screen** (or tap the faint ⚙︎ at the bottom right) to open **Oppsett** (setup):
  - **Oppdeling** (layout): one box, 2 columns or 3 columns
  - **Klokkestripe** (clock strip): show or hide the clock along the top
  - **Boks 1–3** (box 1–3): Klokke (clock), Vær (weather), Strøm (power price) or Avganger (departures) in each box
  - **Julepynt** (Christmas decorations): automatic (1 Dec – 6 Jan), on or off. Gives a vintage Christmas-card look
    (fir garland, burgundy and beige cards, serif type, painted weather pictures instead of emoji).
  - **Nattdemping** (night dimming): a darker screen between the hours you choose. A tap brightens it for a minute.
  - **Prisområde** (price area): NO1–NO5
- The choices are saved on the iPad.
- All boxes have the same height: just enough for the departures box (or, without it, the tallest block), centred below the clock strip.
- The weather box shows the next hours and, below them, the next 7 days (weekday, picture, high and low).
- The app reloads every night at 03:30, which also picks up new versions.

## Changing the fixed settings

At the top of the script in `index.html` (`CONFIG`): the stops (`stops`, each with an optional `line` and `towards` to show only some departures), Entur client name and weather coordinates.
You can also set them in the address, e.g. `https://pascal957.github.io/kjokken/?stop=NSR:StopPlace:12345`. A `stop` in the address shows just that one stop instead of the list.

## Updating

Commit the changed files to this repository (Claude can do it for you); GitHub Pages republishes automatically. When files other than `index.html` change, raise `VERSION` in `sw.js` (e.g. `kjokken-v2`) so the iPad drops its old copies.
