# An Edited filter (2026-12-29)

The Library filter gains Edited and Not edited beside the flags: one at a time, and a press on the one that is on turns it off. It answers "what have I still to edit".

**What counts.** The rule of the thumbnail's Edited mark (`greycard_library::version_marks`): an edit away from the frame's own start, or a snapshot. A mark or a turn is no edit. The filter is over files, so a file counts when its own edit or any version's does; Not edited is then the raws never worked on. A frame whose sidecar is not read yet is answered from its index row.

**The open frame is held.** A flag key takes its frame out of a filtered list at once. An edit must not: under Not edited, the first slider moved would close the frame being edited and open the next. So the open frame, once listed, keeps the answer it was listed by (`Views::edited_hold`, by path, since the list is renumbered under it). It goes when another frame is open (`browser::drop_edited_soon`) or when the filter is pressed anew.

**Costs.** The rule compares whole edits, so it runs only while the filter asks, and the two buttons have no counts: a count would need the answer for every frame at every rating key.

**On disk.** `Saved::edited` is written only when set. A smart collection with it is written at shape 4, which an older build leaves alone; without that it would drop the question and list every frame.
