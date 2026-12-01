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
Your facility can write skills: short instructions for particular tasks, for example how a buffer recipe should be written here. When your question matches a skill, the AI loads it and follows its steps; the chat shows this as "Used a tool: Load skill". Only the Qwen model uses skills; with another model loaded, the AI answers without them. Skills are written and managed by administrators and developers on Setup -> Skills.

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

## Safety
The AI only helps with MFF, the facility and its servers, structural biology and scientific writing, and politely says so for anything else. A safety check reads questions and answers and stops harmful ones. If you are struggling, the AI will point you to help: Samaritans are free on 116 123, day and night.

## Good to know
- The AI can make mistakes: check important answers.
- One answer at a time per person, and 30 questions per 10 minutes (defaults). When many people ask at once, questions wait in a queue and the page shows your place.
- When the model is being switched or a benchmark runs, a banner says so; questions wait or can be sent again afterwards.
