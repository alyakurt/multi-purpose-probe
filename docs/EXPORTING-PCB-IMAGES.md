# Exporting PCB Images from Altium Designer

The flat front/back pictures in the reference repository are CAD exports. For an accurate image of this board, export directly from `design/PCB_EE13.PcbDoc` rather than recreating the layout with an image generator.

## Recommended 3D export

1. Open `design/PCB_EE13.PcbDoc` in Altium Designer on Windows.
2. Press `3` to enter **3D Layout Mode**.
3. Open **View Configuration** with `L` and set the projection to **Orthographic**.
4. Press `0` for a straight top view. Use `Shift+Z` if you want to hide component bodies and show a clean board-only view like the reference repository.
5. Select **File → Export → PCB 3D Print**.
6. Choose PNG and a high render resolution (about 3000 px wide is suitable for a GitHub README), then save the result as `img/pcb-front.png`.
7. Reorient the board to the bottom view, export again, and save it as `img/pcb-back.png`.

Altium also supports a quick capture: while in 3D Layout Mode, press `Ctrl+C`, select the snapshot resolution, then paste the result into an image editor and save it as PNG.

## Flat fabrication-style alternative

For a layer-based image rather than a realistic 3D render, create separate PCB printouts for the top and bottom layers, preview each printout, and use **Export to Image** to save PNG files. Include the board outline, copper, solder mask, pads, holes, and the matching overlay layer.

## Add the images to the README

After exporting, replace the current PCB-layout image in `README.md` with:

```markdown
![PCB front](img/pcb-front.png)

![PCB back](img/pcb-back.png)
```

Official Altium references:

- [Controlling the 3D View](https://www.altium.com/documentation/altium-designer/pcb/3d-view)
- [Preparing Printed Data](https://www.altium.com/documentation/altium-designer/preparing-for-manufacture/output-jobs/printed-data)
