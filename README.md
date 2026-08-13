# Prompter+

## What is this app for?

Prompter+ is a simple offline presentation prompter that keeps a video and a timed speaking script synchronized.

It displays one script segment at a time beneath the video. Each segment remains visible for the duration specified in the script, while its words progressively darken to indicate speaking progress. The app is useful for rehearsing or delivering presentations where spoken text must follow a prepared video timeline.

Prompter+ runs entirely in the browser from a single `index.html` file. It does not require installation, a web server, or an internet connection, and selected files are not uploaded anywhere.

## How to use it

1. Open `index.html`, preferably in Google Chrome or another Chromium-based browser. Firefox can run Prompter+, but it cannot automatically synchronize changes back to a linked `settings.json`; use **Export settings** after changes to save a new copy manually.
2. Click **Choose video** and **Choose script** to select the local video and UTF-8 speech text file.
3. Prepare the speech using the format described below. The format is intentionally flexible: each segment needs a duration and its text. Use the script-format example below—or a separately supplied example speech—as a template, then replace its timing and copy with your own. If you reuse an R&D sample, remove that material unless R&D is actually your topic 🙂. Decimal timing supports either a dot or comma, such as `[8.2]` or `[8,2]`, for more precise video synchronization.
4. Set **Start video from** to the video second at which your speech begins.
5. Optionally open **Settings** to configure pauses, warning pulses, zoom, and text colors. Importing `settings.json` replaces all current settings and makes that file the automatic save target for the current Chrome session.
6. Click **Validate timings**. Prompter+ checks whether configured pauses exceed any segment's time budget and displays a popup if something needs to be corrected.
7. When the status says **Ready**, click **Play** or press the space bar. That is all you need to start 🙂.

Video and script remain visibly unlinked after reloading or reopening `index.html`. In compatible Chromium-based browsers, their private file handles are remembered but remain dormant. Manually importing a JSON that references the same filenames reconnects them after permission is granted. If the handles are unavailable, choose both files again.

### Script format

Each segment must be on a separate line and begin with its duration in seconds inside square brackets:

```text
[8] This segment is displayed for eight seconds.
[3.5] This segment is displayed for three and a half seconds.
[3,5] A decimal comma is also accepted and means 3.5 seconds.
```

- Durations may be positive integers or decimal numbers. Both `.` and `,` are accepted as decimal separators in `script.txt`.
- Blank lines are ignored.
- Lines beginning with `#` are comments and are ignored.
- Lines that do not begin with a valid `[duration]` are ignored.
- Save the script as UTF-8 to preserve all characters correctly.

### Playback controls

- **Play/Pause** is one button. Its label changes with the current playback state.
- **Restart** returns to the first segment and configured video start position. If playback was paused, it remains paused; if it was playing, it continues playing from the start.
- **Mute/Unmute** controls video audio. Videos are muted by default. The choice is saved in a linked JSON file, but not in browser storage.
- **Validate timings** checks every segment and reports any segment whose pauses leave no time for reading.
- Click a numbered segment box, such as `3(8)`, to jump to the beginning of that segment. The first number is the segment number; the number in parentheses is its duration in seconds.
- Completed segment boxes turn green.
- Drag the segment slider to move through the current segment in seconds. Its right-hand label shows elapsed and total segment time, such as `0 / 8 sec`. The video, text, timing, and color progress move together.
- Open **Settings** to configure pauses, scale the interface from 100% down to 25%, set Slide end warning, or change the two text colors.
- Use **Main text color** for unread words and **Read text color** for words already spoken.
- Press the space bar to play or pause whenever the page is focused. Editable fields and open dialogs are excluded.

### Word timing and pause time

Each matching punctuation entry adds one Pause time interval immediately after its word. Entries are matched longest-first, so `...` counts as one pause when both `.` and `...` are configured. When **Pause on slide change** is checked, one end interval is reserved after the final word and configured terminal punctuation is excluded from the punctuation count. Trailing spaces are trimmed before this check. All pauses remain inside the segment's declared duration.

For example, `Sample text. Another sentence?` has two punctuation pauses. With slide-change pause enabled, the final question-mark pause also covers the slide change. At Pause time `0.5`, the segment therefore reserves `2 × 0.5 = 1` second. An 8-second segment has `7` seconds of reading time, distributed evenly across its words.

Near the end of each word's reading slot, its Main-to-Read color change completes in about 0.1 seconds. Color progress stops during each pause and resumes with the next word afterward.

The video-and-text border pulses red once per second during the configured end-warning period. Set the value to `0` or a negative number to disable this warning.

Use **Validate timings** after changing the script or pause settings. If total pause time is equal to or greater than a segment's duration, the popup identifies the segment and suggests reducing Pause time or pause marks, disabling slide-change pauses, or increasing the segment's `[seconds]` value.

### Start offset and settings

**Start video from** defines which second of the video corresponds to the start of segment 1. For example, a value of `20` starts the prompter timeline at 20 seconds into the video.

Changing Start video from, Pause time, Pause characters, Pause on slide change, or Slide end warning pauses playback and resets the video, prompt, progress, and segment slider to the beginning of segment 1.

Prompter+ has two settings modes. Without a linked file, `localStorage` contains only fields from the Settings popup: `slidePauseSec`, `pauseCharacters`, `pauseOnSlideChange`, `endPulseSec`, `zoomPercent`, `textColor`, and `readTextColor`. It never stores Start video from, video/script filenames, or mute state. Importing an existing `settings.json` or exporting a new one links that file and makes it authoritative for the current page session. The JSON contains the complete current state, and every subsequent valid change updates it automatically. Start video and Pause time accept non-negative whole or fractional seconds. Slide end warning also accepts negative values to disable the warning.

```json
{
  "startVideoFromSec": 0,
  "slidePauseSec": 0.5,
  "pauseCharacters": ".,!,?,...",
  "pauseOnSlideChange": true,
  "endPulseSec": 2,
  "zoomPercent": 85,
  "textColor": "#ebeeea",
  "readTextColor": "#999b98",
  "videoMuted": true,
  "videoFileName": "presentation.mp4",
  "scriptFileName": "script.txt"
}
```

For security, browsers do not expose full local file paths to HTML pages. Therefore, `settings.json` stores filenames while reusable media handles are kept separately and privately by compatible browsers. On Import, Prompter+ reconnects only stored handles whose filenames exactly match the JSON. A JSON copied to a new browser or computer cannot attach media by filename alone. The files remain in their original locations and are never uploaded or copied into the project.

On every startup, Prompter+ loads only browser preferences or defaults. Start video from returns to its default, no JSON is reopened, and video/script remain visibly unlinked. Import the desired JSON to make it the writable settings source for that session and reconnect matching remembered media. If Prompter+ reports missing media, choose those files again once so new reusable handles can be stored.

A locally opened HTML file needs your permission before it can overwrite a settings file. Use the settings buttons in the top bar:

- **Import settings** always lets you choose a new JSON file and connects it for automatic updates in a compatible Chromium-based browser.
- **Reconnect settings** restores access only if writing to the currently linked file was interrupted during the same session. Once connected, it becomes the active green **✓ Unlink settings file** button; clicking it disconnects the JSON and restores browser settings while keeping the selected video and script.
- **Export settings** opens a Save As picker in compatible Chromium-based browsers. After the file is written, it becomes the connected autosave target immediately.
- In browsers without a writable Save As picker, Export downloads `settings.json`; import that downloaded file if you need to load it again later.
- In browsers without writable file access, including Firefox, Import applies the JSON for the current session and saves only supported browser preferences. It cannot link or auto-edit the chosen JSON; use Export after changes to save a new copy manually.
- **Reset to defaults** in the Settings popup resets all preferences except Start video from and the selected video/script references. The result is saved to whichever settings mode is active.

Click the **i** button inside the app for a shorter version of these instructions.

Source code: [Prompter+ on GitHub](https://github.com/vladyslavkravchuk-cpu/prompter-plus)
