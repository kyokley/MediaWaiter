# MediaWaiter

MediaWaiter is a Flask media file server with streaming capabilities. It serves movie and TV media using token data from MediaViewer, renders media pages, and supports video progress, subtitles, and watch parties.

## Architecture and file map

- `waiter.py`: Flask application, HTTP routes, token validation, media listing, and file streaming. B2 tokens may include `original_filename` for the playable filename; `filename` remains the logical progress-hash namespace. Treat B2 `download_link` and subtitle URLs as opaque redirect targets, whether their object keys use legacy or nested paths; do not infer layouts or rewrite signed URLs.
- `settings.py`: Environment-backed application configuration; imports `local_settings.py` when present to override settings.
- `utils.py`, `log.py`: Shared helpers and logging.
- `migrate_to_b2.py`: Standalone REST-only local-to-B2 migration CLI; uploads existing videos and adjacent matching WebVTT subtitles without transcoding. Deletes each original video and its uploaded subtitle files after that video's uploads, confirmed MediaViewer publication, and source verification, before starting the next video; does not wait for the batch to finish. Retains unrelated and unselected files. Each invocation processes a fresh bounded batch with no persistent client state.
- `migration_client.py`: Migration environment configuration, isolated MediaViewer HTTP client, and local video/subtitle safety checks.
- `migration_storage.py`: Standalone native B2 upload client; verifies existing object content before skipping uploads and supports multipart files.
- `templates/`: Flask HTML templates.
- `static/assets/`: Browser JavaScript, stylesheets, and static assets.
- `tests/`: Pytest tests and fixtures.
- `pyproject.toml`: Python dependencies, Ruff rules, and pytest discovery configuration.
- `Makefile`: Docker build, test, security scan, and formatting targets.
- `Dockerfile`: Container build targets.
- `flake.nix`, `flake.lock`: Locked, standalone formatting and repository hygiene checks, using the enabled hooks from `devenv.nix` without building the development shell.
- `.github/workflows/pr.yml`: Pull request validation jobs.

## Development and validation

- `make pytest`: Run pytest in the Docker development container.
- `make bandit`: Run Bandit security scanning in the Docker development container.
- `make tests`: Run both `pytest` and `bandit` targets.
- `nix flake check --no-update-lock-file --print-build-logs`: Run the locked formatting and repository hygiene checks used by pull request CI.
- `devenv test`: Run the local devenv checks; CI uses the standalone flake instead.
- `make autoformat`: Run `ruff format` against the repository. This command mutates source files; review its diff before keeping changes.
- Pull request CI runs `make pytest`, `make bandit`, and `nix flake check --no-update-lock-file --print-build-logs`.

## Configuration and security

- `settings.py` reads configuration from environment variables, including `MW_*`, `WAITER_*`, and Jitsi JWT settings. Keep credentials and secrets out of source control and logs.
- `MW_SECRET_FILE` can select the secret-key file. Otherwise settings use the repository-root `secret.txt`, creating it if absent. Never commit or expose secret files or their contents.
- Media directory validation uses `MW_BASE_PATH` and `MW_MEDIA_DIRS`. `MW_IGNORE_MEDIA_DIR_CHECKS` disables that validation; do not enable it as a substitute for correct deployment configuration.
- `local_settings.py` overrides imported settings. Keep local values private and do not add credentials to tracked files.
- Requests use TLS certificate verification by default (`VERIFY_REQUESTS = True`) and have a configured timeout. Preserve these safeguards unless a change has a documented, reviewed need.
- The migration CLI reads environment configuration directly, without importing application settings or MediaViewer code. It uses `WAITER_USERNAME`/`WAITER_PASSWORD` for MediaViewer and separate `MW_B2_APPLICATION_KEY_ID`/`MW_B2_APPLICATION_KEY` credentials for B2; see `README.md` for deployment and recovery instructions.
- `python migrate_to_b2.py --preflight` reports candidate-resolution issues as JSON using inventory GET requests only. It takes no video count, requires no B2 credentials, and never acquires/releases migration ownership, initializes B2, hashes file contents, uploads, publishes, or deletes sources. Reports identify ambiguous movie choices, unresolved sources, and duplicate video references without signed snapshots or credentials. Exit 0 means no reported issues; exit 1 means issues or a configuration/API failure. Missing sources are issues in preflight but are skipped by normal migration. This point-in-time report does not verify subtitles, B2 contents, publication readiness, or playback.
- Movie auto-discovery accepts one supported video, or exactly two regular nonsymlink videos forming an original plus its exact case-sensitive `.ALFRED-ENCODED.mp4` copy. Exactly one filename may end in that suffix; explicit stored filenames always take precedence. Other multi-video arrangements remain ambiguous. Both preflight and migration use this rule. Migration cleanup must preserve the unselected original video and its own subtitles.
- Explicit TV and movie filenames resolve exactly first. Only `FileNotFoundError` permits trying the same filename with ASCII apostrophes (`'`) removed; do not normalize other characters, search directories, or fall back on permission or other resolution errors. The fallback must pass the same symlink, regular-file, and containment checks. Blank movie filename discovery is unchanged. Preserve explicit stored filenames in upload manifests and published metadata to satisfy MediaViewer's source-filename contract; use resolved local paths for uploads, subtitle selection, and cleanup. Multiple candidates resolving to the same fallback video remain duplicate-source issues in preflight and stop normal migration before uploads.
- Migration HTTP and transport failure messages identify the request method and URL path, excluding the origin, credentials, query parameters, fragments, and response bodies.
- Planning-time video inventory failures identify the MediaPath ID; failed strict resolution also identifies the escaped local video basename and exception type, never the raw filesystem exception text or absolute path. These failures still stop selection before uploads.
- Normal migration progress uses flushed stderr lines for inventory, batch/video counts, file hashing/uploads, publication, cleanup, and elapsed-time summaries. Upload byte updates are throttled; single-upload counts measure request-body reads, while multipart counts advance after validated parts. Transfer completion is not object verification or publication; count a video complete only after confirmed publication and all its cleanup. Distinguish verified existing objects from new uploads. Keep preflight JSON free of progress output. Log only safe record IDs, escaped local basenames, counts, and timing, never credentials, snapshots, prepared tokens, remote keys, or upload URLs; logs still contain private basenames.
- Before inventory, normal migration calls `GET /api/migrations/remaining-files/` and logs `Remaining unmigrated MediaFile records: {count}`. The staff-only endpoint returns `version: 1` and a nonnegative integer `remaining_mediafiles`, counting all MediaFile rows with null `b2_uuid`, including hidden files and ineligible parents, but not movie paths without file records. This count is distinct from eligible migration candidates. Failed or malformed responses stop migration before uploads. Preflight does not request this count.
- Normal migration reports safe B2 failure messages after retry exhaustion, including trusted operation labels, HTTP status codes, and fixed failure categories when available. Never include raw exception text, response bodies, or operation names extracted from upload URLs in diagnostics.
- B2 file uploads retry five times after the initial attempt (six attempts total), waiting 30 seconds only between failed attempts. Retry the same destination key, verify matching existing content before reuploading, reopen source streams from byte zero, and restart rather than resume multipart files. Never overwrite conflicting objects or retry interrupts. Report retry counts and reset per-attempt upload progress. Exhaustion stops the run before publication or deletion of the current video's sources; previously completed videos remain migrated. Do not extend this retry policy to MediaViewer publication or local cleanup.
- Unfinished multipart listings use `namePrefix` with `maxFileCount: 100`, follow `nextFileId` using `startFileId`, and cancel only exact destination-key matches.
- The migration client requires MediaViewer's `remaining-files/`, file-level `file-candidates/`, `{source_pk}/prepare-file/`, and `{source_pk}/publish-file/` actions and backend migration `0075_mediapath_migration_source`. Candidate pages must include `next_cursor`, including null on the final page. Do not fall back to the incompatible whole-path `candidates/` or `publish/` protocol.
- Normal migration stops fetching inventory pages once the collected API candidate count reaches the requested video count, or pagination ends. It retains the entire final fetched page for planning; missing local sources are still skipped, so fewer videos may be selected. Preflight always scans all inventory pages.
- Duplicate candidates within fetched inventory pages resolving to the same local video stop planning before uploads, even beyond the requested video limit. Unfetched pages are not checked during normal migration. The error identifies the escaped resolved path and both MediaPath/MediaFile ID pairs; inspect those records rather than silently deduplicating them.
- Migration requires externally paused ordinary writers and only one active migration client; the CLI cannot pause writers or coordinate concurrent clients. It never calls `api/migrations/run/` or acquires, validates, or releases migration ownership. Deploy MediaViewer's lock-free `prepare-file/` and `publish-file/` actions before this client. Fresh run IDs still bind signed preparation tokens to their invocation and authenticated account, without checking the legacy ownership row. Source/target database row locks, signed snapshots, and publication/source checks remain required. The legacy whole-path API and its lock remain separate and unchanged; existing legacy locks do not block file-level migration and are not modified by it. There is no journal or crash-resume support; failed runs may leave unpublished B2 objects. Inspect publication before manual cleanup. Bucket and opaque upload prefix come from MediaViewer.
- Migration deletion must verify every uploaded source's identity and content after successful publication, then recheck each file immediately before unlinking it. Failed or uncertain publication must retain the local video and subtitles. Cleanup removes only captured uploaded subtitle paths, then the video; OS deletion failures can leave partial local cleanup. A published record can still have retained local sources after lost confirmation, source replacement, or deletion failure; inspect before manual removal. Keep frozen subtitle ownership separate from the remaining live video inventory during multi-file cleanup.

## Conventions

- Before version-control operations, check whether Jujutsu is available with `command -v jj`. Use `jj` when available; use `git` otherwise.
- Follow existing Python and Flask patterns. Ruff lint selects `E` and `F` rules and ignores `E501`; pytest discovers `test_*.py` and the configured test filename patterns.
- Add or update tests in `tests/` for behavior changes. Run relevant validation targets before reporting completion.
- Update `AGENTS.md` in the same change whenever repository structure, behavior, commands, configuration, workflow, or conventions change. Verify every reference and remove stale instructions.
