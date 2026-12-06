---
name: anki-deck-factcheck
description: |
  Fact-check a large Anki deck oldest-first in fixed batches, verifying every
  reported note id against the live note before any edit. Use when asked to
  fact-check, audit, or clean up an Anki deck ("fact-check my deck",
  "デッキの事実確認をして"), especially a deck too large to check in one pass.
license: MIT
---

# Fact-check an Anki deck oldest first

A workflow for auditing a large Anki deck for factual errors without ever
editing the wrong card. It was developed while fact-checking a personal quiz
deck of more than 70,000 notes.

The two failure modes it is built around:

- **Checker reports point at the wrong note.** When sub-agents (or any
  automated pass) report candidate errors by note id, the ids are
  systematically off by one or land on an adjacent note often enough that
  applying them blindly will rewrite correct cards. Every reported id must
  be re-verified against the live note before anything is proposed or
  applied.
- **Large checking jobs truncate.** A checker handed too many notes returns
  a report that cuts off mid-way. Slices must be small enough to finish,
  and a truncated report is an incomplete batch, never a result.

## Requirements

- Anki running with the [AnkiConnect](https://ankiweb.net/shared/info/2055492159)
  add-on (default endpoint `http://127.0.0.1:8765`).
- An agent that can call AnkiConnect actions (`findNotes`, `notesInfo`,
  `updateNoteFields`, `deleteNotes`, …) directly over HTTP or through a
  helper, and can search the web to verify facts against sources.
- Optional but recommended: sub-agents for parallel checking. The workflow
  also works serially, one slice at a time.

Note ids in Anki increase with creation time, so sorting note ids ascending
gives oldest-first order.

## Setup

1. Ask which deck to check (or read it from the request). Get all note ids
   with `findNotes` (`deck:<name>`), sorted ascending.
2. Create a progress file (e.g. `PROGRESS.md` next to wherever the user
   keeps the project) recording: deck name, total note count, batch size,
   and the next batch index to work on. Update it after every batch so a
   later session resumes where the last one stopped.

## Workflow

Work oldest first in fixed batches of 1,000 notes (adjust the batch size
once, up front, if the user prefers another size), then stop and report
before the next batch.

1. **Slice.** Split the batch into slices of 125 notes. Never hand a single
   checker 250 notes or more. Give each checker the slice's notes (id,
   question, answer) and ask for candidate errors only: note id, the exact
   current text, what is wrong, and the source that shows it.
2. **Complete or rerun.** Treat a truncated checker report as incomplete:
   rerun the affected slice at a smaller size. Do not report partial
   results as a finished batch.
3. **Verify every id live.** Fetch the live note for every note id in a
   checker report before proposing or applying any change. Compare the
   fetched question and answer text with the report text; when the id
   points at a different card, re-identify the correct note from the text.
   When no live note matches the reported text, discard the fix and list
   the item as unconfirmed instead of editing the nearest note.
4. **Verify the fact.** Check each surviving candidate against a primary or
   authoritative source. Mark the item unconfirmed when no source settles
   it.
5. **Propose, split in two lists.** Present (a) confirmed errors and
   (b) items that need the user's judgement, as two separate lists, each
   item with its note id, current text, and proposed text.
6. **Apply only what the user confirms.** Wait for the user to confirm each
   item before editing, deleting, or creating any card; leave every
   unconfirmed item exactly as it is. Apply confirmed fixes one batch at a
   time, then reload each changed note and confirm the new text landed on
   the intended card. Report what changed on which note id.
7. **Propagate each confirmed fix.** Once the user confirms a fix, search
   the whole deck for every other card carrying the same fact and list
   those cards in the proposal. Propose one consistent wording for a fact
   that appears on several cards, and flag any card where that wording
   would break the question.
8. **Record and stop.** Update the progress file with the next batch
   index, report the batch result, and stop. Do not roll into the next
   batch on your own.

## Summary cards (paired lists)

Decks often contain summary cards whose front lists items and whose back
lists the matching answers in order. When a mismatch involves such a
pairing, recount the items on both sides before claiming an error: if one
side has fewer repeated items than the other, the later pairings shift,
and most apparent "wrong answers" on those cards are shift artefacts, not
errors. Report a summary-card mismatch only after a recount confirms the
pairing itself is wrong, and withdraw the claim when the recount shows the
pairing is correct.

## Creating cards

Add a new card only when the user asks for one, and propose its exact text
and placement before you create it.

## Alternatives for better results

- Check a smaller slice first when the user wants a quick sample, and
  label the result with the exact range it covers.
- If AnkiConnect is unreachable, stop and say so; do not fall back to
  editing a deck export and re-importing it, which loses note identity and
  makes live verification impossible.
