---
title: MX tips
audience: all
updated: 04/12/2026
---

## common
- sort: Each column has two sort buttons, up and down. Numbers inside text sort by value, and empty cells go last. MX remembers your choice.
- gone: Recorded once, but no longer there at a later scan. Gone rows are grey and hidden unless you choose to show them.
- dates: Dates are day, month, year, for example 04/12/2026 14:30.

## mx
- rawdata.scanner: When the scanner last reported, and what it is scanning now. A last error here means staff should look.
- rawdata.year: The year folder the dataset was found in.
- rawdata.trip: The trip the data belongs to, such as dls.
- rawdata.visit: One session at the synchrotron, in a folder named like lbNNNNN-NN. Click it to open the dataset.
- rawdata.archive: The dataset is inside an archive file. It can be browsed like a folder.
- rawdata.files: Number of files recorded in the dataset or folder.
- rawdata.size: Total size of the files.
- rawdata.series: A series is a run of diffraction images with the same prefix and run number.
- rawdata.images: Number of diffraction images recorded.
- rawdata.formats: The image formats found, such as CBF or HDF5.
- rawdata.last_change: When a file was last written.
- rawdata.last_scan: When the scanner last finished looking at it.
- rawdata.state: Scanned, Incomplete (the scan stopped early), Error, or Gone.
- rawdata.bag: The BAG the visit belongs to, read from the visit name.
- rawdata.experiment: The experiment number, read from the visit name.
- rawdata.prefix: The start of the image file names in a series.
- rawdata.run: The run number of the series.
- rawdata.first_last: The first and last image numbers of the series.
- rawdata.kind: What sort of file it is, for example an image or a log.
- rawdata.search: Type part of a file name or visit, then click Search. Sorting applies to the page you see.
- rawdata.include_gone: Also find files that were removed after they were recorded.
- rawdata.folder_kind: Scanned folders are read by the scanner. Excluded places are never read.
- rawdata.scan_state: Not scanned yet, Scanning, Scanned, Incomplete, Error, or Not reachable.
- rawdata.scan_job: The latest scan of the folder: Waiting, Running, Done, Failed or Stopped, and who asked for it.
- rawdata.add_folder: Choose a folder on the MFF server. MX asks for a scan of it straight away.
- rawdata.exclude: A place the scanner must never read, such as a folder inside an archive.
- rawdata.rescan: Ask for a new scan of this folder. One scan per folder at a time.
- rawdata.stop_scan: Stop the running scan. What it found so far is kept.
- rawdata.remove: Take the folder off the list. Its records are kept and come back if it is added again.
- registerplate.project: Choose the project the plates are for. You need write access to it.
- registerplate.format: The type of crystallisation plate, for example a 2-drop plate.
- registerplate.screen: The crystallisation screen to set up. Choose Other / optimisation to describe your own.
- registerplate.plates: How many plates you want, from 1 to 24.
- registerplate.notes: Protein, concentration, drop ratio and any wishes for the staff.
- registerplate.state: Requested, Accepted, Set up, Declined or Cancelled.
- registerplate.barcodes: The barcodes given to the plates so far.
- registerplate.crystaleye: Whether the plate is linked to the project in CrystalEye, so its images are filed there.
- registerplate.history: Every step of the request: who did what, and when.
- registerplate.barcode (staff): 1 to 64 letters, digits, dots, dashes or underscores. Saved as RockMaker spells it.
- registerplate.retry_link (staff): Try again to link the plate to the project in CrystalEye.
- registerplate.decline (staff): Give the reason. Only possible while no plate has a barcode.
- registerplate.staff_note (staff): A note on the request. The person who asked can see it.
- pageaccess.roles (staff): Tick the roles that may see the Overview tab, then save.
