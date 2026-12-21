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
