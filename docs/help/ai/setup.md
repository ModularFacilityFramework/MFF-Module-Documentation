---
title: Setup
audience: all
updated: 05/12/2026
---

The Setup sub-tab of the AI tab is for the people who run the AI. Only people the facility has given the page "Setup" see it. Changes apply to everyone at once. The sub-tab you were on is kept if you leave the page or reload it.

## Model {#model}
Which AI model is loaded and how it is doing: what it can do, how long a conversation it accepts, memory and load.
- **Switch** loads another model. The AI is unavailable for everyone for a few minutes while it switches; a banner tells people.
- **Who may switch the model** and **History of switches** are below the switch.
- **Refresh** checks the model again.

## Benchmark {#benchmark}
A set of test questions to compare models. Run it on the loaded model, score each answer from 1 to 5, and download the results as CSV. While a benchmark runs, questions from people wait.

## Tools {#tools}
The tools the AI may use: web search, files, structures, cryoSPARC, publications and others.
- Each tool says what it does and its risk: reads only, makes new files, or reads the person's MFF data.
- Switch each tool on or off. A tool that works with MFF data always works with the asking person's own rights.
- Below: the MFF documents the AI can read, and who may read each.
- The cryoSPARC job tools (job types, plan, start, results) need the CryoEM module 0.1.100 or later. The start tool queues jobs only after the person's click.

## Tool servers {#toolservers}
Outside tool servers and the tools each one offers. Add a server, switch it on or off, choose which of its tools are used, or remove it.

## Identity {#identity}
The text that tells the AI who it is, what its field is, what to decline and the order of work. It goes into every chat, for every model.
- Edit the text and press **Save**. Every save is a new version. Your unsaved text is kept if you leave the page.
- **History** lists the saved versions: **Show** opens one read-only, **Restore** makes it the text in use again (as a new version).
- **Back to the default** returns to the text that comes with the module. The current text stays in the History.

## Skills {#skills}
Skills are short written instructions the AI follows for one kind of task.
- Write a new skill, or edit, test, switch on or off an existing one. A skill can belong to groups (for example cryoEM, MX), have a shortcut command, and say when to use it.
- **Add** brings in a ready-made skill that comes with the module. **Update** appears when the module has a newer text of a skill you already have.
- **History** keeps every saved version of a skill, and can restore one.
- **Groups always on** lists the skill groups offered in every chat without a button. "General" by default.
- Only a model that can use tools uses skills.
- Ready-made cryoSPARC skills: cryosparc-picking-2d (/pick), cryosparc-ab-initio-refine (/refine), cryosparc-validation (/validate), with the apoferritin training project's reference numbers as reference files, and structure-literature-check (/literature). Add them with **Add**; update cryosparc-standard-pipeline with **Update**.

## Safety {#safety}
The safety check on questions and answers: its settings, how many checks of each kind were made, and the questions and answers it stopped.

## Limits {#limits}
How much the AI may do: answers at the same time, queue length, questions per person, answer length, tool steps per answer, waiting times, file sizes, storage per person, and how long deleted chats are kept. Each limit shows its default and allowed range. Changed values are highlighted until you save them.

## Usage {#usage}
How much the AI is used.

## Configuration {#config}
Whether the module's settings are complete, and the models it knows. **Check again** reads them again. The settings themselves are changed by the people who install MFF.
