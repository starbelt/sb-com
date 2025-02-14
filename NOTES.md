# Notes for KiCad

* Install the correct version

```bash
sudo add-apt-repository ppa:kicad/kicad-8.0-releases
sudo apt update
sudo apt install kicad
```

* Open KiCad and choose `File > New Project...`. Select the project location.
  **Un-check "Create a new directory for the project,"** and type the project
  name (here: `sb-com`). If asked for confirmation, choose "Yes" to continue.

* Launch the Schematic Editor. Accept "Copy default global symbol library table
  (recommended)" if prompted. Choose `File > Page Settings...`, select
  "Size: USLetter 8.5x11in", and press "OK." Save the schematic.

* Next, open the Symbol Editor by choosing `Tools > Symbol Editor` from the
  Schematic Editor.

* Using the Symbol Editor, choose `File > New Library...` and choose the
  "Project" scope when prompted. Enter the project name (here: `sb-com`).

* Import the `.kicad_sym` files from the `components/` directory. New symbols
  can be obtained from `componentsearchengine.com` (free account required).
  Select `File > Import > Symbol...` and save in the project library.

* Open the Footprint Editor. Accept "Copy default global footprint library table
  (recommended)" if prompted. Choose `File > New Library...` and choose the
  "Project" scope when prompted. Enter the project name (here: `sb-com`).

* Import the `.kicad_mod` files from the `footprints/` directory. New footprints
  can be obtained from `componentsearchengine.com`. Select
  `File > Import > Footprint...` and save in the project library.

* For each footprint, associate the corresponding `.stp` 3D model file from the
  `3d-models/` directory. Choose `File > Footprint Properties...` and specify
  the path to the 3D model file under the 3D Models tab.

* Lay out the schematic in the Schematic Editor. Set the label values.

* From the Schematic Editor, select `Tools > Annotate Schematic...` and choose
  "Use the entire schematic;" "Keep existing annotations;" "Sort components by X
  position;" and "Use first free number after 0."

* Also from the Schematic Editor, choose `Tools > Assign Footprints...` and set
  the footprints.

* Specify footprints that cannot be set automatically.

* Open the PCB Editor and choose `File > Page Settings...` to select "Size:
  USLetter 8.5x11in"

* Choose `File > Board Setup...` and under "Board Stackup > Physical Stackup,"
  choose Copper layers: 4. Enter the layer information from the fabrication
  company.
  * F.Silkscreen: Color "White"
  * F.Paste: No editable settings
  * F.Mask: Thickness "0.0152 mm"; Color "Purple"
  * F.Cu: Thickness "0.0432 mm"
  * Dielectric 1: Type "PrePreg"; Material "FR408-HR"; Thickness "0.1999 mm"; Color "FR4 natural"
  * In1.Cu: Thickness "0.0175 mm"
  * Dielectric 2: Type "Core"; Material "FR408-HR"; Thickness "0.9906 mm"; Color "FR4 natural"
  * In2.Cu: Thickness "0.0175 mm"
  * Dielectric 3: Type "PrePreg"; Material "FR408-HR"; Thickness "0.1999 mm"; Color "FR4 natural"
  * B.Cu: Thickness "0.0432 mm"
  * B.Mask: Thickness "0.0152 mm"; Color "Purple"
  * B.Paste: No editable settings
  * B.Silkscreen: Color "White"

* Under "Board Stackup > Board Editor Layers," enable F.Paste, F.Silkscreen,
  F.Mask, F.Cu, In1.Cu, In2.Cu, B.Cu, B.Mask, B.Silkscreen, and B.Paste. All
  other layers may be disabled. All four planes are mixed.

* Under "Design Rules > Constraints," set the Silkscreen Minimum text height to
  0.5 mm. Select "OK" to accept the updated Board Setup settings.

* Add the PCB outline with graphic lines.

**Graphic Lines for PCB Edge**

Create the following in the Edge.Cuts layer:
* Start: (122.54, 80); End: (160.46, 80)
* Start: (122.54,123); End: (160.46,123)
* Start: (120, 82.54); End: (120,120.46)
* Start: (163, 82.54); End: (163,120.46)

Arcs:
* Start: (120.00, 82.54); End: (122.54, 80.00); Arc angle: 90 degrees
* Start: (160.46, 80.00); End: (163.00, 82.54)
* Start: (122.54,123.00); End: (120.00,120.46)
* Start: (163.00,120.46); End: (160.46,123.00)

* From the PCB Editor, choose `Tools > Update PCB from Schematic` and choose
  Update PCB.

* Place the components, vias, and tracks.
  * Mounting Holes: (141.5, 101.5)
  * Top GPIO Header: (141.5, 82.45)
  * Bot GPIO Header: (141.5, 120.55)
  * 4 TL GPIO Header: (122.45, 88.8); 90 degrees
  * 3 TR GPIO Header: (160.55, 88.8); 90 degrees
  * 2 BL GPIO Header: (122.45, 114.2); -90 degrees
  * 1 BR GPIO Header: (160.55, 114.2); -90 degrees

## Generating Gerbers

* Ensure that fill zones have been redrawn by running the Design Rules Checker
* Choose File > Plot... from the PCB Editor
  * Output directory: ../gerbers/
  * Included Layers: F.Cu, In1.Cu, In2.Cu, B.Cu, F.Paste, B.Paste, F.Silkscreen,
    B.Silkscreen, F.Mask, B.Mask, Edge.Cuts
  * General Options: Plot footprint values, Plot footprint reference
    designators, Plot footprint text, Check zone fills before plotting, Tent
    vias
  * Gerber Options: Use extended X2 format, Include netlist attributes
* Choose "Plot"
* Choose "Generate Drill Files..."
  * Output folder: ../gerbers/
  * Drill File Format: Excellon, PTH and NPTH in single file, Oval Holes Drill
    Mode: Use alternate drill mode
  * Map File Format: Gerber X2
  * Dill Origin: Absolute
  * Drill Units: Millimeters
  * Zeros Format: Decimal format (recommended)
* Choose "Generate Drill File"
