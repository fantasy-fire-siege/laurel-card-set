# Laurel — wave four: the manifest (Laurel 53–66)

Fourteen new cards (`own-cards.ts`, the LAUREL block, the FOURTH WAVE):
three Empire, three Red Banner, three House of Nobles, three Gaian, two
Dark Legion — nine creatures, four enchantments, one city. One rare (the
Seal of the Legion — the roll's seal). Set stands alone: no card asks
for a second colour.

**The artwork is IN** — all fourteen rows of the delivery CSV
(`arcmage_artworks_laurel_wave4_manifest.csv`) arrived and are brought
in. The guids are the cards' own (no ghost rows). Each file is
`card-assets/new/laurel-set/<guid>.webp` (800 × 600 WEBP, opaque),
copied to `card-assets/art/<guid>.webp`, a PNG copy to
`card-assets/originals/<guid>.png`, and the faces printed with
`card:render --card` (14 rendered; the Messed Up God's face re-rendered
beside them — its artwork had reached `art/` without ever landing in
this folder, and now sits here too). PRINT_EDITION rides at 39. The
power table runs after the batch.

## The delivery's kinds, filed to the game's types

The manifest's `kind` column filed as: **person and creature →
Creature** (the augur, the accuser, the clerk, the oracle, the registrar,
the stag), **place → City** (the Standing Vote — the frontier's second),
**enchantment → Enchantment** (the Dream, the Truce, the Dowry, the
Rookery Vote), **relic → Relic** — except the Seal of the Legion, which
is a relic as filed. The `realm` column carried the factions' own names
and filed unchanged.

## Style (every prompt started from this)

> Painterly fantasy card art in the style of classical historical
> illustration — oil-painting brushwork, muted earth tones, one strong
> warm light source, cinematic composition, quiet and epic. No text,
> no letters, no numbers, no border, no frame, no signature. Landscape
> 800 × 600.

Faction palettes: **Empire** marble, ivory, purple drape, lamplight;
**Red Banner** crimson tunics, bronze helmets, eagle standards, dust;
**House of Nobles** pearl, coral pink, teal water, sunken marble; the fish-people are ANIME-LIKE and humanoid — fish faces, scaled torsos and fish legs (mermaids with tails are one variation among many: mermen, deep-sea folk, fin-eared courtiers) — the varied branches of a sunken Atlantis, never one-note mermaids;
**Gaian** moss green, mist, silver birch, mossy stone; **Dark Legion**
bone white, rusted bronze, cold moonlight, witchfire green.

## The batch

| # | File (`new/laurel-set/…`) | Card | Prompt (the delivery's note) |
|---|---|---|---|
| 1 | `96e92d39-ee34-4f6d-90fb-339e5eabbd67.webp` | The Omen Birds (Empire) | Empire: augur on the Capitoline terrace at dawn reads the flight of white birds with raised lituus, brazier, clerks waiting. |
| 2 | `9648bc22-1313-4165-8ec8-6280c3033c34.webp` | The Silent Accuser (Empire) | Empire: hooded woman steps from shadow holding up a blank hinged wax tablet toward a passing magistrate, senate corridor at dusk. |
| 3 | `e5a9c1d7-3d01-4b72-9ba8-24077c1d5d53.webp` | The Dream of the City (Empire) | Empire: general asleep in a lamplit campaign tent, translucent vision of a crowned goddess over a seven-hill city through the tent flap. |
| 4 | `9518cb0d-670d-41c6-95cb-c10032a47338.webp` | The Centurion's Vigil (Red Banner) | Red Banner: centurion with transverse crest alone on the night palisade walk, watchfires below, one far answering fire, owl and moon. |
| 5 | `5c99b0f1-3f30-41dc-ac51-93db39f11160.webp` | The Uneasy Truce (Red Banner) | Red Banner: legate and fur-cloaked king crouch over a straight furrow line at dawn fog, sword driving the line, two banner groups waiting. |
| 6 | `81871be2-fc63-4634-8556-63ff1c9f0579.webp` | The Muster Scroll (Red Banner) | Red Banner: grey clerk on a timber platform reads the long blank muster scroll, ten silent ranks in blue mist below, one torch. |
| 7 | `095412c4-5cf3-4cb4-964d-23a432791354.webp` | The Embassy Below (House of Nobles) | House of Nobles: Roman ambassador in a pearl-glass diving bell lowered toward the drowned capital, two merfolk honor guards rising with coral lanterns. |
| 8 | `3785e74f-de3c-4d01-90f6-9466e6657b94.webp` | The Salt Oracle (House of Nobles) | House of Nobles: blind one-piece merfolk oracle casts pearls on a nacre map table, three settle on the deep water, courtier watches. |
| 9 | `d3abc17c-17a6-4c09-a428-8dc272d82d27.webp` | The Dowry of Pearls (House of Nobles) | House of Nobles: two merfolk magistrates exchange a pearl coffer across a bronze table, balance holds one great pearl against gold, scribes beyond. |
| 10 | `c06041ed-41bc-4a85-bc13-bae980c7020f.webp` | The Rookery Vote (Gaian) | Gaian: elf druid with antler crown arms open, rooks all settling on the left antler only, elders at the treeline, one canopy light shaft. |
| 11 | `044893bb-6740-4977-ab81-b37b7fe8d880.webp` | The Mist Messenger (Gaian) | Gaian: red stag with a mist-and-rowan collar carries a leaf-wrapped bundle, one forefoot raised, fog valley below, leaning stones behind. |
| 12 | `1b1d1900-a8e4-457e-bb74-504c89acbe2d.webp` | The Standing Vote (Gaian) | Gaian: elders file past a centre stone placing white quartz pebbles, pile leaning clearly north, keeper with bowl, rain just ended. |
| 13 | `5d1a05fc-c3b5-448d-9910-0b799e60b459.webp` | The Census of Bone (Dark Legion) | Dark Legion: skeleton registrar counts skulls into rows of nine by witchfire lantern, knucklebone abacus aside, helmet racks in dark. |
| 14 | `c156733d-8f24-4093-b0d6-06ff900ccd65.webp` | The Seal of the Legion (Dark Legion) | Dark Legion: great bronze eagle seal pressed into black wax on pale vellum, skeletal hand lifting it, witchfire brazier, blank sheets stacked. |

## The replacement — the Dowry of Pearls, v2

The Dowry of Pearls' artwork was delivered a second time (same guid,
v2 — `new/laurel-set/d3abc17c-17a6-4c09-a428-8dc272d82d27.webp`, the
800 × 600 WEBP): two crowned merfolk magistrates in silver armour
exchange the pearl coffer across the bronze table, the great pearl
balanced against gold on the scales above, the scribes at the table's
ends — the delivery note, drawn. Art and PNG original copied, the face
re-printed with `--card`; PRINT_EDITION rides.

**And v3 replaced THAT** (delivered as `d3abc17c-…-2.webp`): two
fin-crested fish-faced magistrates — scaled torsos, fish legs, no
human faces — exchange the pearl coffer across the bronze table, the
great pearl on it under the scales, the scribes at the side desks.
The fish-people canon (docs/FACTIONS.md), drawn. Same guid, brought
in and re-printed; PRINT_EDITION rides.

## Addendum — Faction Drain's face

The mana batch's new card (**Faction Drain**, Power Creep, House of
Nobles — card-script.md 0.74) got its artwork from the same delivery,
arriving under its own guid `3361f71e-d7b4-4b23-bb1f-a6e88961d083`
(the CSV does not list it). Filed to the card: it is brought in as
`new/laurel-set/3d90f7c2-58e4-4a67-9f21-0b84ae6d1c55.webp` (the card's
guid — 800 × 600 WEBP, opaque), copied to `art/` and `originals/`, and
the face is printed. **v2 REPLACED it the same day** (the delivery's
first read was a drowned-court queen — off-subject): a hooded figure
pouring a glowing stream from one golden vessel into another over the
fire, one vessel cracked — the drain, the refused spell's power
siphoned into the caster's keeping, the debt landing at the next dawn.
Same guid, art and PNG original copied, the face re-printed with
`--card`; PRINT_EDITION rides.

## The rider — the Seal raises its own

The Seal's press raises SOLDIERS now (the legion's own troops, not the
bare congregation): Use: Put two 1/1 Soldier tokens onto your board.
The face re-printed; PRINT_EDITION rides.
