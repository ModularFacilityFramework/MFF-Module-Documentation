# MX module: the Register plate for imaging tab

Module `mx` (0.1.15 and later; CrystalEye lists from 0.1.17). A person asks for crystallization plates for one of their MFF projects; staff set the plates up and give each its barcode, which ties the plate to the project for imaging. The plate–project link is kept by the CrystalEye module.

**State of this version:** tested with stand-ins for core and CrystalEye and a scratch database; not run in a real core or with the real CrystalEye. MX requires the CrystalEye module (and with it Science) to be installed, since CrystalEye accepts plate links only from MX. CrystalEye's lists of plate formats and screens are empty until a CrystalEye tool copies them from RockMaker; until then both are typed.

## Asking for plates
Core's project tabs are at the top. In a project where you have write access (not archived, not the Project template) the form asks for: plate format (from CrystalEye's list of RockMaker container types; typed while that list is empty or cannot be read), screen (from CrystalEye's list, or "Other / optimisation" with your own text; typed while the list is empty), number of plates (1 to 24) and notes. Below it are the project's requests, visible to everyone who can read the project. You can cancel your own request while it is still "Requested".

## States
Requested → Accepted → Set up (every plate has its barcode), or Cancelled, or Declined (staff give the reason; not once a plate has a barcode). Each request keeps its history: who did what, and when.

## Staff
"All requests" lists every project's requests (open ones, or all), with a filter. Staff accept or decline, give each plate its barcode (letters, digits, dots, dashes, underscores; each barcode used once), correct a barcode, and keep a staff note. CrystalEye does not check that a barcode exists in RockMaker, so check it before saving. For each barcode MX asks CrystalEye to link the plate to the project, in the name of the staff member, for the person who asked. If CrystalEye refuses (for example the plate is already linked by another request) or cannot be reached, the barcode is kept, the plate shows "not linked" with the reason, and **Retry link** tries again. Correcting a barcode removes the old link first.

## E-mails (with a notification in MFF)
New request: everyone with the staff page. Accepted, Declined (with the reason), Set up (with the barcodes), or cancelled by staff: the person who asked.

## Permissions (Setup → Preferences → Access)
- `registerplate`: see the tab, ask for plates, see the requests of projects you can read.
- `registerplate_staff`: also see and handle every request.
Calls by other modules and background calls change nothing; under "view as" nothing can be changed.

## Kept per user
Chosen project tab, view, open request, the unsent form per project, typed barcodes and decline reason, the unsaved staff note, staff filters, whether the history is open, and each table's sort.

## Tables
`mx_plate_requests`, `mx_plate_request_plates` (one row per plate with a barcode, and its link state), `mx_plate_request_events` (history), created when the module is installed or updated. CrystalEye's own table holds the links.
