# ReHome

A prototype for AIG 2026 (theme: hoarding). ReHome helps people with hoarding difficulties let go of belongings at their own pace, alongside their caseworker, and makes sure what they let go of goes to someone who wants it.

**Live demo:** https://izcsy.github.io/rehome/

## Three pillars

| Tab | Pillar | What it shows |
|---|---|---|
| Decide | **AI sorting assistant**: AI-assisted, emotionally sensitive sorting | The resident's phone app. Photograph one item, AI identifies and categorises it, three gentle questions about use and sentimental value, then the resident chooses **Keep, Rehome or Decide later**. A floor-plan path clears as decisions are made. |
| Rehome | **Smart matching**: match possessions to new recipients | Charities and community groups post what they need. Items are matched by category, condition and distance; working items with resale value can be sold on Carousell / Shopee (70% to the owner); broken items go to repair or recycling. |
| Coordinate | **Comfortable collection**: help organisations manage collections and support | Collections board (contactless, assisted or drop-off, collector assignment, status updates and confirmation, unit numbers hidden until an hour before), plus the caseworker's household view: room clutter ratings, safe-access checks, weekly goals, mood check-ins and an impact report for funders. |
| Pitch | | The one-page pitch: problem figures, the three pillars, who pays, safeguards, SDGs 3, 10, 11, 12. |

**Also in the app** (to mention verbally): a private **Memory capsule** for things passed on, and **AI translation** into 中文, Melayu and தமிழ் with bigger text and read-aloud.

Everything is connected: decisions and collections made in Decide appear live in Rehome and Coordinate.

## How it's built

- One HTML file (`index.html`), plain HTML, CSS and JavaScript, no build step.
- Item recognition is real: [MobileNet v1](https://github.com/tensorflow/tfjs-models/tree/master/mobilenet) running in the browser with TensorFlow.js. Photos never leave the device. Model files are in `model/` (weights stored as base64 text).
- Everything else is sample data: people, households, organisations, listings and prices are made up. Demo state is saved in the browser's local storage; "Reset the demo" clears it.

## Run it locally

The recogniser needs the page served over HTTP (double-clicking `index.html` works for everything except photo recognition):

```
python -m http.server 8000
```

Then open http://localhost:8000.
