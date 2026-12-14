# Redesign plan: V67 → V68

Agreed in chat on 13–14 Dec 2026. Nothing below is built yet except section 8 (prompts).
Build order: interactive mockup first, review, then the real `index.html`.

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
| Play / Pause | One toggle replaces Start and Pause. No outline in any state. Idle: green ▶ (first start). Running: yellow ❚❚. Paused: yellow ▶ (resume mid-session). The icon always shows the action a click will do. Tooltip names it ("Start from phrase 1", "Pause", "Resume from phrase N"). Same as the Space key. |
| Stop | New stop icon (square): red while a session is running or paused, dim when idle. Resets to phrase 1, so restart = Stop then Play (Escape then Space). Tooltip. |
| WPM readout | Shows gross. Click toggles `19.0` ↔ `19.0 / 22.8` (gross / active). Mouse wheel anywhere over the row: ±0.5. Wheel locked while dictation runs. Readout flashes briefly at 19 and 25. |
| M · E · I | Slot buttons: Morning, Evening, International (see section 3). |
| Mic | Opens the voices popup (Studio, Male, Female rows, as in the old Voices card). |
| Gear | Settings. |

Removed from the page:

- Top card row (`.controls`: Voices, WPM, Word Effort cards) and the WPM slider.
- Copy, paste, trash buttons (shortcuts used instead; pasting replaces old text anyway).
- Navigation cluster: news back/forward, prev/repeat/next phrase. Keys cover them: `↑` `↓` news, `←` `R` `→` phrase.
- News icon and the whole news panel, including the six category tabs, Latest/Previous chips, reload button and its prompt-sync dot.
- View icon and the raw-text view. The hidden text box that stores a paste stays in the code.

### Zen and block visibility

- Zen button sits in the phrase panel's top-left corner (dim; blue when on). The voice-status dot stays top-right.
- Zen on: everything except the phrase panel is hidden, the button row included. Keypad still works. The same corner button brings everything back.
- Settings → Layout row: each block (Phrase list, Progress, Buttons, Phrase panel) keeps its drag handle and gets an eye toggle for permanent show/hide.
  - Phrase panel and Buttons are locked on. Buttons must stay, or the gear (Settings) would be unreachable outside zen.
  - The old "Hide List" toggle becomes the Phrase list's eye and is removed as a separate setting.
- Zen is temporary (panel only); the eyes are the lasting layout.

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
- **Sources (always the latest):**
  - Morning, Evening: latest bulletin from the repo's `data/` files, written by the GitHub Action.
  - International: **yesterday's full IST day** from AIR's open feed (currently `fetchCategory` asks for today from 00:00 IST, line 1446).
- **Play order:** Morning → Evening → International. **No loop.** A session ends when the text ends.

### Timing facts (for reference)

- Morning bulletin stamped 8:15 AM IST, Evening 9:00 PM IST, every day.
- GitHub Action runs at about 9:30 AM and 11:00 AM IST, 10:00 PM and 11:30 PM IST (often 10–30 min late). Practising before about 10:00 AM gives yesterday's Morning.
- The Action can also be run by hand on GitHub: Actions → Fetch AIR bulletins → Run workflow.
- International stories are posted through the day (8:15 AM to 8:15 PM on 12 Dec).

## 4. Session limit

- Limit = 180 − pause minutes (150 at pause 30).
- If the text is still going at the limit: **stop** or **chime**, chosen in Settings.

## 5. Settings (gear) changes

Added:

- **Effort:** toggle 6 / 6.5, default 6.5.
- **Pause:** stepper 0–30 minutes, step 5. Internal name `examBuf`, on-screen label `pause`, own icon (the amber row already uses the timer icon; the amber-light "buffer" is a different setting).
- **At limit:** toggle stop / chime.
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

## 9. Still open

- Session countdown: count only while dictation plays, or clock time from Start?
- Mic icon turns red when a chosen voice is missing (line 767 already shows `—`): suggested, not yet confirmed.
