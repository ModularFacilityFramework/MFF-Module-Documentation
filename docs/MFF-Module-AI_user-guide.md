# AI module: user guide

The AI tab is a chat with the AI model that runs on the facility's own GPU server. The AI runs on the facility's own servers, and your chats stay in your own storage. Only when the facility has switched on web search do the words the AI searches for go to public search engines, and pages it reads are fetched from public sites. When tools from public databases are used (PDBe, RCSB, PubMed, Europe PMC, BioMCP), the values asked for (for example a PDB id, a gene name, or a person's name when you ask for their PDB entries or publications) go to those services.

The AI works at one of two levels, shown beside the model name: Standard (everyone), where it only sees your own data through service tools, and Advanced (developers and administrators), which also has direct database and server tools.

## Before you start
- You need access to the AI module, and "workspace storage" ticked on your account (Users & Groups). Without it the page says so: your conversations are kept in your own server storage.
- Administrators cannot read your chats through MFF: titles, texts and files are only in your own storage, not in the database.

## Chatting
- If the facility has switched it on, press 🎤 Speak to say your question: the text appears in the box for you to check before sending.
- The AI knows today's date and time. If the facility has switched it on, it can also search the web and read public web pages; it then names the pages it used. Only what the AI searches or asks for leaves the facility: search words, web page addresses, and values such as a PDB id, a gene name or a person's name (when you ask for someone's PDB entries or publications) sent to public databases (PDBe, RCSB, PubMed, Europe PMC, BioMCP).
- **Enter** sends, **Shift+Enter** makes a new line. **Stop** ends an answer; what was written so far is kept.
- **Think first** (Qwen): slower, better for hard questions. The thinking is shown separately; click it to read it.
- Qwen accepts conversations of up to 262,144 tokens (about 196,000 words). Administrators can load Qwen in a smaller FP8 form; it answers almost twice as fast, and more long conversations fit at the same time.
- You can leave or reload while an answer is being written: it goes on, and the page picks it up again.
- **Answer again** replaces the last answer. **Edit** changes your last question and asks again.
- Chats are listed by date, with search in titles and text. **…** next to a chat renames or deletes it. Deleted chats can be restored from "Deleted" until they are removed for good (30 days unless changed on Setup).

## Files
- Scanned PDFs (the first 30 pages) and photos of documents are read with OCR, so the AI can answer from them.
- You can attach MTZ, mmCIF and PDB files: the AI reads their space group, cell, resolution and contents. If the facility has switched it on, the AI can also run Python to calculate or make charts, which appear in the chat.
- Attach, drag in or paste: PDF, Word (.docx), Excel (.xlsx), PowerPoint (.pptx), text files (code, CSV, JSON, ...), PNG, JPEG or WebP images, and MTZ reflection files, and mmCIF and PDB coordinate files (as text). The original is kept unchanged; click it to download it.
- A long file is read only as far as it fits; the answer says so. If the tool "Read attached file" is installed, the AI can search the rest.
- Not supported: old .doc/.xls files, dates in Excel (they show as day numbers). If the tools are installed, the AI can change an attached Word or Excel file, or make a new file, and gives it to you as a download. The original is never changed: each edit is a new file (version 2, 3, ...). Check the result: a tool that did not work is marked in red above the answer. Formulas are recalculated when the file is opened in Excel; formulas that reach outside the file are refused.

## Skills
Your facility writes skills: short instructions for particular tasks. Under the question box:
- "Use cryoEM skills" (and similar buttons) makes the AI use that group's skills first, for example for cryoSPARC questions. The answer says which skill it used, or that none matched.
- A small "General ✓" chip means the general skills (scientific writing, and for developers the database) are always available.
- Type "/" to see skill shortcuts, for example "/cryosparc Example_ABC_010126".

Skills are written by administrators and developers on Setup -> Skills. Only a model that can use tools (Qwen) uses skills; with another model loaded, the AI answers without them.

## Training data
Module `ai` 0.1.44.

Images marked by people and instruments are kept by Nucleo for training and testing the AI. Examples: CrystalEye drops with a score and crystal positions, loop centrings, cryo-EM atlases and squares, and TEM beam-centring episodes. On this page you check them. MFF keeps no copy; every change is recorded by Nucleo.
- Who sees it: people with access to the page "Training data" (set by an administrator in core's page access).
- Browse:
  - filter by case, status (unchecked, validated, edited, rejected), app, who marked it, and one field of what the image is of (for example sample = ABC-1);
  - "Show more" loads the next records;
  - every column can be sorted up or down.
- Open a record: click its row. You see:
  - the image with its marks drawn on it: points, boxes and outlines;
  - for an episode (several frames), Previous and Next, and the list of its steps;
  - what the image is of, the score and class, where it came from, and who marked it.
- Correct it:
  - choose "Add point" and click on the image, or "Add box" and drag;
  - "Select" picks a mark;
  - the label of new marks comes from the case's list;
  - in the marks table you can change a label, number or position, or remove a mark;
  - change the score, class or the fields of what the image is of;
  - then "Save as edited", optionally with a note. The record becomes "edited".
- Decide: "Validate as it is" (correct as it is), "Reject" (must not be used), or "Back to unchecked". A note can say why. The record shows who decided and when.
- Records are never deleted; a wrong one is rejected.
- History: every change, with who, when and what. "Show" opens an earlier version read-only, with its marks.
- If someone else changed the record while you were editing, saving is refused and the page says so. Undo your changes, or note them and start again.
- The page remembers your filters, the open record, an unsaved correction, the drawing tool and the sort, also after a reload.

From module 0.1.49. Contours work with any Nucleo training store; multi-view episodes (verdicts per view, the `crystal_volume` case) need Nucleo 0.20.0.

### Contours
On any image, the tools "Draw contour" and "Trace contour" add an outline.
- Draw contour: click the corners, then close on the first corner, with a double-click or with Enter. Backspace takes the last corner back; Escape cancels.
- Trace contour: hold the button down and draw round the object.
- Select a contour to edit it: drag a corner to move it, drag a midpoint to add a corner, double-click a corner to remove it.

### Multi-view episodes (rotations)
A record with two or more images, each with a goniometer angle (`meta.angle_deg`), is reviewed view by view. Example: the `crystal_volume` case, sent by an instrument agent for a crystal's 360° rotation.
- **The result:** volume in µm³, the overall agreement of the outlines (0 to 1), the number of views, the pixel size, the rotation axis and the image centre.
- **The score strip:** one bar per view showing its agreement. Views named as outliers, or below 0.8, are flagged. Click a bar to go to that view.
- **The views table:** angle, agreement, flag, verdict and where each outline came from.
- **Per view:** "Approve view" or "Reject view" records a verdict and goes to the next view. A bad outline is redrawn on its view: the new outline replaces the old one, and the view counts as approved.
- **The whole episode:**
  - "Approve episode" approves every view that is not rejected;
  - "Reject episode" rejects the episode and keeps the verdicts given;
  - "Save view verdicts" sends the verdicts without approving or rejecting the episode;
  - "Back to unchecked" also clears the verdicts.
- **Saving:** verdicts not sent yet are kept over a reload. Everything is saved in Nucleo's training store as edits and validations, in the name of the person logged in.

| Key | What it does |
|---|---|
| ← / → | previous / next view |
| A / R | approve / reject this view, then go to the next one |
| U | clear this view's verdict |
| F / N | next flagged view / next view without a verdict |
| E | redraw this view's outline |
| Esc | back to Select |
| Z | zoom 1x, 2x or 4x on the outline |
| Shift+A / Shift+R | approve / reject the episode |
| Ctrl+S | save an edited outline |

Keys do nothing while you are typing in a field.

## Safety
The AI only helps with MFF, the facility and its servers, structural biology and scientific writing, and politely says so for anything else. A safety check reads questions and answers and stops harmful ones. If you are struggling, the AI will point you to help: Samaritans are free on 116 123, day and night.

## Good to know
- The AI can make mistakes: check important answers.
- One answer at a time per person, and 30 questions per 10 minutes (defaults). When many people ask at once, questions wait in a queue and the page shows your place.
- When the model is being switched or a benchmark runs, a banner says so; questions wait or can be sent again afterwards.
