# MediaWaiter [![Build Status](https://travis-ci.org/kyokley/MediaWaiter.svg)](https://travis-ci.org/kyokley/MediaWaiter)
A simple media file server with streaming capabilities

## Migrate local media to B2

`migrate_to_b2.py` uploads existing TV episodes and movies without transcoding,
then updates their existing MediaViewer records through REST. Adjacent matching
`.vtt` subtitles are uploaded unchanged. Each original local video and its
uploaded subtitle files are deleted only after every upload succeeds and
MediaViewer confirms publication. Unrelated subtitles and files belonging to
unselected videos remain. The integer argument limits **videos**, not subtitle
objects.

Deploy the matching MediaViewer file-migration API and run its database
migrations first. Configure `B2_BUCKET_NAME` and `B2_NAME_PREFIX` in MediaViewer;
the script consumes its returned bucket and opaque upload prefix unchanged.

Deploy `migrate_to_b2.py`, `migration_client.py`, and `migration_storage.py` from
the same checkout. Updating only the CLI can leave incompatible helper modules
in a container, including missing upload-progress support.

Verify `python manage.py show_urls` in the deployed MediaViewer runtime lists
`remaining-files/`, `file-candidates/`, `{source_pk}/prepare-file/`, and
`{source_pk}/publish-file/`
under `/mediaviewer/api/migrations/`. The backend requires migration
`0075_mediapath_migration_source`. Deploy a backend whose file-level actions do
not require migration lock ownership before deploying this client.
The older `candidates/` and `publish/` actions use a different protocol; changing
the client URLs to those actions is unsafe.

Set these environment variables in MediaWaiter's runtime:

- `MW_BASE_PATH`: local media base directory.
- `MW_MEDIA_DIRS`: comma-separated media directories beneath that base, or
  absolute media roots. API paths must resolve within these roots; the script
  does not guess matches from directory basenames.
- `MW_MEDIAVIEWER_BASE_URL`: MediaViewer base URL, including `/mediaviewer`
  when deployed there. Prefer HTTPS; Basic Auth over HTTP requires a trusted
  private network.
- `WAITER_USERNAME`, `WAITER_PASSWORD`: MediaViewer credentials for a staff
  account. The configured Waiter authentication backend is supported.
- `MW_B2_APPLICATION_KEY_ID`, `MW_B2_APPLICATION_KEY`: B2 credentials with
  permission to list and upload objects in the destination bucket. Multipart
  failure cleanup also requires permission to list/cancel unfinished uploads.
  Unrestricted keys need `listBuckets` to resolve the server-returned bucket
  name; bucket-scoped keys use their authorization response's bucket ID.
- `MW_B2_API_URL`: optional native B2 API base URL; defaults to Backblaze.

### Inspect sources without migrating

Run the read-only source preflight where the configured local media paths are
accessible:

```sh
python migrate_to_b2.py --preflight > preflight.json
```

Do not supply a video count with `--preflight`. It scans the full candidate
inventory using MediaViewer GET requests, without initializing B2, uploading,
publishing, hashing file contents, or deleting files.
Only the media-path configuration and MediaViewer credentials above are needed;
B2 credentials are not required.

The JSON report includes `version`, `checked_candidates`, `resolved_candidates`,
and `issues`. Ambiguous movies include their `source_pk` (MediaPath ID),
`mediafile_pk` (MediaFile ID, possibly null), directory, and supported video
filenames. Other unresolved sources and duplicate video references are reported
as well. Signed snapshots and credentials are omitted. Reports contain local
paths and filenames; keep them private.

Exit status is `0` when no issues are found, or `1` when issues or configuration/API
errors occur. Configuration/API errors go to stderr and may leave no JSON report.
Missing sources are reported as issues even though a normal migration skips them.
The report is a point-in-time source-selection audit, not an upload, subtitle,
storage-integrity, or playback check. Preflight uses the movie-selection rules
below without changing files or records. Review any remaining ambiguities and
set the intended filenames in MediaViewer.

### Stored filename resolution

For TV episodes and movies with an explicit filename, migration and preflight
try the stored filename first. Only when that path is missing, they try the same
filename with ASCII apostrophes (`'`) removed. This handles legacy records such
as `We're Done.mp4` whose local file is named `Were Done.mp4`. No other filename
normalization or directory search occurs. Both paths must pass the existing
source safety checks; inaccessible or unsafe exact paths do not trigger fallback.
Multiple records resolving to the same local video remain duplicate-source
issues in preflight and stop normal migration before uploads.
Fallback changes only local source resolution: the manifest and published
filename retain the stored name required by MediaViewer. Uploads, subtitle
selection, and cleanup use the resolved local paths.

### Movie file selection

An explicit movie filename uses the resolution rules above. When it is blank,
a directory with one supported video uses that file. A directory with exactly
two supported video files may use the legacy encoded copy instead: exactly one
filename must end in the case-sensitive suffix `.ALFRED-ENCODED.mp4`, and its
complete name must equal the other filename plus that suffix. Both files must
be regular, nonsymlink files. Unrelated names, additional videos, multiple
encoded files, and double-encoded chains remain ambiguous.

For an accepted pair, migration uploads the encoded video and its matching
subtitles. After confirmed publication, cleanup removes only those uploaded
sources. The original video and its own matching subtitles remain untouched.
Preflight reports other ambiguous arrangements; normal migration stops on them.

### Run the migration

Pause MediaConverter, scrubbing jobs, and other writers that change the affected
MediaViewer records or local files. Migration does not acquire or check a global
migration lock. Run only one migration client at a time, and keep ordinary writers
paused during failure investigation too.

From the MediaWaiter checkout, migrate at most ten videos:

```sh
python migrate_to_b2.py 10
```

Progress is written to stderr and flushed for terminals and container logs. It
shows inventory and batch counts, each video's position and record IDs, escaped
local basenames, and the hashing, upload, publication, and cleanup stages. Upload
updates include bytes, percentage, elapsed time, and average throughput;
intermediate byte updates are throttled to avoid flooding logs. Verified existing
B2 objects are identified separately from newly uploaded files.

At startup, before fetching inventory,
the script calls `GET /api/migrations/remaining-files/` and reports the remaining
unmigrated MediaFile record count. The staff-only endpoint returns
`{"version": 1, "remaining_mediafiles": 123}`. It counts records with no `b2_uuid`,
including hidden files and files on skipped or otherwise ineligible paths; it
does not count movie paths without a MediaFile record. This is not the number of
eligible migration candidates. A failed or malformed count response stops the
run before uploads.

Single-upload byte counts measure data read for the request; multipart counts
advance after each confirmed part. Reaching 100% is not confirmation of a valid
B2 object, MediaViewer publication, or local cleanup. Separate messages identify
those stages. A video counts as completed only after confirmed publication and
successful cleanup of its uploaded sources. Final or stopped-batch summaries
report completed versus selected videos and elapsed time, including partial
progress on failure.

Progress logs omit credentials, signed tokens, remote object keys, and upload
URLs, but contain local basenames; keep captured logs private. To capture them:

```sh
python migrate_to_b2.py 10 2>migration-progress.log
```

`--preflight` keeps its JSON output and does not emit migration progress logs.

Each video or subtitle upload gets one initial attempt and up to **five
retries**, with **30 seconds between attempts**. Retry messages identify the
file and retry number. A retry checks the same destination object's size and
hash before uploading again; an already-completed matching object is reused,
and conflicting content is never overwritten. Multipart retries restart the
file rather than resume individual parts.

After six failed attempts, migration stops without publishing or deleting that
video's local sources or starting the next video. Earlier completed videos stay
migrated. Interruptions are not retried. This policy does not retry MediaViewer
publication or local deletion; their existing safety checks remain in place.
Keep ordinary writers paused throughout the retries and failure investigation.

Each invocation selects a fresh batch and keeps its state only in memory. There
is no journal or crash-resume support. Already published records are excluded
from later batches, but interrupted uploads can leave unpublished B2 objects.
Rerunning creates new object UUIDs and may require manual orphan cleanup; do not
delete objects without first checking whether MediaViewer published them.

The script never calls `api/migrations/run/`. Its fresh run ID still binds
prepared publication tokens to the invocation and authenticated account; it does
not represent lock ownership. An existing legacy lock does not block file-level
migration, and this client does not modify or release it.

Each TV episode keeps its record ID and moves to a reserved B2 MediaPath only
after all its uploads succeed. Unselected episodes retain their local path.
Movies retain their existing MediaPath, which changes to B2 only at publication.
Missing local files are skipped; ambiguous video/subtitle matches, symlinked
sources, and stale records fail closed. Failed or uncertain publication retains
the original video and subtitles. Cleanup checks that all uploaded sources
remain unchanged, then removes matching subtitles before the video. A changed
source or deletion error
can leave local originals even when MediaViewer already published them; an OS
deletion error may leave partially completed local cleanup. Verify the published
record before manual removal. A later run does not automatically clean up files
whose records are already in B2.

If planning reports duplicate candidates for the same video, the error shows the
resolved local path and both conflicting MediaPath/MediaFile ID pairs. A `None`
MediaFile ID means the movie does not yet have a child record. This safety check
covers the entire inventory, even with a limit of one video, and stops before
uploads or local deletion. Inspect the named records and their path mappings;
do not remove the guard or choose one record arbitrarily, since deleting a shared
source could break playback for the other record.
