# Sharp Corner Barbers

A four-chair barbershop with a mirror you can play with. Try the cut before you commit, then see how long the wait is.

**Live site:** https://vadym-rogynskyi.github.io/sharp-corner-barbers/

![Screenshot of Sharp Corner Barbers](cover.jpg)

> This is a design concept. The company, its products and its prices are fictional, and nothing here takes payment.

## What it does

- Haircut mirror with length, fade, part, beard and color
- Reference card you can show any barber, in clipper numbers
- Live queue that moves through four chairs
- Walk-in wait estimate
- Price list that adds itself up

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
