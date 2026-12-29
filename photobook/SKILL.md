---
name: photobook
description: Use to plan and build personal photo books, including triaging Google Photos albums, comparing near-duplicates, planning chronological spreads, iterating on interactive HTML proofs, and building or revising a 9 × 9 inch Fujifilm hardcover with thin white borders.
---

# Family Photobook

Follow the user's latest decisions. Start at the requested stage. When resuming, inspect the latest approved proof and live draft first. Preserve manual changes and restrict a targeted edit to the requested layouts. Never carry image IDs, exclusions or page numbers from one book into another.

## 1. Intake — Collect the album and preferences

For a new book, ask this question alone and wait for the answer before asking about preferences.

> What’s the URL of your shared Google Photos album?

Skip that question if the user already provided the link. Open the link and verify that the photos are visible. If album access fails, explain the problem and ask for a working shared link before continuing.

Report the full photo count, excluding videos. Use a photo-specific total or count the entire album, including items loaded on scroll. If you can only verify a partial count or a mixed item total, label it clearly and explain the limitation.

If the album has more than 200 photos, triage down to a curated selection of 200 or fewer. Target page count for the book is total number of photos divided by 1.5, rounded up, with a maximum of 140 pages.

## 2. Analyze — Inspect the album and identify dates and locations

- Review location data of all photos and Identify clusters of photos by event, trip, or theme. Display the clusters in chronological order. Ask the user if any of these clusters should be focused on or omitted from the book.

## 3. Triage — Select photographs and propose exclusions

- Respect existing chronological order. For unsorted material, use capture time and flag ambiguous dates.
- Assign stable three-digit source numbers before cutting. Map each to the original filename, date and a stable photo identifier when available. Disambiguate repeats visually. Keep these numbers fixed through revisions.

Use the following criteria to select the strongest photos and propose exclusions. Keep the user informed of counts, stable photo numbers and reasons for cuts. Highlight close calls and carry the user's decisions into the proof.

- Aim for the number of distinct photos agreed on during Intake. Keep the story and agreed page budget ahead of the photo target.
- Compare actual images together by event. For duplicates and near-identical poses keep the best expression, focus, light, composition and print crop. Avoid photos with closed eyes.Prefer emotional value and irreplaceable moments over small technical advantages. Preserve meaningful everyday details, food, family, friends and pets.
- Keep a short sequence when each frame adds movement, a reaction or a distinct step. A jump might merit balance, launch and splash. Three nearly identical smiles usually merit one frame.
- Track required inclusions, exclusions, alternatives and weaker shots separately. Keep required weaker shots in collages. Combine other weaker photos first, cut redundant ones second, and give them a solo page only if it improves flow. Treat a cut as exclusion from the book. Preserve the source album and originals.

## 4. Preview — Present the proposed selection and exclusions in an interactive HTML proof
Present the proposed selection and exclusions with counts, stable photo numbers and brief reasons for cuts. Highlight close calls and carry the user's decisions into the proof.

- Every new iteration should be a new html page to avoid caching issues.
- There should be 3 tabs:
  - **ALL** — Show all photos grouped by event, with proposed selection and exclusions, with counts, stable photo numbers. The user can toggle between "keep" and "cut" for each photo.
  - **COMPARISON** — Show only the photos that are proposed for exclusion, with the brief reasons for cuts and if applicable, the photo that was kept in its place. The user can toggle between "keep" and "cut" for each photo.
  - **CHANGE NOTES** — Show a text box with the photo numbers to be cut and the photo numbers to be kept. The user can edit this text box to make changes to the selection. The user shold be able to copy paste this text into the chat window for the next iteration.
- Zoom: User should be able to zoom in on each photo. When zoomed in, the photo should have a green status bar with "INCLUDED" or a red status bar with "CUT", depending on it's status. if the photo was cut by the AI, the reason for the cut should be displayed. The user should be able to toggle between "keep" (green) and "cut" (red), and should be able to move to the next or previous photo by click a navigation arrow to the left or right of the photo.

## 4. Design — Generate and iterate on the interactive HTML proof

Use Google Photos with Fujifilm, 9 × 9 inch square hardcover. Choose a clean white custom design. Ideally each photo is laid out on a single page. Give the strongest photographs generous space. Avoid added text unless requested. Prefer a full-bleed family cover with faces clear of the trim, with a white bar at the bottom with the book title (default to the Year, eg: "2026"). An intentional cover repeat is fine.

- Plan for a single photo per page, with a few exceptions for collages, sequences and grids. Avoid text unless requested.
- Group photos by event, trip or theme. Keep the strongest photos on their own pages. Groups should begin on a left page and end on a right page.
- Plan page 1 alone on the right, then even left and odd right pairs, ending with the last even page alone. Check every facing pair for a shared theme, location or event. Keep linked sequences together. Let major trips start on a fresh spread and end on the right when practical.
- Correct mismatches by combining frames, removing a redundant shot, restoring a worthwhile shot or moving a standalone pet photo. Pet interludes can move freely in time. Keep event-specific pets in context. Recheck all affected spreads after pagination changes.
- Default to a large square with a **thin white border** for every single-photo interior page. Aim for about 90% page width with equal margins. Use a single portrait or landscape rectangle only when the setting or important detail would be lost in a square. Reposition the crop to protect faces, hands, feet, action, landmarks and meaningful lettering.
- If using portrait or landscape, consider stacking with another portrait or landscape on the same page.
- For two portraits side by side or two landscapes stacked, choose the **thin white border** version spanning about 90% of the page along the paired axis. Preserve orientation, order and a narrow white gap.
- For a busy event such as cottage water play, consider two 2x2 grids on both pages.
- For a sequence of three or four frames, consider a 3x1 or 4x1 grid on one page. Avoid a 2x2 grid for three frames. Avoid a 3x1 or 4x1 grid for two frames.

Create a private, versioned HTML proof with a cover, facing pages, page numbers, stable photo numbers and a keep/cut index. Use actual low-resolution thumbnails when available and label missing images clearly. Let the user navigate spreads, inspect photos and mark proposed changes to the selection. Make those changes easy to share back by photo number.

Record each page's layout, ordered source IDs and crop notes. Apply feedback to a new version, verify the changes in the rendered proof and summarize the differences. Use the latest approved proof for production.

## 5. Production — Build and verify the Fujifilm book

Check current provider constraints against the approved design before building.

1. When asked to prepare the final album, create or reuse a separate Google Photos album named “YEAR Photobook – Final”. Match original files against the latest selection by identity, including out-of-order spacers. Verify membership and counts before starting print design.
2. When authorized to build, resume the correct draft or start from the final album via Order photos, Create new photo book, Design Your Own. Verify hardcover and size. Import originals, wait for completion, then save. Use current interface labels. Never rely on old coordinates or template numbers.
3. Sort oldest first, hide used photos as helpful and verify each placement against the proof. Account for shifting thumbnails, cover reuse and moved pets. Add spreads as needed and check inherited templates. Save in batches and record the last verified spread for resuming.
4. Inspect the actual frame count, orientation, margin proportions and crop on each applicable page. Check adjacent pages after changes. Compare used photos, unused originals and deliberate repeats against the latest approved selection. Flag discrepancies without silently reversing user edits. Check for blank frames, warnings, clipped subjects and page-limit violations. Verify saved results in preview. Report exact progress, outstanding issues and a verified project link when available. Leave final review and purchase to the user unless separately authorized.
