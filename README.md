# Shadow Lamp Maker

Design a wall shadow lamp from any silhouette. Give it a black-on-white picture and it cuts four 3D-printable panels that throw that picture onto your wall when the light is on.

![Picture in, four cut panels, shadow on the wall](docs/images/hero.png)

It runs in your browser as a single HTML file. Nothing to install, and your picture never leaves your computer.

## Try it

**[Open the tool](https://rponugo1.github.io/shadow-lamp-maker/)**, or download [`index.html`](index.html) and open it in any modern desktop browser.

1. Open the tool on a computer.
2. Drop in a silhouette, or click **Sample tree**.
3. Look around the 3D preview, then click **Download panels**.

You get a `.zip` with all four panels on one plate for Bambu Studio, plus each panel as an `.stl`. Then follow the [build guide](docs/print-and-assemble.md).

![The tool](docs/images/tool.png)

## Three ways to check the result

| 3D room | Wall | Accuracy |
|---|---|---|
| ![3D view of the lamp lit in a dark room](docs/images/room-3d.png) | ![Flat view of the shadow on the wall](docs/images/wall.png) | ![Accuracy map](docs/images/accuracy.png) |
| The lamp switched on in a dark room. Drag to look around. | The shadow straight on. Drag the picture to move it, scroll to resize. | Red is extra shadow, blue is missing shadow. |

Below the preview you can see the four panels as they'll print:

![The four cut panels](docs/images/panels.png)

## Tips for good pictures

- **Solid black on plain white** works best, at least 600 px tall.
- **Bold shapes beat fine lines.** Anything thinner than about 1 mm on the wall gets dropped.
- **Keep the main subject off-centre.** The box itself shades a small area in the middle.
- **Floating shapes** (birds, stars, a moon) are held up by thin bridges, routed through dark parts of the picture where they won't show. Print the bridges in clear PLA to hide them almost completely.

## Settings

The tool picks sensible defaults and fits your picture automatically, so most people only need steps 1 to 3.

- **Size:** the light's height from the wall, how tall the panels are, and your box's width, height and depth. Set these to match the lamp you're building.
- **Auto-tune:** tries different panel heights and keeps the sharpest result for your picture. You can undo it.
- **Advanced settings:** black cut-off, inverted or mirrored pictures, manual placement, LED glow size, room light, and printing options like bridge width and clear bridges.

## How accurate is it?

On the six [examples](examples), the simulated shadow matches the picture between **97.4% and 99.6%** (the box's own shaded area in the middle isn't counted). The [how it works](docs/how-it-works.md) page explains the ray tracing behind the panels and what limits accuracy.

## Project layout

```
index.html                  the whole tool
docs/how-it-works.md        the geometry and algorithms
docs/print-and-assemble.md  parts, print settings and assembly
examples/                   test silhouettes and their scores
```

## License

MIT, see [LICENSE](LICENSE). The polygon triangulation in `index.html` is adapted from [mapbox/earcut](https://github.com/mapbox/earcut) (ISC License, see [LICENSES/earcut-ISC.txt](LICENSES/earcut-ISC.txt)).
