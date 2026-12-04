---
title: Plates
audience: all
updated: 04/12/2026
---

Look at the plates of the chosen project: choose on the left, read on the right.

## Choosing a plate {#choosing-a-plate}
- **Plate**: the plates of this project that you may see.
- **Latest first** puts the most recently created plate at the top. **By barcode** orders by the last four characters of the barcode.
- **Plate facts** (bottom left): barcode, name, format, owner, proteins, date created, times imaged and whether the plate is in the hotel.
- **Read again** (top right) reads the plates, scores and scoring setup again, for example just after a new imaging. The plate list is otherwise kept for a few minutes.

## Mine or All {#mine-or-all}
Normally you see only your own plates. Facility managers and administrators also have a **Plates** box to choose **Mine** or **All**. Everyone else does not see this choice.

## Inspections and scoring models {#inspections}
- **Inspections** lists each time the plate was imaged, newest first, with the day since set-up and the type (visible, UV, cross-polarised). A plate opens on its newest imaging.
- **Scoring models**: tick the models whose scores you want to use. A greyed model has no result for this plate. Manual scores count as a model.

## Plate map {#plate-map}
1. Choose the view **Plate map**.
2. Each drop is coloured from 0 to 9: pale yellow is low, dark red is high. The value is the average of the ticked models that scored the drop.
3. Drops below the threshold, and drops with no score, are not coloured.
4. Point at a drop to read its scores. Click it (or press Enter) to open it.

A dotted circle means there is no drop there. If the layout of a plate format is not known, the drops are drawn in a plain grid.

## Drop {#drop}
Step through plates, wells and drops with the arrows. For the chosen inspection you see each model's result, any manual score with who gave it and when, and the **Heat map value** used on the plate map.

## Imaging history {#history}
A table of every imaging of the chosen drop with each model's result. Click a date to choose that inspection.

## Drop information {#drop-information}
- **Wells and drops**: volumes, protein, storage temperature, date prepared and notes. Search any column; click a row to choose that drop.
- **Screen conditions**: what is in each well. Untick **Only the chosen well** to see the whole screen.

## Plate list {#plate-list}
A table of the project's plates. Search any column, sort with the arrows in the headings, and click a plate to open its map. **Best score** uses the built-in scoring setup.

## Location {#location}
Where the plate is in the imager now: robot, hotel, slot and whether it is detected there.

## If something goes wrong {#problems}
- **Choose a project to see its plates.** Pick a project at the top.
- **None of your plates are in ... yet** or **No plates yet in ...**: no plate you may see is linked to this project. Ask facility staff to link it.
- **No RockMaker user matches you**: MFF has found no RockMaker user for you. Ask an administrator to set your RockMaker user.
- **Plate ... is linked to this project** but its details cannot be shown: RockMaker does not list it among your plates, or RockMaker cannot be read just now.
- **RockMaker could not be read**: try **Read again** a little later. If it continues, tell facility staff.
- **This plate has not been imaged**: there is nothing to score or show yet.
- **No score from the ticked models for this inspection**: scoring can lag behind imaging. Tick more models or try again later.

<!-- staff -->
## For staff {#for-staff}
In the Project template, people see only the plates they linked themselves, unless they own that project or are an administrator.
<!-- /staff -->
