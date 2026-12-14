# Checklist: fs-data-holidays

Idea: holidays data = the rule-based public-holiday data of `date-holidays`, kept apart from all code under its own licence (CC BY-SA 3.0).

These are the open items for this repo.

- [ ] OB-0: confirm the source and its licence (date-holidays rules: ISC code, CC BY-SA 3.0 data); decide the import form (our named data with a licence object per rule set).
- [ ] OB-2: first rule sets: DE (all Laender), AT, CH, US (all states), imported from the source with attribution; the importer lives in fs-module-observance, this repo holds only data.
- [ ] Package notes (metainfo description, README, licence object) name the licence, the source and that share-alike binds the data only.
- [ ] Local corrections of rules are records in this package under the same licence, never code elsewhere.
- [ ] Cross-check the rules against a second, independently licensed source in tests (no code from it in our tree).

Prepared with the help of an AI assistant (Claude).
