# Laurel — wave three: the manifest (Laurel 37–49)

Thirteen new cards (`own-cards.ts`, the LAUREL block, the THIRD WAVE):
four Empire, three Red Banner, two House of Nobles, two Gaian, two Dark
Legion — eight creatures, three events, two decrees (Legendary
Effects), one relic, one equipment, one enchantment. Two rares (the
Last Consul — the leader who picked up the empty crown; the Hollow
Decree — the dead garrison's lasting rite). Set stands alone: no card
asks for a second colour.

**The artwork is IN** — all thirteen rows of the delivery CSV
(`arcmage_artworks_laurel_wave3_manifest.csv`) arrived and are brought
in. The guids are the cards' own (no ghost rows). Brought in and
printed per card-print.md; each file is
`card-assets/new/laurel-set/<guid>.webp` (800 × 600 WEBP, opaque),
copied to `card-assets/art/<guid>.webp`, a PNG copy to
`card-assets/originals/<guid>.png`, and the faces printed with
`card:render` (13 rendered). The power table runs after the batch.

## Style (every prompt starts from this)

> Painterly fantasy card art in the style of classical historical
> illustration — oil-painting brushwork, muted earth tones, one strong
> warm light source, cinematic composition, quiet and epic. No text,
> no letters, no numbers, no border, no frame, no signature. Landscape
> 800 × 600.

Faction palettes: **Empire** marble, ivory, purple drape, lamplight;
**Red Banner** crimson tunics, bronze helmets, eagle standards, dust;
**House of Nobles** pearl, coral pink, teal water, sunken marble;
**Gaian** moss green, mist, silver birch, mossy stone; **Dark Legion**
bone white, rusted bronze, cold moonlight, witchfire green.

## The batch

| # | File (`new/laurel-set/…`) | Card | Prompt |
|---|---|---|---|
| 1 | `e1dae67e-76db-40a1-91df-9dd0cc56ce29.webp` | The Recruiting Sergeant (Empire) | A Roman recruiting sergeant at a rough wooden table in a marble forum at midday, quill, ledger and bronze inkwell before him, a nervous young recruit in a plain tunic standing at the mark, lamplight shafts from the colonnade. Empire palette. |
| 2 | `1ecdc60c-f653-45b4-8e11-9b7d86644b1a.webp` | The Governor's Writ (Empire) | A stern provincial governor on a stone dais holding up an unrolled wax-sealed imperial decree, red ribbon and lead seal, a legate listening below the steps, cold marble hall, hard morning light. Empire palette. |
| 3 | `6fc18c8b-1833-412e-a479-024aed42b96d.webp` | The Paved Roads (Empire) | A paved Roman road running dead straight over rolling hills toward a distant city under a golden dusk sky, milestone stones, a lone courier on horseback far off, long violet shadows. Empire palette. |
| 4 | `bce098d7-3748-4ff0-bc22-36d9974f9d04.webp` | The Last Consul (Empire, rare) | A weathered grey-bearded senator in a worn, patched toga lifting a golden laurel crown from the steps of an empty marble throne, dust in the single beam of dawn light, nobody else in the vast hall. Empire palette. |
| 5 | `f79954ad-3c4f-4ed9-a872-ef12cfff12a2.webp` | The Wall of Shields (Red Banner) | A legionary testudo seen from the side — three ranks of rectangular shields locked into a moving wall, crimson tunics beneath, dust and low sun glare on bronze rims. Red Banner palette. |
| 6 | `393287d9-9cfc-4926-87e1-70560e4d61bf.webp` | The Legion's Pay Chest (Red Banner relic) | An open iron-banded legion pay chest overflowing with bronze and silver coins on a camp table beside a tall eagle standard, a standard-bearer's gauntleted hand reaching in, dusk campfires behind. Red Banner palette. |
| 7 | `f0334eb1-d0b3-4568-9240-7d3dca146b90.webp` | The Charging Standard (Red Banner) | A Roman standard-bearer charging straight at the viewer with the eagle standard high, cloak snapping, the legion's shields surging out of the mist behind him, dust and morning haze. Red Banner palette. |
| 8 | `23f56be7-2d0f-43de-b9f1-656f33b65c09.webp` | The Harbour Bells (House of Nobles) | A sunken harbour at dusk — three bronze bells mounted on coral-encrusted poles above still teal water, pearl lanterns below the surface, marble columns leaning into the sea. House of Nobles palette. |
| 9 | `a2c52ee9-394b-4f25-a14d-c47b7773a734.webp` | The Coral Diadem (House of Nobles equipment) | A slender crown woven of pink coral branches and grey pearls resting on a barnacled stone of the reef, anemones around it, caustic light rippling over it from the water above. House of Nobles palette. |
| 10 | `f46b21c3-674b-434d-a559-e4f7a32f1c6a.webp` | The Elder Grove (Gaian) | An enormous ancient oak with a solemn weathered face in the bark, mossy shoulders like an old man's, mist between the silver birches around it, a shaft of grey-green morning light. Gaian palette. |
| 11 | `d423c5ce-1e82-4139-aaa1-17a54c2b1c62.webp` | The Migrating Herds (Gaian) | Herds of stags crossing a misty green valley at dawn in long files, leaning standing stones in the tall grass, breath steaming, the herd stretching to the horizon. Gaian palette. |
| 12 | `bc010f06-77ef-493a-a427-3684d8e43140.webp` | The Second Grave (Dark Legion) | A skeleton legionary in rusted bronze kneeling at a second grave marker in a moonlit marching camp, helmet beside the mound, cold blue moonlight and one witchfire lantern. Dark Legion palette. |
| 13 | `92430c9f-58ac-4945-9a89-937adf43a973.webp` | The Hollow Decree (Dark Legion, rare) | A city wall at night manned by a garrison of skeletons in rusted bronze, a long decree scroll nailed to the stone beside a green witchfire brazier, a green-tinged moon over the battlements. Dark Legion palette. |

## The rework — the Harbour Bells, the defender hybrid

The Bells rang for one week only (the token is the attacker's; a
defending week found no use in them — `siegeNoUse`). They ring both
ways now, the Narrow Strait's pattern: **Put a 1/1 Seafolk token onto
your board. / Your castle gains 1 defence.** — one bell calls the
muster, one warns the watch. Cost and rarity stand (2, common); the
face re-printed, PRINT_EDITION rides.
