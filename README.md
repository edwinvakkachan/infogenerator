# TubeArchivist Jellyfin NFO generator

This service syncs TubeArchivist download timestamps to MongoDB and creates Jellyfin episode NFO files beside downloaded videos. It enriches new NFO files from local yt-dlp info JSON or fetches metadata with yt-dlp. It downloads thumbnails and converts them to JPG, and writes channel `tvshow.nfo` plus `folder.jpg` artwork. MongoDB records each video’s processing status and paths so completed records are skipped on later cycles; failed or incomplete records are retried.

After a complete TubeArchivist pagination scan, MongoDB video records whose valid YouTube IDs are absent from TubeArchivist are deleted. Cleanup is skipped if pagination is incomplete, capped, interrupted, or returns no valid IDs.

yt-dlp requests wait a random 5–12 seconds before each metadata fetch by default, with additional request and retry pauses. Configure `YTDLP_DELAY_MIN_SECONDS`, `YTDLP_DELAY_MAX_SECONDS`, `YTDLP_SLEEP_REQUESTS`, `YTDLP_RETRIES`, and `YTDLP_RETRY_SLEEP_SECONDS` to tune pacing.

## Date added

`<dateadded>` always comes from TubeArchivist's `date_downloaded` value, stored as `dateDownloaded`/`downloadedAt` in MongoDB. It does not use the media file's creation or modification time. Values are written in UTC as `YYYY-MM-DD HH:mm:ss`, for example:

```xml
<dateadded>2026-12-15 10:30:00</dateadded>
```

Existing NFO files are preserved when `OVERWRITE_NFO=false`. When overwriting is enabled, the generator updates their `dateadded` element while leaving other metadata intact. Video thumbnails are saved as `<youtube-id>.jpg`. Channel NFO and artwork are written into the video’s containing folder.

## Season and episode numbering

New NFOs use the current date in `Asia/Kolkata` as the season in `MMDD` form (for example, January 5 is stored as `105`). Episode numbers start at 1 and increment within each media folder and season by checking the existing NFO files. Valid season and episode numbers already present in a video NFO are preserved. Normal processing fills missing number tags without changing other NFO metadata.

Set `REGENERATE_NFO=true` to rebuild NFOs for all MongoDB records that have a download timestamp and media path. Existing `dateadded` and valid season/episode numbers are preserved during regeneration. Set `DRY_RUN=false` to write the changes. Turn `REGENERATE_NFO` back to `false` after the regeneration pass so completed records return to the normal queue behavior.

## Configuration

Copy `.env.example` to `.env` and set the TubeArchivist URL/API token, MongoDB URI, and media host path. `DRY_RUN` defaults to `true`; set it to `false` to write NFO files and update processing state. Set `OVERWRITE_NFO=true` to update dates in existing NFO files.

The container installs yt-dlp for fetching metadata. The media directory is mounted at `/youtube` and should contain the downloaded video files.
