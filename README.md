# Kjøkken – kitchen dashboard app

A web app for the kitchen iPad with a clock, weather (MET), the power price (hvakosterstrommen.no) and departures from Kristian Auberts vei (Entur).
It installs from Safari with its own icon and works for a while without internet.

Address once GitHub Pages is on: **https://pascal957.github.io/kjokken/**

## Put it online (GitHub Pages)

1. Unzip `kjokken-app.zip` on your computer.
2. Open https://github.com/pascal957/kjokken and click **uploading an existing file** (or **Add file → Upload files**).
3. Open the unzipped folder, select **everything inside it** (the files plus the `icons` and `splash` folders) and drag it onto the GitHub page.
   `index.html` must end up at the top level of the repository, not inside a subfolder.
4. Click **Commit changes**.
5. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then click **Save**.
6. After 1–2 minutes the app is live at https://pascal957.github.io/kjokken/

## Install on the iPad

1. Open the address above **in Safari** (other browsers can't install it on the iPad).
2. Check that weather, price and departures load, and that the departures heading shows the right stop.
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
  - **Julepynt** (Christmas decorations): automatic (1 Dec – 6 Jan), on or off
  - **Nattdemping** (night dimming): a darker screen between the hours you choose. A tap brightens it for a minute.
  - **Prisområde** (price area): NO1–NO5
- The choices are saved on the iPad.
- The app reloads every night at 03:30, which also picks up new versions.

## Changing the fixed settings

At the top of the script in `index.html` (`CONFIG`): stop, Entur client name and weather coordinates.
You can also set them in the address, e.g. `https://pascal957.github.io/kjokken/?stop=NSR:StopPlace:12345`.

## Updating

Upload the changed files to the repository in the same way. When files other than `index.html` change, raise `VERSION` in `sw.js` (e.g. `kjokken-v2`) so the iPad drops its old copies.
