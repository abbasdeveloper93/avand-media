# Avand Content Studio — editing inbox

This folder is written by the Odoo module `avand_studio` (Avand, avandflow.com → «استودیو محتوا»).
Each job lives in `studio/<REF>/` (e.g. `studio/AVS-0003/`).

```
studio/AVS-0003/
  job.json              # written by Odoo: brief, options, round, status, feedback, raw file list
  raw/r1_01_xxx.mp4     # raw files uploaded by the owner (no size limit in Odoo)
  raw/r1_02_big.mp4.part001, .part002 ...   # files over 90 MB are byte-split by Odoo
  edited/r1/...         # written by the editor (Claude) for round 1
  edited/r1/done.json   # LAST file the editor writes → Odoo imports the round
```

## For Claude (the editor)

1. Find work: every `studio/*/job.json` with `"status": "edit_requested"` whose
   `edited_dir` (= `edited/r<round>`) has **no** `done.json` yet.
2. Read `title`, `brief`, `options` (wanted edits), `aspect`, `target_duration_sec`,
   `platforms`, and for round > 1 `feedback` + `feedback_history` (what to change vs. last round;
   previous output is in `edited/r<round-1>/`).
3. Join split files first: `cat raw/x.mp4.part* > x.mp4` (job.json lists the parts).
   Then edit. Follow the owner's standing style for Avand videos (Avand colours,
   Persian subtitles, all text in the middle safe area, Avand logo + @avandflow / avandflow.com,
   audible music, strong hook in the first seconds).
4. Commit the outputs into `edited_dir` (any names, e.g. `final.mp4`, `cover.jpg`). A file over 95 MB:
   `split -b 90m -d -a 3 --numeric-suffixes=1 final.mp4 final.mp4.part` → Odoo joins the parts back.
5. As the last commit write `edited_dir/done.json`:
   ```json
   {"notes": "what was done (Persian)", "caption": "Persian caption", "hashtags": "#آوند #..."}
   ```
   Odoo polls every few minutes, downloads everything in `edited_dir`, sets the job to
   «آماده بازبینی», fills caption/hashtags and notifies the owner.
6. Never edit `job.json` or `raw/` — Odoo owns them. After a job is published or cancelled, Odoo deletes
   its raw files from the repo to keep it small (edited files stay for publishing links).

Statuses in job.json: `edit_requested`, `in_review`, `approved`, `published`, `cancelled`, `draft`.
