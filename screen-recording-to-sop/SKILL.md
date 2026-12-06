---
name: screen-recording-to-sop
description: Use when asked to turn screen recordings of staff working in business software into SOPs and training videos, with every piece of personal data on the screenshots swapped for test data and an independent check before anything is built or published.
---

# Screen recording to SOP and training video (PHI safe)

Turns a narrated screen recording into a step by step SOP (docx and Markdown) and a short voiced training video. Written for settings where the screen shows protected data: clinics, law offices, insurers, finance. The core rule: no real person's data leaves the machine where the recording is stored.

## Ground rules
- Raw recordings hold personal data. Keep them in one local folder outside any synced or shared location (cloud drive, notes vault, repository). Process them locally. Do not upload frames or recordings to cloud tools.
- Transcripts may also hold names and numbers. Treat them like the recordings until they are masked.
- Only finished output (SOP, slides, video) goes to shared places, and only after the checks below pass.
- Open questions for the staff go to a separate file (to-confirm.md), never inside the SOP.
- Keep a mistakes log next to the build scripts: where, why missed, how fixed, the rule. Read it before each new SOP and add a row for each new kind of mistake. Templates for the log and for qa.md are in `templates/` of the repository.

## Layout
- Raw: `<raw-root>/<role>/<date>/<ID>_<date time>.mp4`
- Output: `<sop-root>/<ID>-<name>/` with docx, md, mp4, `steps/`, `steps/_raw/`, `slides/`, `build/`
- Registry: `<sop-root>/index.md` with ID, title, source recording, status, related IDs.
- IDs: `<PROCESS>-<step number>` from the process map. Check the registry before naming. One recording can hold several procedures: split by the person's task list and transcript timecodes.

## Steps

1. **Audio check.** Run ffmpeg volumedetect on each recording. A max volume near -91 dB means silence: report it and stop for that file.

2. **Transcribe** locally or with a provider approved for this data, with timecodes and speaker labels.

3. **Pick frames.** One frame per action, plus one at every window or screen switch. Extract at full resolution from the working monitor.
   - Take each frame AFTER the action is finished: fields filled, the right dialog open, the result visible. Not at the timecode where the phrase starts, and never in the middle of typing.
   - If one step has two actions in different windows, take two frames.
   - If the frame shows something other than the step text, go back to the recording and find the right moment. If the recording never shows it, the step gets no screenshot and a line in to-confirm.md. A frame that shows something else is never used.
   - Crop every frame to the working window: no browser tabs, no taskbar, no neighbouring windows, no banners.

4. **Swap, never blur.** Every real person's data is replaced with test data in the same font and size. Blur hides the data but also hides what the reader needs to see, and weak blur can be read back. Keep values that carry no identity and that the step needs (amounts, service dates), unless they identify someone in combination.

   Zones to go through on EVERY frame. These are the places that are easy to miss:
   - every row of every list, not only the first two; the half visible last row; coloured remnants under a row;
   - free text fields: notes, comments, logs, also of other people;
   - a document open next to the app: replace the whole page with a test page, including names, licence numbers, organisation, address, signature, body text;
   - mail client: message list (senders, subjects), preview pane, To and Cc, autocomplete suggestions, avatar initials, quoted older mail, signature blocks;
   - file and attachment names, window titles, browser tab titles, windows behind dialogs;
   - the application title bar or status bar with the logged in user;
   - pop-up notifications.

   Rules for the swap:
   - **One fake set for all SOPs, never varied.** Example: main person MILLER, SAM, file 70001, DOB 1980-01-01, sam.miller@example.com, 555-0100; neighbours REED ANN 70002, COLE BEN 70003, HART EVA 70004; outside parties Jane Brook at Maple Legal, Tom Lane; staff login MARIA (Maria Stone). Use reserved ranges: example.com addresses, 555-01xx phone numbers.
   - Fake values look like real data of their kind. No placeholders such as TEST or XXX: the reader should see what belongs in that place.
   - If the recording shows different people in different steps, all become the main fake person. Neighbours come only from the set: no two with one surname, no one under two numbers.
   - Third parties (outside professionals, firms, their staff) are swapped too.
   - Replaced text matches the original font size and leaves no doubled commas, cut letters or stray plates. After every swap open the frame at full size and look for old text showing through.
   - Pop-up notifications are not blurred: cover them with the same screen area from a frame just before or after, then check there is no seam.
   - Keep the clean frame without labels in `steps/_raw/` with its timecode, so labels can be redrawn.

5. **Red numbered frames** (1a, 1b...) on what to click or type. Letters follow the order of actions in the step text, and the text refers to them: "(3b) Sort by: Invoice Date".
   - The label sits outside the frame and covers no field name or value. In forms where the caption is right above the field, put the label to the right of the field or in empty space.
   - A frame around a table column includes the column header. A frame around a checkbox group starts left of the checkboxes.
   - The final button (OK, Save, Send, Submit) always gets a frame.
   - After drawing, the builder opens EVERY final frame at full size and fixes covered captions and overlaps. Do not report the SOP as ready before this look.

6. **Two automatic scans** before the independent check:
   - OCR scan (tesseract): flag names in LAST, FIRST form, record numbers, emails, phones and dates that are not in the fake set.
   - PII scan (Microsoft Presidio or similar, run locally): emails, phones, addresses, record numbers; drop known fake values.

   Open every flagged spot at full size and swap what is real. Scans add to the human or agent check and never replace it: they miss most of what a careful reader finds. A clean scan is not proof that a frame is clean.

7. **Independent check before building.** Done by a separate agent or person that did not make the frames. Give it only the final screenshots, the step texts and this checklist. It opens EVERY frame at full size and writes one row per frame to `build/qa.md` right after viewing it: step, verdict, zones checked, findings.

   a. Any real person data left: names, numbers, emails, phones, addresses, file names, document text, rows under a patch, background windows, titles, logged in user?
   b. Does the frame show the moment the step describes?
   c. Does every number, name, recipient and typed phrase in the step text match the frame? The text is written from speech, so compare item by item. When the frame shows a different value than the speech, the text names the value on the frame first and gives the other as an option. Field and column names are written exactly as on screen. If the step states a rule the frame cannot show, say so in the step.
   d. Same person and same fake set as the other frames?
   e. Is every action framed, is the final button framed?
   f. Do labels follow the order of actions and cover nothing?
   g. Any traces of replacement? Any notification left?
   h. Is the frame cropped to the working window?

   Findings under a to d block the build. Fix, then have the changed frames re-checked by the same independent checker, not by the builder. A row without the zones checked, or a frame that was not opened, counts as NOT CHECKED, never as ok.

   Then check the text: steps in the order they are really done, no reference to something not shown, related procedures exist in the registry, same wording as other SOPs for the same action.

8. **Build the SOP** from one source file per language in `build/` (a step list: title, timecode, bullet lines). Docx, Markdown and slides are generated from it, never edited by hand. Sections: title with ID, when to use, summary, steps with screenshot and alt text, after the procedure, related procedures. Write "data on screenshots is test data" only when qa.md has no open finding under a.
   - Images are cropped to the working window, so heights differ. Never set one fixed size for all images: scale by width and keep the ratio.

9. **Video.** One slide per step (step N of M, ID, note that data is test data), text to speech for the step text. Send only test data to the speech provider, never passwords or real names. Each slide lasts exactly as long as its own audio: make one clip per slide cut to its audio length, then join. Check that video and audio lengths differ by less than 0.5 s, for each language separately. When step text changes after voicing, re-voice that step and rebuild.

10. **Publish and register.** After publishing to an intranet or portal, open the page and compare every image with the file: nothing cropped, all red frames visible. Update the registry.

## Reusing and reshooting frames
- A frame copied from another SOP keeps its old labels. Redraw them so the label prefix equals the new step number.
- Frames from older articles are not trusted. Run the scans and the independent check on them again before reuse: old frames tend to hold staff logins, real third parties and numbers behind dialogs.
- When an old frame is bad, reshoot instead of patching: find the same moment in the raw recording, apply the swap for that screen, carry the red frames over. Keep one swap script per screen of the application, so the same screen is always swapped the same way.
- Also swap on every frame: title bars of spreadsheets and dialogs, keys and numbers visible behind dialogs, branch addresses and phones of outside organisations, sender names in letters.
- A recording that shows mail threads or documents full of personal data gets no screenshots: write those steps as text and say so in the source line of the SOP.

## Editing an existing SOP
A SOP lives in several places: source, docx and md, the published page, the video. Change all of them in one go, or they drift apart.
1. Edit the source file for each language, then rebuild docx and Markdown from it.
2. Re-run steps 5 to 7 for every changed frame. Check that the label prefix on every screenshot and slide equals its step number.
3. Video: re-voice only the steps whose text changed; a change to a screenshot alone needs no new voice. Check video and audio lengths again.
4. Republish the page, keeping its address, permissions and links. Mark it as not approved until someone has read the new version.
5. Open the published page once to confirm the change is there, then add a line to the mistakes log or the qa file saying what changed and when.

## Report back
What was made and where; what was swapped; open questions; the qa.md result: frames checked, frames fixed, frames NOT CHECKED, findings left open and why. Say plainly if the video was not watched or the published page was not opened: neither counts as checked.
