# Portuguese (Brazil) Dictionary: quest data

Portuguese (Brazil) quest text bundled in this dictionary pack, in the same shape as
Dictionary-DE's QuestData: explicitly selected source-reference libraries
(`WordHunterWoW_QuestSources`), never merged into native quest buckets, plus
Native Classic bucket: 4426 records from pfQuest 104f35678ca39ab1fb78b655f815cc7016f5e0c8 `db/ptBR/quests.lua` (18 Lua chunks; 1694 excluded fields/records); Classic texts are seeded into the Forever bucket as an explicit compatibility fallback (no native Forever captures for this locale yet).

Reference libraries in this pack:

- `multilanguage-classic-master`: 5121 records from https://github.com/rubenzantingh/MultiLanguage@949eae38ce2764df383a40f272308fb5e2e6ffa8 `Database/Quests/ptBR.lua` (21 Lua chunks)
- `multilanguage-tbc`: 6564 records from https://github.com/rubenzantingh/MultiLanguage@fe999319f2c9c4c3cdd1bc60c8ae711c079b175f `Database/Quests/ptBR.lua` (27 Lua chunks)
- `multilanguage-retail`: 42352 records from https://github.com/rubenzantingh/MultiLanguage-pt@52fda61225db1b2344608ac656473837a1d1e064 `Database/Quests/quests.lua` (170 Lua chunks)
- `multilanguage-mop-classic`: 13817 records from https://github.com/rubenzantingh/MultiLanguage-pt@ae341efb9eff332d7a3a7e94ffac12d44f1773d0 `Database/Quests/quests.lua` (56 Lua chunks)
- `multilanguage-wrath`: 8735 records from https://github.com/rubenzantingh/MultiLanguage-pt@61b73503946c4a79234214d62e3ad5c0648155a2 `Database/quests.lua` (35 Lua chunks)
- `multilanguage-cata`: 11413 records from https://github.com/rubenzantingh/MultiLanguage-pt@0f70c3433573d04cacee6977f6374eba0d45edf9 `Database/Quests/quests.lua` (46 Lua chunks)

Objective text is `sourceObjective` (unverified source
field) unless the bundled Classic corpus corroborates the exact text.

Chunks are flavor/version guarded (Retail library only on Retail clients, TBC
only on 2.x, MoP Classic only on 5.x, Classic master on any non-Retail client),
hold at most 250 records, and load in the order listed in the `.toc` files.
Exact source revisions, SHA-256 hashes, record counts and exclusion lists are in
`source-manifest.json`. See `NOTICE` for licensing and provenance.
