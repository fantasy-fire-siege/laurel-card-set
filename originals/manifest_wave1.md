# Laurel — wave one: the manifest (Laurel 1–36)

Thirty-six new cards (`own-cards.ts`, the LAUREL block, the FIRST WAVE) —
the whole of laurel's opening delivery, a full spread of the five
factions: sixteen creatures, five events, four spells, three relics, one
equipment, one enchantment and six cities. Rome: the legions march (the
Red Banner), the senate vetoes (the Empire), a second Rome drowns beneath
the harbour (the House of Nobles' Atlantis), the old religion keeps the
hills (Gaian), and the dead legions keep their standards (Dark Legion).
Three rares — the Coral Throne (a king), the Warbrand (a legendary
gladius), the Gold Laureate (the crown); everything else priced on the
curve. Set stands alone: no card asks for a second colour.

**The artwork is IN** — all thirty-six rows of the three delivery CSVs
(`arcmage_artworks_laurel_manifest.csv`, `…_batch2_manifest.csv`,
`…_batch3_manifest.csv`) arrived and are brought in. The provisional
guids are the cards' own (no ghost rows — the wave-seven lesson, held).
Brought in and printed per card-print.md; PRINT_EDITION bumped to 37.
Each file is `card-assets/new/laurel-set/<guid>.webp` (800 × 600 WEBP,
opaque), copied to `card-assets/art/<guid>.webp`, a PNG copy to
`card-assets/originals/<guid>.png`, and the face printed with
`card:render` (36 rendered). The power table runs after the batch.

## The delivery's kinds, filed to the game's types

The manifest's `kind` column filed as: **person and creature → Creature**
(the aquilifer, the senator, the skeletons), **place → City** (six of
them — two Empire, three House of Nobles, one Dark Legion), **event →
Event**, **spell → Spell**, **relic → Relic** — except the Warbrand,
which prints as EQUIPMENT (a gladius is carried; `Equip: Bearer …`),
**enchantment → Enchantment** (the Root-Prison, a curse). The `realm`
column carried the factions' own names and filed unchanged.

| # | Card | GUID (provisional) | Type |
|---|------|------|------|
| 1 | The Iron Testudo | `5dbddd1c-9723-458e-afab-8c73ae4b71f3` | Event (Red Banner) |
| 2 | The Eagle Bearer | `ea3863e5-ee10-4eef-8f48-4e5bf59a131b` | Creature (Red Banner) |
| 3 | The Ballista at Dawn | `dd2e83e4-5cbd-4961-aa07-4d95cd44f8b6` | Event (Red Banner) |
| 4 | The Senator's Address | `c71e3fb6-6a45-47d3-b897-2d0c4907bfc8` | Creature (Empire) |
| 5 | The Wax Tablets | `cb70d8d4-c95c-475a-987c-6b273d76dfbd` | Event (Empire) |
| 6 | The Laurel Crown | `feb928b3-24a3-4152-b607-33bf8251a135` | Event (Empire) |
| 7 | The Pearl Court | `99967fc0-8e0a-442d-b2d0-6830bf0211f7` | City (House of Nobles) |
| 8 | The Envoy at the Quay | `42298707-7ff3-4cad-8c60-f2f48d017c10` | Creature (House of Nobles) |
| 9 | The Grove Council | `bb634978-3ba8-41fd-9144-f38f1d1e3c34` | Event (Gaian) |
| 10 | The Chieftain's Torc | `9c113c7c-0e4a-431e-942c-ca3d7cb46ea7` | Creature (Gaian) |
| 11 | The Rusted Century | `c399a753-4ad8-412b-adf5-6138e25abec4` | Creature (Dark Legion) |
| 12 | The Standard Remembers | `61aa548e-7b3c-4a11-aa53-85f7a343312c` | Creature (Dark Legion) |
| 13 | The Night Watch | `3f875b08-8bc7-4e31-893d-bddb74395895` | Creature (Red Banner) |
| 14 | The Ash Road | `d79a4cc0-7879-467c-8ee1-af8f4c3f03b3` | Creature (Red Banner) |
| 15 | The Midnight Senator | `39dd4dfe-ad8c-4fcf-9c9e-9b373adc73c8` | Creature (Empire) |
| 16 | The Shadowed Throne | `3984d8fb-6032-45f7-a989-ac7d39a5b6ab` | City (Empire) |
| 17 | The Drowned Forum | `8032d848-e307-4b2a-b2b7-04bf2701cf3b` | City (House of Nobles) |
| 18 | The Coral Throne | `18687d29-7205-4f25-842a-bc7af8c12999` | Creature (House of Nobles) |
| 19 | The Trident of the Deep | `c8d92385-2cdc-4859-a66d-0afabbf19f3e` | Creature (House of Nobles) |
| 20 | The Antler Whisper | `4ba821aa-fbfd-4513-9709-d00e7f5f38f2` | Creature (Gaian) |
| 21 | The Raven Circle | `4c419e2a-334b-4026-83fe-38e2743c496b` | Creature (Gaian) |
| 22 | The Dead March | `9637e5a8-223e-4f50-9d4f-779e04b8336b` | Creature (Dark Legion) |
| 23 | The Bone Standard | `0a3c24b9-1393-429f-9272-d3c463f736e6` | Creature (Dark Legion) |
| 24 | The Emperor's Debt | `ef16b250-fe09-44e7-8a0d-b1a99b8d8358` | Creature (Dark Legion) |
| 25 | The Warbrand | `9e5e8046-9943-427f-b0ff-6b2969ff7381` | Relic — Equipment (Red Banner) |
| 26 | Break the Gate | `36b473f8-4bec-4d4c-b7da-0e9d9b5b4b59` | Spell (Red Banner) |
| 27 | The Voice of Veto | `75c4759b-a2f3-4dd8-a9a7-e55b33d3cdcb` | Spell (Empire) |
| 28 | The Eternal Forum | `ec9dd2b3-3559-4992-9469-75991b8c0d76` | City (Empire) |
| 29 | The Gold Laureate | `5a1710cf-c443-4177-8bc3-a5c627a2028c` | Relic (Empire) |
| 30 | Nereia, the Drowned Capital | `c72de0a2-2848-42a8-aeb8-28071c928433` | City (House of Nobles) |
| 31 | The Pearl of the Tides | `fbf2e62e-21f5-4b03-b0e8-b254d3bfd591` | Relic (House of Nobles) |
| 32 | The Pulling Deep | `91e42ab0-6b7f-451f-9788-bb0085c3c7ee` | Spell (House of Nobles) |
| 33 | The Root-Prison | `88a516b0-24fb-4359-b7a3-8f641864523c` | Enchantment (Gaian) |
| 34 | The Heartwood Chalice | `fbfd0410-e6a0-4b49-bac0-c7f318941d2d` | Relic (Gaian) |
| 35 | The Pale Wind | `6770b8b5-db38-4a81-8f36-2e9d37fa7ea5` | Spell (Dark Legion) |
| 36 | The Nine Gates Below | `225f24f5-c5da-46ca-9334-494bb9c98ebc` | City (Dark Legion) |

## The cities' bonuses — no two of a faction the same

The pool's cities (Vanilla's among them) hold every bonus line in some
variant, so the six laurel cities took the variants their faction did
not hold: the Shadowed Throne taxes the raid's first cast of the day
(2 more — the Empire held only the 1), the Eternal Forum raises 2 at
each dusk (the Empire held the 1), the Pearl Court admits at most 2
attackers, the Drowned Forum raises 2 at each dusk (the House of Nobles
held neither), Nereia's defence spells strike 1 harder, and the Nine
Gates burn 3 into whatever lands on them (the Dark Legion held 1 and 2).
