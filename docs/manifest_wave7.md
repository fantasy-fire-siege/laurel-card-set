# Laurel — wave seven: the manifest (Laurel 94–107)

Fourteen new cards (the set repository's `cards.json`, the SEVENTH
WAVE — the answer wave): three Empire, three Red Banner, three House
of Nobles, two Gaian, three Dark Legion — ten spells, four events. One rare (the Census Wind — the mass rite's wind, the
multicast bounce). No creatures: this is the wave's point — every
faction's ANSWERS, priced on the curve the rework set (card-design.md
1.8), born at it. Laurel is one hundred and seven.

**The artwork is IN** — all fourteen rows of the delivery CSV
(`arcmage_artworks_laurel_wave7_manifest.csv`) arrived and are brought
in. The delivery's provisional guids are the cards' own (the wave-four
rule; no ghost rows). Each file is an 800 × 600 WEBP, copied to
`art/<guid>.webp` and kept in `originals/`. The faces printed with
`npm run render`. PRINT_EDITION bumped to 44. The power table runs
once over the curve rework and this wave together, after the landing.

The delivery's `kind` column said spell/enchantment — filed as
before: spell → Spell or Event (the mass answers are Events, the
Iron Rain, the Undertow Pull, the Census Wind and the Hollow Muster
among them; the targeted tools stay Spells), the one enchantment row
stays an Enchantment (the Purple Veil — a boon on its creature). Two
filings worth recording: the **Rust Wind** carried "artifact-hate"
flavour — the script holds no relic removal, so it files to the
nearest answer the grammar has, the BREAK ("Destroy every enemy
enchantment on target creature" — never an equipment); the **Census
Wind** and the **Hollow Muster** carried mass-bounce and army-return
flavour — the set's own convention for mass effects is MULTICAST (the
Second Summons' mass rite), so the wind takes the multicast bounce and
the muster takes the single return — and the ranks that answer swell (+1/+1 for the day; a spell cannot target a fallen and a standing one, so the counter became the host). The `realm` column
filed unchanged.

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
| 1 | `0f32b848-40e7-451b-85bf-b42be592c514.webp` | The Burning Edict (Empire) | blank edict scroll on an empty magistrate's desk consumes itself line by line in obedient purple flame, ash thread drifting, dimmed lamp; destroy-text flavour. |
| 2 | `011a3a0f-0fb2-4059-bf1c-856c8ec3daa8.webp` | The Census Wind (Empire) | river of blank ledger pages lifts off the bare tables of an empty marble hall and pours out the doorway in cold light; mass-bounce flavour. |
| 3 | `f2f48168-473e-4f01-be8e-f5866c4c11e4.webp` | The Purple Veil (Empire) | enormous still purple drape seals a forum gate arch floor to crown, glowing golden hem seam, two torch stands; protection flavour. |
| 4 | `3c261544-a97e-46a3-83ea-33eb882dfd45.webp` | The Iron Rain (Red Banner) | a whole volley of arrows falls in steep parallel curtains onto an empty drill field, struck shafts standing in rows, dust puffs; mass-damage flavour. |
| 5 | `20cecd0e-c412-4676-a5d6-26e385f818e5.webp` | The Dust of March (Red Banner) | golden dust cloud shaped like a passing column hangs over a bare Roman road at dusk, one crimson tassel dropped on the stones; concealment flavour. |
| 6 | `d8a80d56-fcd5-475e-9a9f-9bb046b6881c.webp` | The Signal Fires (Red Banner) | waking fire runs along a chain of seven hilltop beacon platforms at night, near fires tall, far beacons dark, misty valley; haste/pump flavour. |
| 7 | `5e92a582-3f5e-482d-a017-2b2b01aa58ef.webp` | The Undertow Pull (House of Nobles) | the whole lagoon drains seaward through the harbour arch in one glassy sheet, stranded pearls on wet steps, turning water eye at the arch; mass-return flavour. |
| 8 | `3151e2f7-12d4-49ff-b8f4-1a4042bc8fa5.webp` | The Pearl Storm (House of Nobles) | thousands of pearls spiral up a slow waterspout vortex over the sunken terraces, calm clear centre column, crown of spray; damage flavour. |
| 9 | `9ca07c76-8d6b-40f0-a930-e77a55db6c03.webp` | The Coral Verdict (House of Nobles) | coral grows fast over a bedded bronze anchor on pale sand, sealing shank, flukes and ring with pearl studs at the joins; pacify/encase flavour. |
| 10 | `91f15f4f-cee6-49fb-96f6-550bcb248111.webp` | The Green Awakening (Gaian) | a visible wave of green crosses a silver birch clearing, grass flushing emerald, twigs breaking leaf, light walking with the line; mass-regen flavour. |
| 11 | `0f1be311-c3cc-498c-8e26-adfe98fc372f.webp` | The Root Snares (Gaian) | risen roots arch into a living lattice tunnel over a forest path, weaved hoops and knuckles heaving the floor, light shaft stopped at the closed weave; tap/block flavour. |
| 12 | `7b6754b3-63b1-423d-ab00-eb294467989b.webp` | The Witchfire Column (Dark Legion) | a single still column of green witchfire stands on a moor hummock, neat scorched circle below, motes rising toward a green moon; strike flavour. |
| 13 | `575fccc5-dbd5-4361-9681-39172aacd8e1.webp` | The Rust Wind (Dark Legion) | an orange spore wind crosses racks of parade shields and cuirasses, fresh rust blooming behind it, clean racks still waiting far right; artifact-hate flavour. |
| 14 | `0e5317d8-99e2-4d9e-a441-92e7222d6081.webp` | The Hollow Muster (Dark Legion) | rectangular earth beds breathe along glowing green seams before the muster arrives, stones trembling off the mounds, mist in furrows; army-return flavour. |

## The reworks — the wave's riders (the same week)

- **The Coral Verdict** takes the mass rite: Freeze target creature. /
  Multicast (the Second Summons' convention; PR #8).
- **The Signal Fires** files to Spell and answers for the defender now —
  the beacon chain wakes the wall and wards the watchman: Your castle
  gains 2 defence. / Shield target creature. (was the overrun boon).
- **The Witchfire Column** holds what it touches — Freeze target
  creature. / Multicast, at the family's 4 slot (was 3 damage).
- **The Dust of March** joins the defender's slot — the Iron Testudo's
  twin: Your castle gains 1 defence. / Shield target creature., at 2
  (was the attacker's Shield alone at 1).
- **The Sanctuary Dome** covers the court itself: Your castle gains 1
  defence., at 1 (was the +1/+1 aura) — the wave's one enchantment is
  the Purple Veil now.
- **THE WARD — a new effect of the script** (card-script.md 0.76,
  ffs-rules pushed first): `Your castle takes N less damage today.` —
  the castle's pool for the day, spent by whatever lands (the
  attacker swings for 10, the ward takes 2 of it, exactly once); a
  focussed strike goes through; two wards add. Three cards carry it:
  the **Warding Rite** (2 — the defender's ward, was Shield, the
  attacker's toy), the **Signal Fires** (3 — the ward beside Shield
  for the watchman), and the **Sanctuary Dome** (2 — the dome over the
  court — and THE SANCTUARY DOME, reworked again (script 2): 1 mana,
  the full castle-shield — Your castle gains 1 defence. / Your castle
  takes 1 less damage today., at 1. Its multicast was the bridge to
  script 2 and left again (the dome made no sense repeating itself):
  the grammar's rule stays — a castle line repeats — for the next set
  that wants it; the set still declares scriptVersion 2.
- **The Bone Palisade** (wave six, riding this pass) files to Spell:
  Your castle gains 2 defence., at 2 — the camp's day-wall, the
  Hollow Decree's cheap twin. The wave files to no enchantment at
  all.
