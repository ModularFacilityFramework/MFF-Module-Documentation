---
title: MX tips
audience: all
updated: 04/12/2026
---

## common
- sort: Each column has two sort buttons, up and down. Numbers inside text sort by value, and empty cells go last. MX remembers your choice.
- gone: Recorded once, but no longer there at a later scan. Gone rows are grey and hidden unless you choose to show them.
- dates: Dates are day, month, year, for example 04/12/2026 14:30.

## rawdata
- scanner: When the scanner last reported, and what it is scanning now. A last error here means staff should look.
- year: The year folder the dataset was found in.
- trip: The trip the data belongs to, such as dls.
- visit: One session at the synchrotron, in a folder named like lbNNNNN-NN. Click it to open the dataset.
- archive: The dataset is inside an archive file. It can be browsed like a folder.
- files: Number of files recorded in the dataset or folder.
- size: Total size of the files.
- series: A series is a run of diffraction images with the same prefix and run number.
- images: Number of diffraction images recorded.
- formats: The image formats found, such as CBF or HDF5.
- last_change: When a file was last written.
- last_scan: When the scanner last finished looking at it.
- state: Scanned, Incomplete (the scan stopped early), Error, or Gone.
- bag: The BAG the visit belongs to, read from the visit name.
- experiment: The experiment number, read from the visit name.
- prefix: The start of the image file names in a series.
- run: The run number of the series.
- first_last: The first and last image numbers of the series.
- kind: What sort of file it is, for example an image or a log.
- search: Type part of a file name or visit, then click Search. Sorting applies to the page you see.
- include_gone: Also find files that were removed after they were recorded.
- folder_kind: Scanned folders are read by the scanner. Excluded places are never read.
- scan_state: Not scanned yet, Scanning, Scanned, Incomplete, Error, or Not reachable.
- scan_job: The latest scan of the folder: Waiting, Running, Done, Failed or Stopped, and who asked for it.
- add_folder: Choose a folder on the MFF server. MX asks for a scan of it straight away.
- exclude: A place the scanner must never read, such as a folder inside an archive.
- rescan: Ask for a new scan of this folder. One scan per folder at a time.
- stop_scan: Stop the running scan. What it found so far is kept.
- remove: Take the folder off the list. Its records are kept and come back if it is added again.
- path: The folder on the MFF server that the scanner reads, or the place it must skip.
- added: When the folder was put on the list.
- added_by: Who put the folder on the list.
- note: A note written when the folder was added.
- dataset: The visit the file belongs to. Click it to open the dataset.
- folder: The folder the file or series is in.
- show_gone: Also list what has been removed since it was recorded.
- filter: Type part of a visit, BAG or path to narrow the list.

## registerplate
- project: Choose the project the plates are for. You need write access to it.
- format: The type of crystallisation plate, for example a 2-drop plate.
- screen: The crystallisation screen to set up. Choose Other / optimisation to describe your own.
- plates: How many plates you want, from 1 to 24.
- notes: Protein, concentration, drop ratio and any wishes for the staff.
- state: Requested, Accepted, Set up, Declined or Cancelled.
- barcodes: The barcodes given to the plates so far.
- crystaleye: Whether the plate is linked to the project in CrystalEye, so its images are filed there.
- history: Every step of the request: who did what, and when.
- barcode (staff): 1 to 64 letters, digits, dots, dashes or underscores. Saved as RockMaker spells it.
- retry_link (staff): Try again to link the plate to the project in CrystalEye.
- decline (staff): Give the reason. Only possible while no plate has a barcode.
- staff_note (staff): A note on the request. The person who asked can see it.
- request: The request number. Click it to open the request.
- asked_on: When the request was sent.
- asked_by: Who sent the request.
- last_change: When the request last changed.
- plate: The plate number within the request.
- set_up_by: Who gave the plate its barcode, and when.
- staff_filter (staff): Show open requests (Requested, Accepted) or all, and filter by project, person, barcode and more.

## page-access
- roles (staff): Tick the roles that may see the Overview tab, then save.
