# Check on a copy for an outside reader

Run this on the exact file that will be sent, after the last edit. The reader sees only the document, so nothing in it may depend on the project's own records.

## Visible text

- **Working language.** Remove version numbers of drafts and datasets, record IDs, file names and paths, status labels, gap markers and notes to the author. Describe a dataset by what it contains and who compiled it.
- **Unresolved gaps.** Deleting a marker does not close the gap. Verify the point, narrow the claim or cut it, and list what is left for the author.
- **Sources in the text.** Move source names tacked onto the end of a sentence into proper notes in the document's citation style, and check each one.
- **Private matters.** Leave out correspondence, advice received from others and discussions in meetings, unless the author wants them in. Citing a person's published work is not the same as reporting their advice.
- **Consistency with settled decisions.** Compare statements on method, ethics, interviews, scope and affiliation with the decision register. A document sent outside binds the author more than a note does.
- **Contact and affiliation details.** Use only what the author has given. Ask for the rest; do not fill it in.

## Fitting the text to its reader

Read the reader's published work before mentioning it (see "Read before characterising" in `source-verification`). Add a link only where the document's own argument already meets that work, and state what differs as well as what is shared. Do not flatter the reader, and do not change the question, cases or method to suit them without the author's decision. Tell the author separately which links were weak and left out, and what the reader is likely to ask.

## Inside the file

- Tracked changes, comments, hidden text, document properties and custom metadata.
- Pictures, charts and embedded workbooks that are stored in the file but not displayed. They survive when a file is made from an older one, and can be opened by anyone who unpacks it.
- The file name.

If the repository's `scripts/hidden_text_check.py` is available, run it on the .docx; it lists undisplayed objects as well as hidden text. Then render the file to PDF and read every page.

## Report to the author

Name the one file to send. List separately the internal files that must not be sent, what changed, what the author must still confirm, and sources still wanted.
