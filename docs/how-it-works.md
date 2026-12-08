# How it works

This page explains the geometry behind the tool and how it turns a flat picture into four cut panels.

## The setup

The lamp hangs flat on the wall. Looking at it from the front:

- **x** runs right, **y** runs up, **z** comes out of the wall towards you.
- The **LED** sits on the centre line, *h* mm from the wall (89 mm by default), facing the wall.
- A **box** (114 × 144 × 20 mm by default) sits against the wall around the centre. It holds the batteries and switch.
- **Four panels** stand on the box's sides, edge-on to the wall: two long ones (left and right, 150 mm) and two short ones (top and bottom, 114 mm). They are about 5 mm thick and up to 72 mm tall.

```
        wall
         |
         |   panel (height up to 72 mm)
         |  ┌──────────────┐
         |  │              │ <- light passes through the cut-outs
         |  ├──────┐       │
         |  │ box  │       │          * LED, h = 89 mm from the wall
         |  └──────┴───────┘
         |
       z = 0                          z →
```

Light leaves the LED, passes the panels and hits the wall. Where a panel still has plastic, the wall is dark.

## One equation

Take a point on a panel at height *z* above the wall and at distance *r* from the centre line. The ray from the LED through that point hits the wall at

```
R = r · h / (h − z)
```

So the bottom of a panel (z = 0) lands right next to the lamp, and the top (z = 72, h = 89) lands 89 / 17 ≈ 5.2 times farther out. Each panel paints one wedge of the wall, stretched more and more towards the top. The diagonals from the centre through the box corners split the wall into four wedges, one per panel.

Running the equation backwards gives the cut: for every point on a panel, find where its ray lands on the wall, look up the picture there, and keep plastic only if the picture is black.

## Thick panels: eight layers along the rays

A 5 mm panel is thick compared with its distance from the LED. A ray entering the inner face exits the outer face at a different height, so a straight cut through the panel's middle plane loses about 4% of the picture at the edges.

So each panel is cut as **eight thin layers** through its thickness. Each layer is traced on its own plane, and a spot in the layer keeps plastic only where **both** of its faces want shadow. Stacked, the cut walls lean along the light rays instead of running straight through.

| Approach | Typical match |
|---|---|
| Straight cut through the middle plane | 94.5% |
| Eight layers along the rays | 98.4% |
| Plus smart bridges and auto placement | about 99% |

## Floating pieces and bridges

A printed panel must be one piece. Shapes surrounded by light, such as a bird or the inside of a letter O, would fall out.

1. The tool finds every separate piece of plastic in 3D (across all eight layers) and every piece that doesn't reach the solid band at the bottom of the panel.
2. It routes a bridge from each floating piece to the main body using a shortest-path search. Paths through parts of the panel whose shadow lands in a **dark** area of the picture cost almost nothing, because there the bridge's shadow is invisible. Paths through light areas cost a lot.
3. In **smart** mode a piece is dropped instead if its bridge would add more wrong shadow than the piece is worth.
4. Specks smaller than the **drop specks under** setting and plastic thinner than the **thinnest plastic** setting are removed so the panel prints cleanly.

**Clear bridges:** tick *Print bridges in clear PLA* and bridges become a separate part of each panel in the `.3mf`. Clear PLA lets most light through, so bridges barely show. The simulation treats them as lit.

## Turning layers into a printable mesh

For each layer:

- The kept cells are outlined with marching squares, and points along straight runs are merged.
- The outlines (with holes) are triangulated with an ear-clipping triangulator adapted from mapbox/earcut.
- Side walls join the top and bottom outlines, giving one closed shell per layer. Layers overlap by 0.02 mm so the slicer fuses them.

The meshes are written as binary STL and as a 3MF (a zip written in the browser) with all four panels on one plate, outer face up.

## Fitting the picture

**Auto placement** searches picture size and position on the wall. It tries to fit as much of the picture as possible inside the panels' reach, keep the important parts out of the box's own shadow, and get the best score.

**Auto-tune** goes further. It tries different panel heights (and, if allowed under Advanced settings, LED heights and box sizes), refits the picture each time and scores **sharpness**. Sharpness counts:

- blur from the LED's size (an 8 mm straw-hat LED isn't a point; the default glow size is 5 mm),
- edges lost in the dark frame round the lamp,
- how bright each part of the wall is (brightness falls off away from the centre) against the room light.

## The score

The same simulated light map is painted onto the wall in the **3D room** view, so what you see there is the calculated shadow, not an artist's impression.

The simulation re-traces the cut panels at a finer resolution and compares the shadow with your picture, pixel by pixel. The **match** is the share of the wall area that agrees, leaving out the box's own dark rectangle, which no panel design can change. **Check accuracy** shows each mismatch: red for extra shadow, blue for missing shadow.

## How the model was checked

The ray model was tested against real, hand-designed shadow lamp panels: tracing their walls through the model reproduced the intended picture at about 98% overlap through the mid-plane and 97% through the full thickness. That's what set the LED height (89 mm) and the wall positions used as defaults.

## Limits

- **The box's shadow:** the box blocks light near the centre, giving a dark frame round the lamp.
- **LED size:** the outermost edges are the blurriest because they're farthest from the panel tops.
- **Bridges:** every opaque bridge adds a thin line of shadow. Clear bridges reduce this.
- **Switch opening:** the right panel has an opening for the switch low down, inside the box's own shadow, so it doesn't affect the picture.
