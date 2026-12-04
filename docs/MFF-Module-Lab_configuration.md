# Lab module: configuration

Set in core's `App_backend/.env`, then restart the backend. Each value is an absolute folder path.

| Key | What it is |
|---|---|
| `MODULE_LAB_FILES_PATH` | Folder where Lab keeps the manual and SOP files attached to equipment. Keep it outside any code checkout, and back it up. |
| `MODULE_LAB_CLOUD_FILES_PATH` | Folder that "Cloud browse" lists and copies from (PDF, Word, text, JPG and PNG files). |

Folder permissions, and who can see the files: see the internal notes.

Without these keys, Equipment still works; file actions say the folder has not been set up.

- The database holds only the bare file name (`lab_equipment.manual_file_path`, `sop_file_path`). Files copied over from the old app go directly into the `MODULE_LAB_FILES_PATH` folder, with the same names.
- Uploads are up to 50 MB; a proxy in front of the app must allow that.
- The chemical lookups need outgoing https from the backend to PubChem, the search page and the supplier sites.
