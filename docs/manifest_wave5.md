# Laurel — wave five: the manifest (Laurel 67–79)

Thirteen new cards (`own-cards.ts`, the LAUREL block, the FIFTH WAVE):
two Empire, two Red Banner, five House of Nobles, one Gaian, three
Dark Legion — five creatures and eight events. One rare (the Second
Summons — the mass rite). Two new mechanics ride with it
(card-script.md 0.75, siege.md 3.45): **FLOW STATE** (a keyword — the
creature grows +1/+1 whenever its side casts a noncreature spell; the
attempt counts, a neutralised spell included) and **MULTICAST** (each
targeted line of the card picks one more target for each spell we
cast before it today).

**The artwork is IN** — all thirteen rows of the delivery CSV
(`arcmage_artworks_laurel_wave5_manifest.csv`) arrived and are brought
in. The delivery's provisional guids are the cards' own (the wave-four
rule; the session's minted guids are retired, no ghost rows). Each
file is `card-assets/new/laurel-set/<guid>.webp` (800 × 600 WEBP,
opaque), copied to `card-assets/art/<guid>.webp`, a PNG copy to
`card-assets/originals/<guid>.png`, and the faces printed with
`card:render --card` (13 rendered; the plain panels of the retired
guids deleted from the print folder). PRINT_EDITION bumped to 40. The
power table runs after the batch.

The delivery's `kind` column said person/enchantment — filed to the
session's designs as before: person → Creature, enchantment → Event
(the Riptide Verdict, the Second Summons and the Tide's Advance are
targeted spells; an enchantment stays on its creature and picks no
target). The `realm` column carried the factions' own names and filed
unchanged.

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
| 1 | `843f2625-2dd8-40cd-a998-2ce23dbce5cb.webp` | The Tide's Apprentice (House of Nobles) | A young merfolk student kneeling in a tidal pool at dawn, water rising in a slow spiral around one raised hand, pearl-bright fish circling. |
| 2 | `bd2bd72e-6aed-4af8-aa56-4499065f3268.webp` | The Coral Duelist (House of Nobles) | A merfolk fencer with coral-bladed sword crossing blades with a rushing current that parts like an opponent, sunken marble arcade, caustic light. |
| 3 | `b0cc8e22-c1bd-45ed-8e81-95540ce2223a.webp` | The Pearl Chorister (House of Nobles) | A merfolk singer mid-note in a drowned amphitheatre, pearl lanterns brightening one by one, silhouetted choir in the gloom. |
| 4 | `ee86533f-d6ca-4139-b53e-69342ee733d3.webp` | The Forum's Reader (Empire) | A herald on the marble rostra reading a blank scroll to a crowd that straightens as it listens, forum lamps waking at dusk. |
| 5 | `315c8b46-19da-4f47-a8c8-bde89fdb2be8.webp` | The Drilled Column (Red Banner) | A column tightening ranks at a barked order, shields closing gap by gap, low sun flare on bronze rims, eagle standard high. |
| 6 | `0c967b40-cb58-4ae5-aad8-2b01de3c6341.webp` | The Censor's Edict (Empire) | A censor's assistant strikes a line from a great bronze roll, the struck mark whitening like lime, magistrates watching, cold hall light. |
| 7 | `dad3eee3-300f-4320-81b6-62b7f8289af7.webp` | The Riptide Verdict (House of Nobles) | A smooth great wave with gavel-shaped crest lifting three calm figures off a marble quay and carrying them seaward, pearls in the foam. |
| 8 | `5977844d-6026-4d52-9c8b-430fdccc3545.webp` | The Volley Drill (Red Banner) | Archers loosing a drilled volley on one command, arrows stacked in the air like rafters, dusk drill yard with torches. |
| 9 | `7260e3d9-bf29-4eec-a1f4-592fbb7de3ba.webp` | The Root Network (Gaian) | Moss-light travelling root to root under forest soil between three leaning standing stones, ground lit from below, mist and birches. |
| 10 | `527ad7b9-6098-4bea-948e-59a2bffef147.webp` | The Grave Audit (Dark Legion) | A skeletal auditor marks a wax tablet while one shirking skeleton sags, its armour dimming and rusting, compliant ranks behind. |
| 11 | `9264ee1c-384c-4cc2-af10-9cba3332603d.webp` | The Second Summons (Dark Legion) | A witchfire herald on a barrow mound raises a standard as skeleton ranks rise from the soil in neat files, green-tinged moon. |
| 12 | `888c578e-c577-4520-95a7-fd68535c31a6.webp` | The Quaestor's Box (Empire) | An iron-bound strongbox on a marble counter, coins counted into an open palm, blank wax tablet and bronze inkwell, lamplight. |
| 13 | `bb7892d2-978b-487d-8c77-fde051bac3cb.webp` | The Tide's Advance (House of Nobles) | A thin sheet of seawater sliding up flooded marble stairs in one perfect line, pearl lamps flaring as it passes, no figures. |
\n

## The replacement — the Pearl Chorister, v2

The Chorister's artwork was delivered a second time (same guid, v2):
a fish-faced chorister — scaled torso, humanoid arms raised in song,
pearl strands and a weed-draped robe — on a drowned marble terrace,
the pearl lanterns and candles lit around. The new fish-people canon
(docs/FACTIONS.md — anime-like, fish faces, scaled torsos and fish
legs) drawn to the letter. Art and PNG original copied, the face
re-printed with `--card`; PRINT_EDITION rides.\n