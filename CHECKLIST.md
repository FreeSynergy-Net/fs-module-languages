# Checklist: fs-module-languages

- [ ] Card LA-1 (28.12.2026), BLOCKS LANDING: the sheet reader (C10, `fs-format-fsp`) must accept the kind key `ordered_in` (the hand order of `language` rows under a `chain`; the host then adds `parent` and `rank`, see the table-kind cut) and a reference to the value kind `LanguageTag` of `fs-object-language-tag`; until it does the sheet is read by nothing.
- [ ] Card LA-2 (28.12.2026): the settings key `languages.interface` (the interface language, holds a tag) replaces `fs.shell.language`; the sheet shape has no place for a settings key yet (owner of the sheet reader), the old key is deleted in the same wave, no alias.
- [ ] Card LA-3 (28.12.2026): the language picker and the language-and-zone page of `fs-settings` read this kind (forms of the settings program, components of the core line).
- [ ] Card LA-4 (28.12.2026): the release workflow (kind module, no binary) is not added yet; add it with the first tag, pinned to the tool's accepted signer.
- [ ] Card LA-5 (28.12.2026): text objects read the person's chain as a value (C12 agreed); the pure widening of one tag stays in the text objects.
- [ ] Card LA-6 (28.12.2026): the header keys `format = "fsp/1"` and `role = "module"` of the new sheet reader are left out because the reader of the check in CI refuses them; add them with the reader switch (C10, `fs-format-fsp`).
