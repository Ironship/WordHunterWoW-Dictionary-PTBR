# QuestData generation

Generated 2026-12-20 by the maintainer-local generator `build_questdata.py`
(same pattern as Dictionary-DE's QuestData/Tools: pinned inputs are verified by
SHA-256 against `source-manifest.json`, the generator only reads them).

Inputs: MultiLanguage quest lua files per edition/locale (see the manifest for
repository, revision, path and SHA-256 of every source file) and, for the native
Classic bucket, pfQuest `db/<locale>/quests.lua` at the pinned commit.
Rules: developer/test records and fields, fields identical to the English
counterpart, and unresolved `$` controls are excluded per field (listed in the
manifest); objective text is `sourceObjective` unless the bundled pfQuest
Classic corpus corroborates the exact text; scalar `<name>/<class>/<race>`
placeholders (localized spellings) become `{name}/{class}/{race}`; chunks hold
at most 250 records and are flavor/version guarded like Dictionary-DE's.
