# MX module: the Register plate for imaging tab

Module `mx` (0.1.15 and later; CrystalEye lists from 0.1.17; screen folders and the barcode check from 0.1.18, with CrystalEye 0.1.21). A person asks for crystallization plates for one of their MFF projects; staff set the plates up and give each its barcode, which ties the plate to the project for imaging. The plate–project link is kept by the CrystalEye module.

**State of this version:** tested with stand-ins for core and CrystalEye and a scratch database; not run in a real core or with the real CrystalEye. MX requires the CrystalEye module (and with it Science) to be installed, since CrystalEye accepts plate links only from MX. CrystalEye (0.1.21) reads its lists of plate formats and screens live from RockMaker through Nucleo; until that is set up on the server the lists cannot be read and both are typed, with the reason shown.

## Asking for plates
Core's project tabs are at the top. In a project where you have write access (not archived, not the Project template) the form asks for: plate format (from CrystalEye's list of RockMaker container types; typed while that list is empty or cannot be read), screen (from CrystalEye's list, or "Other / optimisation" with your own text; typed while the list is empty), number of plates (1 to 24) and notes. Screen names repeat in RockMaker, so each screen is shown with its folder, for example "JCSG+ (Qiagen)". The lists are read when the form opens; this can take a few seconds. Below it are the project's requests, visible to everyone who can read the project. You can cancel your own request while it is still "Requested".

## States
Requested → Accepted → Set up (every plate has its barcode), or Cancelled, or Declined (staff give the reason; not once a plate has a barcode). Each request keeps its history: who did what, and when.

## Staff
"All requests" lists every project's requests (open ones, or all), with a filter. Staff accept or decline, give each plate its barcode (letters, digits, dots, dashes, underscores, with at least one letter or digit; each barcode used once), correct a barcode, and keep a staff note. Before saving, MX asks CrystalEye how RockMaker spells the barcode: RockMaker ignores upper and lower case, CrystalEye's links do not, so the barcode is saved and linked as RockMaker has it (the page says so when it differs from what you typed). A barcode RockMaker does not have yet, or one that cannot be checked, is saved as typed with a note. If RockMaker has several plates whose barcodes differ only by case, type the exact one. For each barcode MX asks CrystalEye to link the plate to the project, in the name of the staff member, for the person who asked. If CrystalEye refuses (for example the plate is already linked by another request) or cannot be reached, the barcode is kept, the plate shows "not linked" with the reason, and **Retry link** tries again. Correcting a barcode removes the old link first.

## E-mails (with a notification in MFF)
New request: everyone with the staff page. Accepted, Declined (with the reason), Set up (with the barcodes), or cancelled by staff: the person who asked.

## Permissions (Setup → Preferences → Access)
- `registerplate`: see the tab, ask for plates, see the requests of projects you can read.
- `registerplate_staff`: also see and handle every request.
Calls by other modules and background calls change nothing; under "view as" nothing can be changed.

## Kept per user
Chosen project tab, view, open request, the unsent form per project, typed barcodes and decline reason, the unsaved staff note, staff filters, whether the history is open, and each table's sort.

## Tables
`mx_plate_requests` (with the screen's folder in `screen_folder`, added on update), `mx_plate_request_plates` (one row per plate with a barcode, and its link state), `mx_plate_request_events` (history), created when the module is installed or updated. CrystalEye's own table holds the links.
