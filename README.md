# ReHome

A prototype for AIG 2026 (theme: hoarding). ReHome helps people with hoarding difficulties declutter one item at a time, at their own pace, alongside their caseworker. Belongings they choose to part with are resold, donated or recycled so they don't go to waste.

**Live demo:** https://izcsy.github.io/rehome/

## What's inside

| View | Who it's for | What it shows |
|---|---|---|
| Resident app | The person being supported | Photo an item, answer three gentle questions, tag it Keep / Decide later / New home / Recycle. Floor-plan path that clears as decisions are made, collection booking (contactless, assisted, drop-off), private Memories page, mood check-in, English / 中文 / Melayu / தமிழ், bigger text, read aloud. |
| Caseworker console | Social service agencies (paying B2B customer) | Caseload with alerts, room-by-room clutter ratings, safe-access checklist, weekly goals, mood history, impact report for funders. Updates live from the resident app. |
| Thrift shop | Shoppers and households (B2C revenue) | Curated listings sold under one shop name on Carousell / Shopee (70% to the owner), paid home-clearance packages. |
| How it works | Judges | Problem figures, three pillars, who pays, safeguards, SDGs 3, 10, 11, 12. |

## How it's built

- One HTML file (`index.html`), plain HTML, CSS and JavaScript, no build step.
- Item recognition is real: [MobileNet v1](https://github.com/tensorflow/tfjs-models/tree/master/mobilenet) running in the browser with TensorFlow.js. Photos never leave the device. Model files are in `model/` (weights stored as base64 text).
- Everything else is sample data: people, households, listings and prices are made up. Demo state is saved in the browser's local storage; "Reset the demo" clears it.

## Run it locally

The recogniser needs the page served over HTTP (double-clicking `index.html` works for everything except photo recognition):

```
python -m http.server 8000
```

Then open http://localhost:8000.
