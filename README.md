# TubeArchivist Jellyfin NFO generator

This service syncs TubeArchivist download timestamps to MongoDB and creates Jellyfin episode NFO files beside downloaded videos. It also enriches newly created NFO files with metadata from a local yt-dlp info JSON file, or fetches that metadata with yt-dlp when needed.

## Date added

`<dateadded>` always comes from TubeArchivist's `date_downloaded` value, stored as `dateDownloaded`/`downloadedAt` in MongoDB. It does not use the media file's creation or modification time. Values are written in UTC as `YYYY-MM-DD HH:mm:ss`, for example:

```xml
<dateadded>2026-12-15 10:30:00</dateadded>
```

Existing NFO files are preserved when `OVERWRITE_NFO=false`. When overwriting is enabled, the generator updates their `dateadded` element while leaving other metadata intact.

## Configuration

Copy `.env.example` to `.env` and set the TubeArchivist URL/API token, MongoDB URI, and media host path. `DRY_RUN` defaults to `true`; set it to `false` to write NFO files and update processing state. Set `OVERWRITE_NFO=true` to update dates in existing NFO files.

The container installs yt-dlp for fetching metadata. The media directory is mounted at `/youtube` and should contain the downloaded video files.
