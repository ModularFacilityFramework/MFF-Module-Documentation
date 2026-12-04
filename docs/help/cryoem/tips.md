## common
- sort: Each column has two sort buttons, up and down. Your choice is remembered.

## sample
- acronym: A short name for your sample. It is the only field you must fill in.
- copies: How many identical copies of this part are in one assembly.
- kda: Size of this part in kilodaltons.
- symmetry: The point group of the assembly, if you know it. C1 means no symmetry.
- nomenclature: Worked out from the parts and copies. Type in Override to use your own words.
- leftover: Whether you take the leftover sample away or the facility stores it at -80 °C.

## proposal
- title: Only for finding your draft again. It is not printed on the form.
- pixel_size: The pixel size you would like the data collected at.
- grid: Foil, metal, mesh and hole size. UltrAuFoil grids are gold only.
- pictures: Paste with Ctrl+V, drop files or upload. PNG, JPEG or GIF, up to 8 MB, 12 per area.

## epu
- state: How far the session has come: arrived, imported, copied, in Raw data.
- dry_run: Meant to run the copy step without copying anything.

## rawdata
- place: Guessed from the folder name. Staff can correct it.
- date_check: "check" means the date in the folder name is not certain.
- movies: Files that look like movies. The kind is a guess from the name.
- state: Whether the last scan of the dataset went through.
- rescan (staff): All datasets of the folder wait until they are really scanned again.

## cryosparc_export
- gain: Choose None only if the movies are already gain-corrected.
- psize: Pixel size in ångström. Check it: all later processing depends on it.
- dose: Total dose per movie, in electrons per square ångström.
- cs: Spherical aberration of the microscope, in millimetres.
- flip: MFF sets no flip or rotation. Set them if your gain needs it.
- trial: Process only this many movies as a quick test. Empty means all.
- cutoff: Micrographs with a CTF fit resolution worse than this are left out. Empty means 7 Å.
- lane: The cluster queue the cryoSPARC jobs run on.
- sharing: For a new project only, and done after the last job has finished. Nobody is chosen for you.

## cryosparc
- shared_with: A warning sign marks people who are not in the project's group.
- size: "≥" means the count was incomplete, so the real figure is at least this.
- no_record (staff): No cryoSPARC record was seen. This does not mean the folder is safe to remove.

## temcontrol
- control: Only one person can control the microscope remotely. The operator at the microscope comes first.
- arguments: JSON in curly brackets. Leave empty for a command with no arguments.
