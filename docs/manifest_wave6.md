# Laurel — wave six: the manifest (Laurel 80–93)

Fourteen new cards (the set repository's `cards.json`, the SIXTH WAVE —
the first wave born in the repository, not `own-cards.ts`): three
Empire, three Red Banner, four House of Nobles, two Gaian, two Dark
Legion — four creatures, three cities, three enchantments, one event,
one spell and two relics. One rare (the Shield of the Ninth — the lost
legion's last shield, a thing canonically scarce; card-design.md rule
7). The wave is the SIEGE WAVE — walls, wards and shields, every
faction's answer to the roll that grows each dawn. Laurel is
ninety-three.

**The artwork is IN** — all fourteen rows of the delivery CSV
(`arcmage_artworks_laurel_wave6_manifest.csv`) arrived and are brought
in. The delivery's provisional guids are the cards' own (the wave-four
rule; no ghost rows). Each file is an 800 × 600 WEBP, copied to
`art/<guid>.webp` and kept in `originals/` (the wave artwork and the
prompts ride with the set since the sets became repositories). The
faces printed with `npm run render` (93 rendered; the plain panels of
52 retired guids deleted from `print/laurel/`). PRINT_EDITION bumped
to 41. The power table runs after the batch.

The delivery's `kind` column said person/place/enchantment/relic —
filed as before: person → Creature, place → City, relic → Relic. The
six enchantment rows went where the design put them: the Pearl
Bulwark, the Sanctuary Dome and the Bone Palisade stay enchantments
(boons that stay on their creature); the Warding Rite filed to Event
(the chalk ring blanks one killing spell — Shield, the Iron Testudo's
second line, standing on its own at one mana); the Covered Ford filed
to Spell (PEACE — the rearguard's day, the Red Banner's second, and
the cap of two a faction holds); the Bramble Gate filed to Creature
(the hedge that seals the gate has a body: 0/4, Bodyguard — it does
not chase; the gate's warning about a 0-attack creature rides with it,
on purpose). The `realm` column carried the factions' own names and
filed unchanged — the Consular Shield's and the Ninth's realms
notwithstanding, relics are Neutral.

The gate ran over the whole set: 93 checked, 92 ok, one ok with
warnings (the Bramble Gate's 0 attack — the hedge does not chase).

## The cities took the bonus lines their factions did not hold

The rule stands (no two cities of a faction share a line): the **Old
Rampart** brings the Empire the PALISADE — the veteran watch, the small
hands break on it; the **Tide Gate** brings the House of Nobles the
THORNS — the shell valves close across the arch, what enters pays at
the door; the **Rootfast Stones** bring the frontier the WARD — the
storm of rushes does nothing, only the dusk hit counts. The Red Banner
still keeps no city: the legions sleep in camps, not cities.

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

| # | File (`originals/…`) | Card | Prompt (the delivery's note) |
|---|---|---|---|
| 1 | `5e99cbd4-d7a5-4425-bdbc-319a0695a2c2.webp` | The Old Rampart (Empire) | ancient weathered city wall held by five veteran watchmen at dusk, braziers, far watchtower lights answering; defensive wall flavour. |
| 2 | `53e6c555-5070-4906-8616-4eeecd72892a.webp` | The Warding Rite (Empire) | veiled priestess completes an unbroken chalk warding ring around temple doors, shadows stopped at the line, acolyte candles; protection flavour. |
| 3 | `75b835e4-ed79-46cf-af75-4d58bd7814d8.webp` | The Consular Shield (Neutral) | great hammered bronze shield with laurel rim upright on a felt stand in a stone armoury shrine, lamplight, folded linen cloth; equipment/protection flavour. |
| 4 | `34d45954-274c-4fef-b3e6-0dc8d8fb6390.webp` | The Testudo Close (Red Banner) | legion company locks shields into a continuous roof, practice shafts glancing off, dust and eagle pole; damage-prevention flavour. |
| 5 | `d7845f82-3ba7-4127-9baf-9d2d6816e3af.webp` | The Sleepless Watch (Red Banner) | lone sentry awake on the night palisade gate tower, two braziers, sleeping camp and mist below, owl crossing the moon; vigilance flavour. |
| 6 | `8ac2baf7-3437-48d6-83f3-90f8567825a7.webp` | The Covered Ford (Red Banner) | rearguard shield line braced in a river ford at first light while the supply column crosses safely through mist; rear-guard flavour. |
| 7 | `781deb60-2317-4041-ace8-ec78f14f48c2.webp` | The Pearl Bulwark (House of Nobles) | fishman guard waist-deep, finned arms on a standing wall of woven pearl-light, green current parting around it, fish-body shadow below; barrier flavour. |
| 8 | `8cb72d39-c1b5-420d-89b2-4ac8d4248ebd.webp` | The Tide Gate (House of Nobles) | two colossal abalone shell-valve gates closing across the harbour arch, fish-person teams hauling bronze chains, pearl rim lamps kindling; gate/fortification flavour. |
| 9 | `853d32df-4dc3-4009-ad3c-014a7e2fc9a4.webp` | The Sanctuary Dome (House of Nobles) | translucent pearl-light dome over a calm nacre pavilion while churned storm water slides harmlessly around it, warm golden interior; hexproof/shelter flavour. |
| 10 | `f2457931-ef43-4377-b4c6-c776891c1188.webp` | The Nurse of the Shoal (House of Nobles) | fishwoman healer in a kelp ward lifts one small fry in cupped hands, rows of glowing bed-pearls receding, pearl salve pot; healing flavour. |
| 11 | `5002b636-9772-462f-b44c-e97dc5013073.webp` | The Bramble Gate (Gaian) | living hawthorn hedge seals an old stone gate arch, wool ties and milk-honey dish, robin, open deer path left; blocker flavour. |
| 12 | `63a6ea8b-42b2-4fae-91e3-c77acdf075b0.webp` | The Rootfast Stones (Gaian) | five standing stones gripped immovable by enormous roots while wind whips the birches around them, storm light, calm centre; toughness flavour. |
| 13 | `7c6bdb00-a83d-4373-82b8-c14330c986f1.webp` | The Bone Palisade (Dark Legion) | palisade of lashed rusted legion shields and bone posts around the night camp, witchfire lanterns, skeleton sentries in the gaps; fortification flavour. |
| 14 | `73d30201-fe6d-49b9-b9ff-71ff6262eb9c.webp` | The Shield of the Ninth (Neutral) | lost legion's last shield planted upright in a barrow, roots gripping its rim, one old spear-scar, witchfire dish, small bones in a neat row; unbreakable relic flavour. |

## The delivery's second take — the Nurse of the Shoal, v2

The Nurse's artwork was delivered a second time (same guid, v2): an
armoured seafolk nurse in a yew-lined canal, the smallest fry cupped
in both hands, a bowl of pearl salve on the ledge, the small fish
schooling close. The first take — the crowned nurse among the
bed-pearls — stays in the wave zip; the v2 is the one copied and
printed.
