# Avand Content Studio — editing inbox

This folder is written by the Odoo module `avand_studio` (Avand, avandflow.com → «استودیو محتوا»).
Each job lives in `studio/<REF>/` (e.g. `studio/AVS-0003/`).

```
studio/AVS-0003/
  job.json              # written by Odoo: brief, options, round, status, feedback, raw file list
  raw/r1_01_xxx.mp4     # raw files uploaded by the owner
  edited/r1/...         # written by the editor (Claude) for round 1
  edited/r1/done.json   # LAST file the editor writes → Odoo imports the round
```

## For Claude (the editor)

1. Find work: every `studio/*/job.json` with `"status": "edit_requested"` whose
   `edited_dir` (= `edited/r<round>`) has **no** `done.json` yet.
2. Read `title`, `brief`, `options` (wanted edits), `aspect`, `target_duration_sec`,
   `platforms`, and for round > 1 `feedback` + `feedback_history` (what to change vs. last round;
   previous output is in `edited/r<round-1>/`).
3. Edit the files in `raw/`. Follow the owner's standing style for Avand videos (Avand colours,
   Persian subtitles, all text in the middle safe area, Avand logo + @avandflow / avandflow.com,
   audible music, strong hook in the first seconds).
4. Commit the outputs into `edited_dir` (any names, each file < 95 MB, e.g. `final.mp4`, `cover.jpg`).
5. As the last commit write `edited_dir/done.json`:
   ```json
   {"notes": "what was done (Persian)", "caption": "Persian caption", "hashtags": "#آوند #..."}
   ```
   Odoo polls every few minutes, downloads everything in `edited_dir`, sets the job to
   «آماده بازبینی», fills caption/hashtags and notifies the owner.
6. Never edit `job.json` or `raw/` — Odoo owns them.

Statuses in job.json: `edit_requested`, `in_review`, `approved`, `published`, `cancelled`, `draft`.
