---
title: The AI tab
audience: all
updated: 05/12/2026
---

The AI tab has sub-tabs. Everyone with access sees **Chat**, described here. **Training data** and **Setup** appear only for people the facility has given those pages, and have help pages of their own.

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

### cryoSPARC from the chat {#cryosparc}
With **Use cryoEM skills** on, the AI can work in cryoSPARC for you, always with your own rights:
- **Read:** your projects, workspaces and jobs, and a job's results: particles, resolution, FSC, B-factor, 2D classes, local resolution.
- **Pre-process a dataset:** `/cryosparc` and the dataset name (import, motion correction, CTF, curate, denoise).
- **Pick and classify:** `/pick` (blob picker, extract, 2D classes, select 2D classes).
- **Make and refine a map:** `/refine` (ab initio, non-uniform refinement with octahedral symmetry, CTF refinement).
- **Check a map:** `/validate` (compares with the reference numbers, local resolution, the validation table and the processing paragraph of your methods).
- **Is it published?:** `/literature` (PDB, EMDB and papers, with the date of the search).

How a job starts:
1. The AI prepares **one job** as a plan. Nothing is made yet.
2. It shows you the plan and asks **Queue this in cryoSPARC?**
3. Only your click on **Yes, queue it**, as your next message and within 15 minutes, starts that plan, once. The CryoEM module checks your click again before it queues the job.
4. The next job needs the previous one to be finished: come back and ask, or ask the AI to check.

Good to know:
- Only these job types can be run, only with their own settings, in a workspace you can write to. The AI never stops, clears, deletes or moves anything.
- At most 4 jobs started by the AI can be queued or running for you at once.
- Only the person whose cryoSPARC account MFF signs in with can queue jobs; others can read.
- **2D classes:** the AI cannot see the class pictures. Look at them in cryoSPARC (the AI gives the link) and tell it the class numbers to keep. The numbers start at 0; check that they match the class cards.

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

## Your page is remembered {#remembered}
The AI tab remembers the sub-tab you were on, the open chat, a half-typed question, your filters and sort order, and open or closed sections, also after a reload or a new login.
