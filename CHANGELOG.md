# Changelog

Notable changes land here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## 0.1.0 - 2026-12-20

First stable release. Home Assistant deletes the detailed history of your sensors after 10 days. Sediment keeps a smaller version of it for years. History, logbook and energy keep working.

- Thins old recorder rows in tiers by age: 15 minutes up to 6 months, 1 hour up to 2 years, then 6 hours up to the history length you choose (1, 2, 5, 10 years or custom).
- Keeps spikes, steps, every state change of binary and enum entities, and the edges of `unavailable` gaps. Counters keep both ends of every bucket and every reset, so deltas stay exact.
- Profiles per entity (`keep`, `default`, `coarse`, `drop`), assigned by rules on entity id, domain, device class or integration.
- Shows the projected database size before you save, plus two sensors with the current and the projected size.
- Starts in dry run on a new install: nothing is deleted, and a report shows what would happen.
- Optional takeover of the recorder's purge. Checks the database and the recorder at every start. If something differs, it raises a repair issue and changes nothing.
- Nightly job at 04:30 in small batches, backing off while the recorder is busy. Repack on the second Sunday of the month. Service `sediment.run_now` runs it once.
- History importer for recorder snapshots (`tools/merge_history.py`, see `docs/importing.md`).
- English and German.

Only SQLite is supported. Back up the database before the first real run.
