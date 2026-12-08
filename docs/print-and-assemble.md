# Print and assemble

The tool makes the four panels. You print the box, the LED tube and the picture plate yourself, sized to the box set in the tool (standard: 114 × 144 × 20 mm, LED 89 mm from the wall).

## What you need

**Printed**

- The four panels (from the tool's zip)
- A box that matches the box size in the tool, with a removable picture plate on the front
- An LED tube that holds the LED on the centre line at the **light height** set in the tool

**Hardware**

- 8 mm straw-hat LED (warm white looks best)
- Clear PET strip to sleeve the LED tube (optional, spreads the glow)
- Small switch (any model, it sits inside the box)
- 2 × AA battery holder (about 58 × 33 × 15 mm)
- Thin wire, solder or crimp connectors
- 8 countersunk screws, 3 × 9 mm (two per panel)

## Print settings

| Setting | Value |
|---|---|
| Material | Opaque PLA, black or another dark colour |
| Layer height | 0.2 mm |
| Supports | None |
| Orientation | Flat, outer face up (as exported), so the countersinks print clean |
| Walls | 3 or more, so thin features are solid |
| Infill | 100% for thin parts; the default is fine for the solid band |

Light colours glow through thin plastic and soften the shadow, so use a dark, fully opaque filament.

### Clear bridges (optional)

If you ticked **Print bridges in clear PLA**, each panel in the `.3mf` has two parts: **opaque** and **clear bridges**. In Bambu Studio, assign your opaque filament to *opaque* and clear PLA to *clear bridges*. Each panel still prints as one piece.

## Assembly

1. **Wire it.** LED → switch → battery holder → back to the LED. Check the LED's polarity (the longer leg is positive).
2. **Fit the inside.** Put the battery holder and switch in the box. The switch goes in the **right side**, low down, where the right panel has an opening for it.
3. **Seat the LED.** Push the LED into its tube and fit the tube on the centre of the box so the LED faces the wall.
4. **Screw on the panels.** Each panel's solid bottom band lies against one side of the box. Drive two countersunk screws through each band into the box side. Long panels go left and right, short ones top and bottom. The right panel is the one with the switch opening.
5. **Hang it.** Mount the box flat on the wall in a dark or dim room and switch on.

## Troubleshooting

| Problem | Likely cause |
|---|---|
| The shadow is bigger or smaller than expected, or warped at the edges | The LED isn't at the light height used in the tool. Measure from the wall to the LED tip and enter it as the **Light height**, then download again. |
| The shadow is off-centre | The LED isn't on the centre line, or the panels are swapped. Check the right panel is the one with the switch opening. |
| Edges look soft | Normal for the parts farthest out. Raise **LED glow size** (Advanced settings) to preview it, or try **Auto-tune** for this picture. |
| Panel glows or the picture looks washed out | The filament is too light or translucent. Reprint in black PLA. |
| A small piece broke off a panel | In Advanced settings, raise **Thinnest plastic** or **Bridge width**, or set floating shapes to **Always bridge**. |
