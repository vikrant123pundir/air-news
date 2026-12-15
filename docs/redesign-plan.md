# Redesign plan: V67 → V68

Agreed in chat on 13–14 Dec 2026. **Built as V68 in `index.html` on 14 Dec 2026** after the mockup review (mockup choices: 3 chips, labels above the bar). Section 10 lists the decisions made while building.

## 0. Rollback

- V67 is kept as `versions/index-v67.html`, a copy of the page, also live on GitHub Pages at `/versions/index-v67.html`.
- The last commit before the redesign is `1f5210a`. (A `v67` tag could not be pushed from the Claude session; it can be added on GitHub under Releases if wanted.)
- To go back: copy `versions/index-v67.html` over `index.html` and push, or `git checkout 1f5210a -- index.html`.

## 1. Speed model

- The value you set is **gross WPM**: the average over the whole 180-minute exam, pauses included.
- The tool dictates at **active WPM** = gross × 180 ÷ (180 − pause).
  - Example: gross 19.0, pause 30 → active 22.8.
- Exam length fixed at 180 minutes.
- Word effort default **6.5** (toggle 6 / 6.5 in Settings).
- Gross range **19 to 25**, step **0.5**. Start value **19.0**.
  - Derived from the 13 Dec session: 25 WPM at effort 6 → 23.08 at 6.5 → 19.23 gross → rounded down to 19.0.
  - On first load after the update, the saved `lpd_wpm` (active, at the saved effort) is converted the same way: to effort 6.5, then to gross, then rounded down to the nearest 0.5.
- Fix: the session start reads WPM with `parseInt` (line 836). Change to `parseFloat`, or 0.5 steps are cut off.

## 2. Button row (`.btns`)

| Item | Behaviour |
|---|---|
| Play / Pause | One toggle replaces Start and Pause. No outline in any state. Idle: green ▶ (first start). Running: yellow ❚❚. Paused: yellow ▶ (resume mid-session). The icon always shows the action a click will do. Same as the Space key. |
| Stop | New stop icon (square): red while a session is running or paused, dim when idle. Resets to phrase 1, so restart = Stop then Play (Escape then Space). |
| WPM readout | Shows gross. Click toggles `19.0` ↔ `19.0 / 22.8` (gross / active). Mouse wheel over the readout only: ±0.5. Wheel locked while dictation runs. Readout flashes briefly at 19 and 25. |
| M · E · I | Slot buttons in the Slot order set in Settings. Mouse wheel over them cycles the viewed slot (same as left click). See section 3. |
| Zen | Hides or shows the phrase list (see Zen below). |
| Mic | Opens the voices popup (Studio, Male, Female rows, as in the old Voices card). |
| Gear | Settings. |

Spacing: all buttons evenly spaced (8px), no extra gaps between groups.

Removed from the page:

- Top card row (`.controls`: Voices, WPM, Word Effort cards) and the WPM slider.
- Copy, paste, trash buttons (shortcuts used instead; pasting replaces old text anyway).
- Navigation cluster: news back/forward, prev/repeat/next phrase. Keys cover them: `↑` `↓` news, `←` `R` `→` phrase.
- News icon and the whole news panel, including the six category tabs, Latest/Previous chips, reload button and its prompt-sync dot.
- View icon and the raw-text view. The hidden text box that stores a paste stays in the code.

### Zen

- Zen button in the button row (before the mic). Its only job: hide or show the phrase list.
- Hidden, not removed: `visibility: hidden` (as the old Hide List, line 114), so the list keeps its space and the phrase panel never moves.
- Zen state is remembered across sessions.
- Purpose: build the habit of watching the phrase panel, not the list. Progress row and buttons always stay visible.
- Removed as redundant: the Settings "Hide List" toggle. No new Settings row; the Layout row stays plain reordering (no eye toggles).

## 3. Slots: Morning, Evening, International

- Three slots, stored separately.
- **Left click** on M, E or I: view that slot's phrases.
- **Right click** on the button, or **Ctrl+C** while viewing the slot: fetch the latest source fresh and copy it with its prompt.
  - Ctrl+C does this only when no text is selected and the cursor is not in a text box; otherwise normal copy.
  - Fresh means: skip the tool's day cache (`loadTab`, line 1499) and add `?t=` to the address to get past GitHub's ~5-minute file cache.
  - Sync the prompts from GitHub before copying.
  - Button shows ✓ for 1 s on success, red ✕ on failure (the old code showed the trash icon on failure).
  - Clipboard needs a recent click: if a slow fetch makes the copy fail, the first click loads the text and a second click copies it. Check timing in the mockup.
- **Ctrl+V** pastes the LLM output into the slot being viewed. Prompts unchanged, no slot marker.
- **Paste check:** compare the paste with that slot's fetched source text.
  - Warn if the paste matches another slot's source better ("this looks like Evening").
  - Warn if part of the source is missing, with coverage (e.g. "92% of the source").
  - No warning when fine; the button shows a brief ✓.
- **Button states:** dim = empty, coloured = loaded, ring = playing now, red dot = that slot's prompt failed to sync.
- **View follows playback:** on Play and whenever playback crosses into the next slot, the viewed slot switches to the playing one (list shows what is being heard). Thick ring = playing, thin outline = viewed; normally the same slot has both. Clicking or wheeling to another slot during playback is a peek: it holds until playback moves into the next slot, then the view snaps back to the playing slot. Stop clears any peek.
- News chip number counts within the playing slot (e.g. `▤ 8/15` in Evening), outlined in that slot's colour.
- **Sources (always the latest):**
  - Morning, Evening: latest bulletin from the repo's `data/` files, written by the GitHub Action.
  - International: **yesterday's full IST day** from AIR's open feed (currently `fetchCategory` asks for today from 00:00 IST, line 1446).
- **Play order:** set in Settings → **Slot order** row (drag handles, like the Layout row). Default Morning → Evening → International. **No loop.** A session ends when the text ends.

### Timing facts (for reference)

- Morning bulletin stamped 8:15 AM IST, Evening 9:00 PM IST, every day.
- GitHub Action runs at about 9:30 AM and 11:00 AM IST, 10:00 PM and 11:30 PM IST (often 10–30 min late). Practising before about 10:00 AM gives yesterday's Morning.
- The Action can also be run by hand on GitHub: Actions → Fetch AIR bulletins → Run workflow.
- International stories are posted through the day (8:15 AM to 8:15 PM on 12 Dec).

## 4. Session limit, pause split and break credit

### Pause split (Settings)

- Formula row: `Pause [10] + [20] = 30m` (Reading + Break = Pause total), each part editable, steps of 5. Reading = counted in speed and session length only; Break = earned while writing.

| Calculation | Uses | At 10 + 20 |
|---|---|---|
| Gross ↔ active WPM | Total (30) | 19.0 gross → 22.8 active |
| Session limit = 180 − total | Total (30) | 150 minutes |
| Starting break credit | none | 0:00 |
| Earn rate | Break (20) | 20 ÷ 150 × interval |
| Most credit ever available | Break (20) | 20:00 |

### Break credit

- Two clocks, never both running: **writing clock** (green, only while dictation plays) and **pause clock** (only while paused).
- Credit starts at 0 and unlocks a chunk every **interval** of writing; unused credit piles up.
- Settings: `Unlock every [10] min → 1:20 each` (interval 5 / 10 / 15 / 30; chunk = break × interval ÷ writing time).
- The last chunk arrives at the session's end, so usable credit is 20 minus one chunk (18:40 at 10 min). Accepted: the aim is to bank all credit and not pause at all.
- **Placement:** a credit chip (yellow outline) right after the green writing-time chip in the progress row, always visible. While paused, the phrase panel shows the pause countdown in large yellow digits in place of the phrase (where the eyes already are).
- Credit used up: chip turns red and the chime plays. Pausing is never blocked; overspend shows in red (e.g. `−1:20`).

### Ending at the limit

- The tool knows every phrase's time in advance. When the limit falls inside a news item:
  - in its first 25%: end at the end of the previous news item;
  - after 25%: finish the news item.
- With 5-minute bulletin stories, sessions end between about 149 and 154 minutes.
- At that point: stop or chime (see open items for where this is chosen).

### Where Play starts

- From idle or after Stop: first slot in Slot order, phrase 1.
- Click a phrase in the list to start from it; playback then continues through the following slots.
- After Pause: resumes where it stopped.

### Progress row (global)

- The bar shows the whole session across all loaded slots, in Slot order; viewing another slot does not change it.
- The bar itself is split into one segment per slot (Morning yellow, Evening blue, International green), sized by its estimated time, with a small gap where each next slot starts. Unplayed part: the slot colour dimmed; played part: the slot colour solid.
- Unlocked: the bar spans all the text; a short white line across the bar marks the limit (e.g. 150 min) when the text runs longer.
- Locked: the bar rescales so its full width is the limit; the end of the bar is the stop, so no line. A slot crossing the limit is cut at the bar's end and its label says so (e.g. `15 news · 67 of 82m`); slots wholly past the limit are not drawn.
- Label position: currently above the bar (user's pick in the mockup); below is the more common norm. Still switchable in the mockup.
- Chips, being compared (Tweaks `chipSet`):
  - **3 chips (new):** `1/16` news number in the playing slot (outlined in the slot's colour) · `27:10 / 150:00` time written over total, click to lock/unlock the limit (same width either way) · `4:00` break credit. The % chip is dropped (the bar shows it).
  - **5 chips (old, kept):** news · % · time written · credit · limit.
- Limit chip: shows the total text time of all slots (e.g. `165:00`). Left click locks it at the limit (`150:00`, white text and outline, no icon, so the chip never changes width); click again to unlock. Rounding to a news boundary (25/75) applies on top when locked.
- Rule: everything needed while writing is visible without hovering. **No tooltips anywhere** (decided 14 Dec: they distract).
- Bar is thin (8px), plain coloured segments with no text on them. Each segment's label (news count and minutes, e.g. `16 news · 83m`) sits just below the bar in small grey text, aligned to the segment's start, so the fill never touches it (labels outside the track, as in Material and Apple guidelines). Norm for segmented bars (e.g. storage bars): summary above, per-segment legend below.

## 5. Settings (gear) changes

Added:

- **Effort:** toggle 6 / 6.5, default 6.5.
- **Pause:** stepper 0–30 minutes, step 5. Internal name `examBuf`, on-screen label `pause`, own icon (the amber row already uses the timer icon; the amber-light "buffer" is a different setting).
- **Chime sound:** 3–4 tones generated with the existing audio engine (no sound files), each with a ▶ preview.
- **Chime volume:** stepper.

Kept:

- Prompt copy buttons (Categories, Bulletins) and the GitHub link.
- Prompts also sync when Settings opens, so these buttons always copy the latest.

Removed:

- Raw-text view.

## 6. Layout reordering

- Rows go from 5 (`cards, area, prog, btns, panel`) to 4 (no `cards`).
- The saved order `lpd_order` currently must have exactly 5 entries, else it resets. Convert it: keep the saved order minus `cards`.

## 7. Prompt sync points

- Page load (exists).
- Every M / E / I fetch-and-copy (new).
- Settings opens (new).
- The news-panel and Reload sync points go away with the panel.

## 8. Prompts (done)

- Commit `1f5210a`: both prompts use a 10-word heading limit; the categories prompt also asks for the output in a text block.

## 9. Settled at build time

- Stop ↔ Chime stays a Settings row (`At limit: stop / chime`), as in the mockup.
- Mic icon turns red when a speaker has no voice (the row's name shows a red `—`), as in the mockup.

## 10. Decisions made while building V68

- **Laptop only.** The phone layout is gone (phone use is shelved). `versions/index-v67.html` still has it.
- **No tooltips:** no `title` text on any control, and the hover legend on the status light is removed.
- **Limit when locked:** the time chip shows where the session will really stop after the 25/75 rounding (e.g. `152:43`), since the end of the bar is the stop. Unlocked, the white line marks that same point, and it shows only when the text runs past it.
- **Chime mode:** with the limit locked and `At limit: chime`, the chime sounds once at the stop point and dictation carries on; `stop` ends the session there. Unlocked, nothing happens at the limit.
- **Break credit** earns on the writing clock (real time while dictation plays), so jumping with the arrow keys neither earns nor loses credit. The time chip's left number is the position in the text.
- **Credit used up while paused:** chip and countdown turn red and the chime plays once per pause.
- **Paste check:** compares word pairs of the paste (headings and speaker markers removed) with each fetched source. Warns "This paste looks like Evening" when another slot's source matches clearly better; warns below 99% coverage of the slot's own source. The banner sits over the top of the list (nothing moves); a click dismisses it. No check for a slot whose source was never fetched on this device.
- **Paste during a session** is refused (the slot button shows ✕). Ctrl+Z right after a paste brings the slot's old text back.
- **Copy on right click / Ctrl+C:** the clipboard write starts during the click and the text follows when the fetch ends, so a slow fetch still copies. Within 60 s of a fetch, a second click copies the same text without fetching again.
- **Slot order** can't be changed while a session is running or paused.
- **Hide Time** now keeps the countdown's space (hidden, not removed), like Zen.
- **Settings keep** the old rows too: Hide (Time, Bar, speaker Lines), Bar colour, Amber after, Keys.
- **Storage:** the 4-row layout is saved as `lpd_order4` and the new settings as `lpd_v68`, so V67's own keys stay valid for rollback. The old single text moved to Morning on first load.

## 11. Settings panel, reworked (14 Dec, after review)

- Back to the V67 look: one column, an icon leads each row, 40px uppercase toggles. No text labels, no tooltips.
- Rows, top to bottom:
  - Effort (T icon): `6 | 6.5`.
  - Pause (two bars): `[reading] + [break] = [total] m`. The total stays put while the split moves: wheel on Break moves Reading the other way, and the other way round. Wheel on the total changes the total (Break kept, Reading takes the change). Steps of 5, total 0–60.
  - Unlock (open lock): `5 10 15 30` and the chunk (e.g. `1:20`).
  - At limit + chime (flag): `STOP BELL BEEP RISE GONG`. STOP on (red) = session stops at the limit; off = the chosen sound plays at the limit. The sound also plays when break credit runs out.
  - Volume (speaker): wheel only.
  - Amber after (timer): wheel ±50, or type.
  - Prompts (file): Categories, Bulletins, GitHub.
  - Keys (keyboard): one row `Space Esc ← R → ↑ ↓` plus reset; click a key to set a new one. Each chip shows its action as a small grey icon above the key (play/pause ▶❚❚, stop ■, phrase ← →, repeat loop, news ⏮ ⏭), so a remapped key still says what it does. Wider gaps split the groups Play | Move | News | reset.
- No − / + buttons anywhere: values change with the mouse wheel.
- Removed and fixed for good: the Hide row (running time never shown, bar always on), the bar colour row (always grey), speaker lines always shown, the Layout row (order fixed: phrase list, progress, buttons, phrase panel).
- Slot order: hold Ctrl and drag M, E or I in the button row (not during a session). The Settings row is gone.
- Zen is the only thing that hides anything.
- Open: the phrase panel still keeps the empty line where the running time was; it could shrink by about 35px.

## 12. Settings rows, final (14 Dec, from the mockup)

- Effort: five buttons `6 6.25 6.5 6.75 7`; the mouse wheel over the row moves one button at a time.
- Pause: `[reading] + [break] = [total]`, a small grey icon over each number (book, cup, clock).
- Unlock: five buttons `10 15 20 25 30`, each showing the break it unlocks underneath (e.g. `1:20`); wheel moves along the row. An old setting of 5 becomes 10.
- Stopwatch row: amber delay (yellow dot, ms, steps of 50) and retry delay (red dot, s, steps of 0.25, 1 to 5 s) side by side, wheel only. Amber stays at least 0.25 s below red. The retry delay was fixed at 2 s before; it is now a setting.
- Keys: group names in blue above the chips: Playback (Space, Esc), Phrase (← R →), News (↑ ↓), then reset.
- Status light: hovering over it shows the old flow diagram again (off → ready → buffer → speak → write, retry), now with the amber time under "buffer" and the retry time under "retry", both live from the settings.
- Limit, settled: the time chip's white outline is the stop switch. Outline ON = dictation stops at the stop point, no sound. Outline OFF = the chime plays once as playback passes the white line, and dictation goes on. The STOP button is gone.
- Chime plays in two cases only: outline OFF at the white line, and while paused when break credit reaches 0:00. One sound for both (the state tells them apart). No chime when a pause starts.
- Bell row: five sounds `BELL BEEP RISE GONG DING` (DING = two notes, high then low), lined up with the five-button rows above.

## 13. Bulletin parser, made layout-proof (14 Dec)

AIR's layout varies: some Morning bulletins write "TODAY'S NEWSPAPERS HEADLINES:-" instead of "For a look at today's newspapers", and some Evening bulletins have no `<><><>` separators (13 and 9 Dec) or only one (12 Dec). The page itself has no better structure (the whole bulletin is one `entry-content` block, which is what the repo stores).
- Headlines = every list before the first story; if there are no lists, the lines up to the first separator.
- The script ends at the next list, or at a short line with "today's newspapers" / "headlines once again"; a short all-capitals heading line right before that end is dropped.
- Units split at `<><><>` when there are at least 3; otherwise one unit per paragraph.
- Checked on all 14 stored bulletins: the 8 old-layout ones give exactly the same output as before; the 6 others lose the stray heading unit and (Evening) regain the headline list.

## 14. Effort range 5 to 6 (14 Dec)

- Effort buttons are now `5 5.25 5.5 5.75 6` (were 6 to 7), so the WPM readout can be set in real words and compared with published (UPSC) figures. Measured word length: 5.49 letters per word in toppers' handwritten copies, 5.41 in typed model answers, 5.4 in the AIR bulletins.
- The margin goes into the WPM target, not into effort.
- A saved effort above 6 becomes 6; any other unknown value becomes 5.5. New default 5.5.
## 15. Gross WPM range 20–30 (14 Dec)

- Mouse wheel range 20 to 30 in 0.5 steps (was 19–25). A saved value outside is moved to the nearest end. Above about 28.5 gross (effort 5.5, pause 30) is beyond the measured handwriting ceiling: headroom, not a target.
- Standing line: a 4px bar along the bottom of the WPM box, 20 to 30, red below 22.2 (a 4,000-word paper in 180 min), yellow to 25 (serious aspirants, 4,500 words), green above; a white tick marks the current gross. Borders are for 5.5 letters per word and move with the effort setting.
- Range changed to 20 to 27 (green 25 to 27): realistic top; target gross 25 (active 30).

## 16. Fresh bulletins with a GitHub key (15 Dec)

- Cause: GitHub ran the scheduled fetch hours late or not at all (15 Dec morning: none by 13:19 IST), so right-click copied yesterday's bulletin.
- Settings, key row (below Prompts): box shows dots when a key is saved; click pastes the key from the clipboard, right-click clears it. Light box: empty ring = no key, green = works, red = refused; click opens GitHub's new-token page. Key: fine-grained token, air-news only, Actions read and write, Contents read-only. Stored only in the browser (`lpd_ghkey`).
- Fresh = the stored bulletin is the newest AIR could have posted (morning after 8:15 IST, evening after 21:00 IST, else the day before).
- Right-click M or E: fresh → copy, green ✓. Old and a key saved → the slot shows a still clock (slot colour) while the page starts the repo's fetch and waits for it (about 20–40 s), then green ✓ (new bulletin) or amber ✓ with amber fill (copied, still old: AIR has not posted, or the key failed). No key → amber ✓ at once. Red ✕ only when the clipboard copy fails. Every right-click on old data tries again.
- One run fetches both bulletins; a right-click during a run waits for it. On page load the page checks silently and starts a run if M or E is old (no clock).
- Key refused: Settings button turns red (like the mic button for a missing voice), key light red; clears on the next run that works.
- With a key, the data is read through the GitHub API (no raw-file cache delay).
- Workflow schedule: hourly tries 8:47–14:47 and 21:47–0:47 IST as a backup.

## 17. Voice panel: IN / WORLD (15 Dec)

- The voice list now holds natural English voices plus all natural Indian-language voices (Hindi, Bangla, Bengali, Gujarati, Kannada, Malayalam, Marathi, Tamil, Telugu, Urdu). Still natural only: Heera, Ravi, Hemant, Kalpana stay out.
- Toggle beside FEMALE / MALE: IN (Indian voices) and WORLD (other English voices). The two never overlap, like the gender tabs.
- The panel opens on the tab and region where the speaker's chosen voice is.
- Order inside IN: English (India) first, then the other languages; plain Neerja before Neerja (Preview).
- Right-click a voice tile hides it (voices that misread short forms such as CEPA, skip words or translate); right-click again brings it back. Hidden voices leave the list; the eye button beside IN / WORLD (with the number hidden in the open list) shows them greyed, struck through and dashed, and they cannot be picked. Works in all four lists; saved in `lpd_vhidden`.

## 18. Two speakers: studio and reporter; datelines (15 Dec, V69)

- V68 saved first: `versions/index-v68.html`, `versions/prompt-bulletins-v68.txt`, `versions/prompt-categories-v68.txt`.
- Speakers are STUDIO and REPORTER (was studio, male, female). The voice panel has two rows; FEMALE / MALE stay only as tabs for browsing voices. The reporter takes the saved male voice and colour (else the female voice). Old pastes with [[MALE]] or [[FEMALE]] are read as reporter.
- Bulletin prompt: rule 7 marks every correspondent [[REPORTER]] (no gender guessing). Rule 6: the correspondent's sign-off (names, "Akashvani News", "RNU") is removed and its place opens the report as its own phrase line, "Reporting from <place>:", right after [[REPORTER]]; the report with its opening “ starts on the next line. Lead-ins such as "More from our correspondent:" stay. Rule 8 allows for the moved sign-offs.
- Paste check: a report's last sentence (ending in a closing quote, or naming Akashvani or RNU) is not checked, so dropped sign-offs do not raise "some text is missing".
