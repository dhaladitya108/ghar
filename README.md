# Ghar

A 3 bedroom Indian home on one floor, 1,760 sq ft, that you can walk through in the browser.

[![The house in the evening](evening.jpg)](https://dhaladitya108.github.io/ghar/)

**[Walk through the house](https://dhaladitya108.github.io/ghar/)**

## Videos

- [Full film](https://dhaladitya108.github.io/ghar/videos/ghar-film.mp4), 66 seconds
- [Phone version](https://dhaladitya108.github.io/ghar/videos/ghar-phone.mp4), 29 seconds, tall
- [Short one](https://dhaladitya108.github.io/ghar/videos/ghar-short.mp4), 14 seconds

## Layout

44 x 40 ft, walls included. It is a design idea, not a building plan.

![Layout](layout.png)

## Tech stack

Built in Blender with Python, lit with baked light, shown in the browser with three.js, and hosted on GitHub Pages.

| Part | Made with |
| --- | --- |
| House and furniture | [Blender](https://www.blender.org), run by Python scripts |
| Ready-made furniture, plants and materials | [Poly Haven](https://polyhaven.com) (CC0) |
| Light | Blender Cycles, worked out once and saved into the model ("baked") |
| 3D in the browser | [three.js](https://threejs.org) |
| Walking, buttons and floor plan | JavaScript, HTML and CSS, with A* to find the way around walls |
| Packing the code | [esbuild](https://esbuild.github.io) |
| Films | the same three.js house drawn frame by frame in Chrome, joined with [FFmpeg](https://ffmpeg.org) |
| Music | Python, note by note |
| Tests | [Puppeteer](https://pptr.dev) |
| Hosting | GitHub Pages |

Furniture and materials: see [CREDITS.md](CREDITS.md).
