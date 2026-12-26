# Checklist: fs-data-holidays

Idea: holidays data = the rule-based public-holiday data of `date-holidays`, kept apart from all code under its own licence (CC BY-SA 3.0).

These are the open items for this repo.

- [ ] Scan the per-file attribution headers of the countries we import (DE, AT, CH, US) and keep each file's own attribution line with it; no per-file licence line was found in these four.
- [ ] Decision (strategy, 14.12.2026): the package stays on CC BY-SA 3.0 as the upstream README says; NOTICE.md names both upstream statements (README 3.0, LICENSE 4.0 for `holidays.yaml`). A note to upstream about the inconsistency is low priority.
- [ ] OB-0: resolve the licence conflict in the source: README says CC BY-SA 3.0 for `holidays.json` and `data/countries/*.yaml`, LICENSE says CC BY-SA 4.0 for `holidays.yaml` and lists CC BY-SA 3.0 attributions. Ask upstream (a request from the person's own profile, never from the bot) and scan the per-file headers of the countries we import; until answered nothing is imported. Then decide the import form (our named data with a licence object per rule set).
- [ ] OB-2: first rule sets: DE (all Laender), AT, CH, US (all states), imported from the source with attribution; the importer lives in fs-module-observance, this repo holds only data.
- [ ] Package notes (metainfo description, README, licence object) name the licence, the source and that share-alike binds the data only.
- [ ] Local corrections of rules are records in this package under the same licence, never code elsewhere.
- [ ] Cross-check the rules against a second, independently licensed source in tests (no code from it in our tree).

Prepared with the help of an AI assistant (Claude).
- [ ] 21.12. Cross-check rules against a second independent source · Tests compare with a second, independently licensed source; no code from it enters our tree
- [ ] 21.12. Import first rule sets DE, AT, CH, US · All German states, Austria, Swiss cantons and US states, imported with attribution; the importer lives in fs-module-observance, this repo holds data only
- [ ] 21.12. Keep the package on CC BY-SA 3.0 · Recorded decision of 14.12.2026: the README licence wins and NOTICE.md names both upstream statements; the checkbox is still unticked (decision needed)
- [ ] 21.12. Package notes name licence and source · Metainfo description, README and licence object must name the licence, the source and that share-alike binds the data only
- [ ] 21.12. Resolve the licence conflict with upstream · README says CC BY-SA 3.0, LICENSE says CC BY-SA 4.0 for holidays.yaml; ask upstream from a personal profile, never from the bot; nothing is imported until answered
- [ ] 21.12. Scan per-file attribution headers of imported countries · Check the DE, AT, CH and US data files for their own attribution lines and keep each one with its file, because none was found in these four
- [ ] 26.12. Source records of the holiday data (cards moved here from the home paper of the data repositories; one record per source of the kind `holiday-list` or `wikidata-fetch` in `kinds/holidays.toml`, each with its `source-licence` record of the observance module; the licence is the SPDX id AS STATED by the source; the activation needs the permission `change-repositories` and a Person stamp):
  1. OpenHolidays: per-year lists, bulk CSV and web API; ODbL 1.0; status inactive; reason: database share-alike and attribution duties, German Laender coverage not verified.
  2. Wikidata: holiday items via a fetch step; CC0; status inactive; reason: needs the fetch step and a mapping.
  3. Nager.Date: per-year lists, web API; code MIT, data licence NOT stated; status inactive; reason: data licence unclear (the classifier says unstated).
  4. `heca` / `heca-lib` (crates, MIT per search): Hebrew calendar and holidays; candidate, inactive; reason: maintenance not verified; Hebrew dates already come from `icu_calendar`.
  5. Islamic dates: no verified source, no record; later an own curated data package (`Announced` dates stay "expected").
  6. No record needed, listed for the record only: `computus` (Easter, MIT) and `icu_calendar` (Unicode licence) are used directly as libraries; the rules of `date-holidays` (this package) stay a package, not a record.
- [ ] 26.12. Rules for all source records: https only, to the host named on the record; parse limits are data; a remote fetch never names the person's tradition or exact subdivision (whole regions or packaged data, filtered locally); an unknown or conflicting licence means inactive; the source repository is shown on each imported record.
- [ ] 26.12. `kinds/holidays.toml` is read by the `parse_entries` of fs-module-repositories; the package that carries it must be signed and installed before a person can add a record of these kinds (provenance Ours); the entry for map sources lives in fs-data-map-sources (empty repo: needs its first commit).
- [ ] 26.12. Foreign unsigned data needs a size and a record ceiling as data (in the kind entry or in the format reader of `holiday-list` and `wikidata-items`): the longest list, the most records per year, the longest text; until then no source of these kinds is activated. The host must refuse `signature-required = false` from any package that is not ours (card for the host; a kind name is global, so a name like `wikidata-fetch` says what it fetches).
