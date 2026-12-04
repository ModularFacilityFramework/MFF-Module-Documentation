---
title: Training data
audience: all
updated: 04/12/2026
---

The Training data sub-tab of the AI tab is for people who check images used to train and test the facility's AI. Examples: crystallisation drops with their crystal positions, loop centrings, cryo-EM atlases and squares, and beam-centring episodes. You see it only if the facility has given you the page "Training data". MFF keeps no copy of these records; every change is recorded in the facility's training-data store.

## Finding records {#training-find}
- Filter by case, status (unchecked, validated, edited, rejected), app, who marked it, and one field of what the image shows (for example sample = ABC-1).
- **Show more** loads more records. Every column can be sorted up or down.
- Click a row to open the record.

## Reading a record {#training-record}
You see the image with its marks drawn on it (points, boxes and outlines), what the image shows, the score and class, where it came from and who marked it. For an episode with several frames, use **Previous** and **Next**.

## Correcting a record {#training-correct}
1. Choose a tool: **Add point** (click on the image), **Add box** (drag), **Draw contour** (click the corners, then close on the first corner, double-click, or press Enter) or **Trace contour** (hold the button down and draw round the object).
2. **Select** picks a mark. On a selected contour: drag a corner to move it, drag a midpoint to add a corner, double-click a corner to remove it.
3. In the marks table you can change a mark's label, number or position, or remove it. You can also change the score, the class and the fields of what the image shows.
4. Press **Save as edited**, with a note if you like. The record becomes "edited".

## Deciding {#training-decide}
- **Validate as it is**: the record is right.
- **Reject**: the record must not be used. Records are never deleted; a wrong one is rejected.
- **Back to unchecked**: undo a decision.
- A note can say why. The record shows who decided and when.
- **History** lists every change: who, when and what. **Show** opens an earlier version, read-only.

## Rotations: several views of one crystal {#training-views}
Some records hold many images of one crystal as it turns (for example a 360° rotation). They are checked view by view.
- **The result** gives the crystal's volume, the overall agreement of the outlines (0 to 1), the number of views and the pixel size.
- **The score strip** has one bar per view. Low or odd views are flagged. Click a bar to go to that view.
- **Approve view** or **Reject view** records your verdict and moves to the next view. To fix a bad outline, redraw it on its view: the new outline replaces the old one, and the view counts as approved.
- **Approve episode** approves every view not rejected. **Reject episode** rejects the whole record. **Save view verdicts** saves your verdicts without deciding the whole record.

| Key | What it does |
|---|---|
| ← / → | previous / next view |
| A / R | approve / reject this view, then go to the next one |
| U | clear this view's verdict |
| F / N | next flagged view / next view without a verdict |
| E | redraw this view's outline |
| Esc | back to Select |
| Z | zoom 1x, 2x or 4x |
| Shift+A / Shift+R | approve / reject the whole record |
| Ctrl+S | save an edited outline |

Keys do nothing while you are typing in a field.

## If something goes wrong {#training-problems}
- **Saving is refused because someone else changed the record**: another person saved it while you were working. Note your changes, undo them, and start again from the new version.

## Your page is remembered {#remembered}
Your filters, sort order, the open record, the drawing tool, an unsaved correction and verdicts not sent yet are kept if you leave the page or reload it.
