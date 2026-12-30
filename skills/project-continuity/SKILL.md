---
name: project-continuity
description: "Resume or hand over a long project across sessions or models: read and update the handover and registers, check them against the files, and write a cold-start handover."
---

# Project Continuity and Handover

The files are the project memory; the conversation is temporary. Do not rely on hidden memory or assume the next model can inspect earlier chats.

## Cold-start reading order

1. Read `HANDOVER.md` for current state and next actions.
2. Read `project-brief.md` and `project-instructions.md` for settled scope and constraints.
3. Consult the decision and correction registers before making a change that may revisit earlier work.
4. Read the relevant argument map and claim register.
5. Inspect source-ledger entries and underlying sources needed for the immediate task.
6. Read the relevant draft section, glossary entries, finding files, and active adversarial-cycle log.

If a file is missing or inaccessible, report that limitation and continue only where safe. Do not pretend to have read unseen materials.

## Check the handover against the files

A handover is a claim about the project, not proof of it. Before relying on it, confirm that every artefact it says exists (a drafted section, a completed cycle, an updated register) actually exists and contains what is claimed. Report any gap as a correction, not a silent fix.

Check that IDs cited in drafts, the argument map, and the handover resolve to live records and that no superseded record is cited as current. If the repository's `scripts/check_register_refs.py` is available, run it on the project folder.

A record must not claim more than its own text supports: a claim marked `ESTABLISHED` whose support field reads `PARTIAL`, or a section described as verified while its notes list open checks, is an inconsistency to fix.

## One authoritative home

Each substantive decision, correction, source, major claim, and adversarial objection has one canonical record. Other files refer to its stable ID. Handover summarises and points; it does not duplicate complete records. Never reuse an ID or silently erase a resolved/withdrawn record. Mark obsolete entries as superseded and preserve history when it helps explain the current position.

## Before changing files

Identify the target change, affected records, dependent claims and sections, and any authorial decision needed. Do not make a substantive authorial choice on the author's behalf. Put each choice as one numbered question, recommendation first with its reason, then the alternatives and what each would change; ask the next only after the author answers, and record the answer in the decision register. If there is enough information to proceed, do so using recorded decisions; do not re-ask questions already settled.

After a substantive change, update the relevant draft, claim/source register, argument map, glossary, decision/correction register, and handover as appropriate. Do not claim a record was updated unless it was actually changed.

## Draft versions

Follow the author's numbering if they have one. Otherwise number drafts `vMAJOR.MINOR.PATCH`:

- **MAJOR:** a new question, thesis or structure, or a stage the author declares;
- **MINOR:** added or removed content, such as a definition, a section, an argument or a new source that carries one;
- **PATCH:** corrections, citation details and polish that leave the argument as it was.

Make one version for each batch of work, not one for each small edit; edits made before the author has used the last version go into it. Do not reuse a number for different content once the author has received it. If the author asks for versions to be merged or renumbered, move the merged files to the archive, keep a table of old and new numbers in the folder and the decision register, say which file is current, and warn that a copy already downloaded under a reused number differs. Update links in the records.

Keep the text that goes out separate from the change note, the tracked copy and the source checks, and label those as internal. Before a text leaves the project, follow `references/external-copy.md` in the `manuscript-review` skill.

## Handover contents

Record project title and date; research question and current thesis; scope/method; current stage; file reading order; authoritative record paths; settled decisions by ID; important corrections and downstream status; unresolved adversarial objections; priority evidence gaps and documents wanted; most recent changes; next three actions; and any assumptions about tool/source access. Keep it short enough to be useful and precise enough for a cold start.
