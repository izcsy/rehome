# ReHome

**AI-powered decluttering support for people who hoard, and the caseworkers who help them.**

ReHome helps residents let go of belongings at their own pace, matches everything they let go of to someone who asked for it, and gives social service agencies one place to coordinate collections and support.

**Open the app:** https://izcsy.github.io/rehome/

## What ReHome AI does

1. **Spot:** recognises an item from one photo, on the phone
2. **Ask:** asks gentle questions tailored to the item, and never pushes
3. **Match:** finds the charity, neighbour or collector who needs it
4. **Watch:** tells the caseworker who needs help today, and suggests the next step

## For residents · guided walkthrough

- The resident's view, step by step, inside a phone: snap a photo, ReHome AI identifies it, three gentle questions, an AI suggestion, smart matching and collection booking
- Real item photos (radio, fan, teapot, vase, clock), with auto-play for presenting

## Decide · AI sorting assistant

- **ReHome AI Vision** identifies any item from a photo, on the device, with category, material, condition and estimated value
- Questions tailored by AI to each item, about usage and sentimental value
- AI suggestions with reasons, while the resident always chooses: **Keep, Rehome or Decide later**
- A floor-plan path that clears as decisions are made
- Memory capsule and AI translation into 中文, Melayu and தமிழ், with larger text and read-aloud

## Rehome · AI smart matching

- Charities and community groups post what they need
- Items are matched in seconds by category, condition, distance and urgency, with a match score
- Resale through Carousell and Shopee with AI-written listings and price checks, 70% to the owner
- Broken items routed to repair cafés or proper recycling

## Coordinate · comfortable collection

- "Needs you today" alerts with a one-click next step (call, visit, pickup)
- Collections board: contactless, assisted or drop-off, AI route grouping, collector auto-assign, live status and confirmation
- Household view with AI risk level, AI summary, clutter rating per room, safe-access checklist, mood check-ins and AI-suggested goals
- One-click AI impact report for funders

## Under the hood

- Single-page web app: plain HTML, CSS and JavaScript, no build step
- On-device image recognition with [MobileNet](https://github.com/tensorflow/tfjs-models/tree/master/mobilenet) and TensorFlow.js; photos never leave the phone
- Runs entirely in the browser; data is stored locally on the device

Item photos from [Unsplash](https://unsplash.com) under the Unsplash License.

## Run locally

```
python -m http.server 8000
```

Then open http://localhost:8000.
