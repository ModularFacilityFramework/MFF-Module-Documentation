---
title: The AI tab
audience: all
updated: 04/12/2026
---

The AI tab has sub-tabs. Everyone with access sees **Chat**. **Training data** and **Setup** appear only for people the facility has given those pages.

## Chat {#chat}
On the left is the list of your chats; on the right is the open chat, with the question box at the bottom.

### Asking a question {#asking}
1. Type your question in the box. **Enter** sends it; **Shift+Enter** starts a new line.
2. The answer is written as you watch. **Stop** ends it early; what was written so far is kept.
3. You can type and send a new question at any time, even while an answer is being written. **Stop and send** stops the answer and sends your new question.
4. You can leave the page or reload it while an answer is being written. The answer goes on, and the page picks it up again when you come back.

### Speaking your question {#speak}
If the facility has switched it on, press **🎤 Speak** and say your question. The text is written into the box, so you can check it before you send it.

### When the AI asks you something {#choices}
Sometimes the AI needs a choice from you, for example which dataset to use or whether to go ahead. Its question ends the answer, with clickable answers under it. Click one, or type your own answer in the box.

### Think first {#think-first}
Tick **Think first** for hard questions. The AI is slower but more careful. Its thinking is shown apart from the answer: click it to read it.

### Answer again and Edit {#answer-again}
- **Answer again** replaces the last answer with a new one.
- **Edit** changes your last question and asks again.

### Your chats {#chat-list}
- Chats are grouped by date: Today, Yesterday, Last 7 days, Older.
- **Search chats** looks in titles and text.
- **…** next to a chat lets you rename or delete it.
- Deleted chats go to **Deleted**, where you can restore them. They are removed for good after a time set by the facility (30 days unless changed).
- **New chat** starts an empty chat. **‹** hides the list; **›** shows it again.

### Attaching files {#files}
Use **Attach files**, drag files onto the question box, or paste them.
- Accepted: PDF, Word (.docx), Excel (.xlsx), PowerPoint (.pptx), text files (code, CSV, JSON and similar), PNG, JPEG and WebP images, MTZ reflection files, and mmCIF and PDB coordinate files.
- Scanned PDFs (the first 30 pages) and photos of documents are read with text recognition.
- For MTZ, mmCIF and PDB files the AI reads the space group, cell, resolution and contents.
- A very long file is read only as far as it fits; the answer says so.
- Your original file is never changed. Click it to download it.
- If the facility has switched on the file tools, the AI can change a Word or Excel file, or make a new file, and gives it to you as a download. Each change is a new file (version 2, 3, …). Check the result.
- Not supported: old .doc and .xls files. Dates inside Excel files show as day numbers.

### Skills {#skills}
Skills are written instructions for particular tasks, made by the facility. They sit just above the question box.
- **Use cryoEM skills** (and similar buttons, such as MX) makes the AI read the matching skill of that group first. Use it for cryoSPARC and other cryo-EM questions.
- The small **General ✓** chip means the general skills are always on, for example scientific writing.
- Under an answer, **Skill used: …** names the skill the AI followed. Click it to read the skill. If no skill fitted, it says so.
- Type **/** in the box to see skill shortcuts. For example `/cryosparc` followed by your dataset name starts the cryoSPARC skill.
- Skills work only with a model that can use tools. With another model loaded, the AI answers without them.

### Writing help {#writing}
Ask for materials and methods, a paper section, a grant section or a validation table. The AI gathers the facts from your facility records first, writes a full draft, and marks every fact it could not check as **[to check]**. It then lists those items so you can fill them in. References are taken only from database or literature searches, never from memory.

### Standard and Advanced level {#level}
Beside the model name you see the level. **Standard** (most people) sees only your own data, through the facility's tools. **Advanced** is for developers and administrators.

### Waiting and limits {#limits}
- One answer at a time per person, and up to 30 questions per 10 minutes (the facility can change these).
- When many people ask at once, questions wait in a queue and the page shows your place.
- When the facility is switching the AI model or testing it, a banner says so. Questions wait, or you can send them again afterwards.

### If something goes wrong {#chat-problems}
- **"The AI is not set up yet"**: the facility has not finished setting it up. Try again later.
- **A message about workspace storage**: your account has no storage for chats yet. Ask the facility.
- **A tool marked in red above the answer**: that step did not work. The answer says what it could not do. You can ask again, or ask the AI to try another way.
- **"That did not work. Try again."**: a short problem with the connection. Send the question again.
- **The answer says it reached its limit of tool uses**: it answers from what it has and says what is left. Ask it to go on.

## Training data {#training-data}
This page is for people who check images used to train and test the facility's AI. Examples: crystallisation drops with their crystal positions, loop centrings, cryo-EM atlases and squares, and beam-centring episodes. You see it only if the facility has given you the page "Training data". MFF keeps no copy of these records; every change is recorded in the facility's training-data store.

### Finding records {#training-find}
- Filter by case, status (unchecked, validated, edited, rejected), app, who marked it, and one field of what the image shows (for example sample = ABC-1).
- **Show more** loads more records. Every column can be sorted up or down.
- Click a row to open the record.

### Reading a record {#training-record}
You see the image with its marks drawn on it (points, boxes and outlines), what the image shows, the score and class, where it came from and who marked it. For an episode with several frames, use **Previous** and **Next**.

### Correcting a record {#training-correct}
1. Choose a tool: **Add point** (click on the image), **Add box** (drag), **Draw contour** (click the corners, then close on the first corner, double-click, or press Enter) or **Trace contour** (hold the button down and draw round the object).
2. **Select** picks a mark. On a selected contour: drag a corner to move it, drag a midpoint to add a corner, double-click a corner to remove it.
3. In the marks table you can change a mark's label, number or position, or remove it. You can also change the score, the class and the fields of what the image shows.
4. Press **Save as edited**, with a note if you like. The record becomes "edited".

### Deciding {#training-decide}
- **Validate as it is**: the record is right.
- **Reject**: the record must not be used. Records are never deleted; a wrong one is rejected.
- **Back to unchecked**: undo a decision.
- A note can say why. The record shows who decided and when.
- **History** lists every change: who, when and what. **Show** opens an earlier version, read-only.

### Rotations: several views of one crystal {#training-views}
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

### If something goes wrong {#training-problems}
- **Saving is refused because someone else changed the record**: another person saved it while you were working. Note your changes, undo them, and start again from the new version.
- Your filters, the open record, an unsaved correction and your verdicts are kept if you leave the page or reload it.

## Your page is remembered {#remembered}
The AI tab remembers the sub-tab you were on, the open chat, a half-typed question, your filters and sort order, and open or closed sections, also after a reload or a new login.

<!-- staff -->
## Setup (staff) {#setup}
Only people the facility has given the page "Setup" see this sub-tab. Changes apply to everyone.

- **Model**: which AI model is loaded and how it is doing. **Switch** loads another model; the AI is unavailable for everyone for a few minutes while it switches. **Who may switch the model** and **History of switches** are below.
- **Benchmark**: a set of test questions to compare models. Run it, score each answer from 1 to 5, and download the results as CSV.
- **Tools**: the tools the AI may use (web search, files, structures, cryoSPARC, publications and others). Each shows what it does and its risk (reads only, makes new files, reads your MFF data). Switch each one on or off. Also the list of MFF docs the AI can read and who may read each.
- **Tool servers**: outside tool servers and the tools each one offers. Add, switch on or off, or remove a server.
- **Identity**: the text that tells the AI who it is, what its field is and what to decline. It goes into every chat. Every save is a version; **History** shows earlier versions and can restore one. **Back to the default** returns to the text that comes with the module.
- **Skills**: write, edit, test and switch on skills. **Add** brings in a ready-made skill from the module; **Update** appears when the module has a newer text of one you already have. **History** keeps every saved version. **Groups always on** lists the skill groups offered in every chat without a button (General by default).
- **Safety**: the safety check on questions and answers, and a log of what it stopped.
- **Limits**: queue size, answers at the same time, questions per person, answer length, tool steps per answer, file sizes, storage per person, and how long deleted chats are kept. Each has a default and a range.
- **Usage**: how much the AI is used.
- **Configuration**: whether the module's settings are complete, and the models it knows. **Check again** re-reads them.
<!-- /staff -->
