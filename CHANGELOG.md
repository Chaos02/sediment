# Changelog

Notable changes land here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## Unreleased

### Added

- Config flow and options flow: history length (1, 2, 5, 10 years or custom days), Sediment resolution (Fine, Standard, Coarse, Custom tiers), optional size cap, profile rules, and a "Purging and retention" step.
- Live size projection in the flow, from the recorder's real row rates and the built-in reference kept shares. Above the cap the flow offers a coarser oldest tier. It never thins newer data to fit.
- Sensors `sensor.sediment_db_size` and `sensor.sediment_projected_size`.
- Codec: bucket extremes, persistent steps and swinging door trending for numeric series, exact bucket ends and resets for counters, every transition for enum and binary series with optional flapping collapse, edges of `unavailable` gaps, attribute driven series for `climate`.
- Few-level numeric series use the enum rule only when their levels are many sensor quanta apart. Resolution flicker such as 0.00 and 0.01 goes through the numeric rule.
- Profiles `keep`, `default`, `coarse` and `drop`, assigned by entity id pattern, domain, device class or integration, with a per-rule flapping override.
- Recorder takeover (opt in): turns off the recorder's own purge and aligns its keep days with the history length. Once applied, it's remembered (`owned_retention`), because the thinned history depends on it. Reloads and restarts keep it. Switching dry run on only pauses thinning. Unticking asks for confirmation. Removing the integration hands purging back with a notification.
- Compatibility guard at every start and before every job: SQLite only, schema allow-list, recorder attributes and task signatures. A mismatch never hands purging back. If the takeover was never applied, the recorder stays untouched. If it was, Sediment keeps the recorder from purging. Both raise a repair issue.
- Repair issue with a safety net for a failed load: set `recorder: auto_purge: false` in `configuration.yaml`.
- Nightly job at 04:30 on the recorder thread, in time-boxed batches of whole entity-days, backing off while the recorder queue is longer than 1000. It thins the tiers, applies `drop` and the horizon, and with the takeover on removes old events, short-term statistics, recorder runs, unused attributes and unused entity ids and event types, never earlier than the recorder's own `keep_days` would have. Each step runs even if an earlier one failed, and the cleanup loops until its backlog is gone. Repack on the second Sunday of the month. Entity-days with more than 200,000 rows are processed in time slices.
- Failed entity-days are quarantined (transient database errors only after three failures), listed in the report and released with `sediment.clear_quarantine`. Three failed nightly jobs in a row raise a repair issue.
- When the profile rules, resolution or presets change, entities whose profile differs have their old days thinned again. A transient change of an entity's metadata does not.
- Ownership of the retention is also inferred from the data (old states with the takeover ticked), for protection only.
- Disabling the integration keeps the history protected until the next restart and says so.
- A job that backs off no longer blocks unloading. Unloading gives up after 30 seconds.
- Dry run, on by default for new installs: computes everything, writes `sediment/last_report.json`, raises a notification, deletes nothing. Its measured kept shares replace the reference defaults in the projection.
- Service `sediment.run_now` with a `dry_run` field.
- History importer: `tools/merge_history.py` merges recorder snapshots (read only, overlaps removed, gaps kept, thinned with the integration's codec by each day's age) into an import file, and the service `sediment.import_history` inserts it, entity by entity, only below the oldest live row. Dry run by default; refuses another schema, a non-SQLite database and an import the recorder's purge would delete. See `docs/importing.md`.
- Service `sediment.export_profile_map` and `merge_history.py --profile-map`, so the import knows the profiles that only Home Assistant sees. Without a map, entities whose rules the tool cannot evaluate are kept in full. The import marks days as thinned only for a matching map.
- The importer remembers the bound for entities without live rows per file (an interrupted import converges on re-run), seals every written column with the content hash, rejects impossible rows and unusable chain links, skips rows the nightly job would delete anyway, and accepts files from `<config>/sediment/` (never from `<config>/www`).
- Repair issue `retention_inferred` when old states make Sediment hold the recorder's purge back without a stored takeover.
- English and German translations.
- Every real run logs one INFO line at its end with the seconds spent planning, deleting, committing, waiting for the recorder, backing off and repacking, plus its rows and days. It shows where a nightly run spends its time.
- Repair issue "Sediment is falling behind": a real run ended with days older than the raw window still to thin (the recorder queue did not drain, or a step failed). The next run that finishes them clears it.

### Changed

- The history length page and the resolution page show the projected database size right above the selectors: for 1, 2, 5 and 10 years at the current resolution, and for Fine, Standard and Coarse at the chosen length. Before, the projection appeared only on the last page.
- The Home Assistant icon has no background tile any more, because integration icons usually sit on Home Assistant's own background. There is a variant for dark themes (`dark_icon.png`).

### Fixed

- The README showed a broken icon and a broken license badge on the HACS page. HACS shows the README inside Home Assistant, where relative image and link paths do not resolve. The icon, the license link and the docs link are absolute now, and the HACS check in CI fails on a relative target.
- The import tool `tools/merge_history.py` said it runs on Python 3.10, but the integration's code it loads needs Python 3.14. The tool now says so, and the documentation shows how to run it in Home Assistant's container image. The documentation also names the second way to let the import run: `auto_purge: false` in the recorder's YAML, with Sediment's thinning still in dry run.
- `sensor.sediment_projected_size` showed 12 to 15 GB instead of about 12 after each restart until the next nightly job. The projection was computed while Home Assistant was still starting and entities had no state yet, so many of them were classified wrong. Now the nightly job computes it and Sediment keeps it across restarts. A reload after an options change computes it again. The dry-run report and the sensor show the same value.
- A database error could leave a run hanging until the next restart, and every later night logged "Sediment job already running". This happened when the recorder could not save its own pending rows right before a Sediment step, for example with a full disk. The run or import now ends as failed, and the next one can start.
- After a real run, Sediment counted the days left to thin outside the recorder's database executor, and Home Assistant logged a warning about it.
- Home Assistant 2026.12 (SQLAlchemy 2.1) logged an SQLAlchemy warning about the query for unused attribute and event data rows.
