# Core interpretive rules

For each graha, record the items below in a working table before writing anything. Cite BPHS for the general principles (see `citations.md` for chapter status).

## 1. Lordship (adhipatya)
- Each house is ruled by the lord of the sign on it (whole-sign houses).
- A graha gives results of the houses it rules, coloured by the house it occupies and its strength.
- Functional nature by lagna: trikona lords (1, 5, 9) auspicious; kendra lords (4, 7, 10) neutral in themselves; 3, 6, 11 lords adverse; 8th lord adverse; 2nd and 12th lords take results from association (BPHS functional benefic chapter **[VERIFY]**).
- **Yogakaraka**: a graha ruling both a kendra and a trikona (for example Saturn for Taurus and Libra lagnas, Mars for Cancer and Leo lagnas, Venus for Capricorn and Aquarius lagnas).

## 2. Occupation (sthiti)
- Graha in a kendra or trikona: generally strengthened in effect. In a dusthana (6, 8, 12): results of its houses face obstacles, unless it rules a dusthana itself (see Viparita Raja Yoga in `yogas-doshas.md`).
- Natural malefics do well in upachaya houses (3, 6, 10, 11).
- Lord of house X placed in house Y: read the "lord of X in Y" rules (BPHS bhava chapters; PD) and adapt; do not quote them as literal predictions.

## 3. Conjunction (yuti)
- Grahas in the same sign are conjunct. Closer (within about 10°) = stronger interaction **[GUESS – working orb, no classical figure]**.
- Note: friendship between the grahas, whose house lordships combine (for example 9th and 10th lord together = Dharma-Karma yoga), and graha yuddha (planetary war) when two of Mars, Mercury, Jupiter, Venus, Saturn are within 1° of longitude; the winner is usually the one with greater northern declination or brightness, depending on the source **[VERIFY rule in Surya Siddhanta / BS]**.

## 4. Aspects (graha drishti) – BPHS
| Graha | Full aspects (houses counted from itself, itself = 1) |
|---|---|
| All grahas | 7th |
| Mars | 4th, 7th, 8th |
| Jupiter | 5th, 7th, 9th |
| Saturn | 3rd, 7th, 10th |
| Rahu, Ketu | Disputed: some schools give 5th, 7th, 9th (like Jupiter), others only 7th, others none. State the view used **[GUESS default: 7th only]** |

BPHS also gives partial aspects to the 3rd/10th (¼), 4th/8th (¾), 5th/9th (½) for all grahas; the special aspects above are full. Use rasi drishti (Jaimini sign aspects) only if the person asks for a Jaimini reading.

## 5. Exaltation, debilitation and dignity
Use the `dignity` field from the calculator; definitions are in `foundations.md`. Order of strength: exalted > moolatrikona > own > great friend > friend > neutral > enemy > great enemy > debilitated.
- Check **Neecha Bhanga** (cancellation of debilitation) before calling a debilitated graha weak: see `yogas-doshas.md`.
- Check the D9: a graha debilitated in D1 but well placed in D9 gives better results than the D1 alone suggests; vargottama strengthens.

## 6. Retrogression (vakra)
- Applies to Mars, Mercury, Jupiter, Venus, Saturn (Rahu and Ketu are always retrograde in mean motion; not treated as a special condition).
- Classical view: a retrograde graha has high chesta bala (motional strength) (BPHS Shadbala; SAR **[VERIFY]**). Popular modern views (delays, introspection, revisiting) are interpretive; label them as such.

## 7. Combustion (asta / moudhyam)
A graha too close to the Sun loses strength for its significations. Orbs commonly quoted from Surya Siddhanta **[VERIFY]**:

| Graha | Orb (direct) | Orb (retrograde) |
|---|---|---|
| Moon | 12° | — |
| Mars | 17° | — |
| Mercury | 14° | 12° |
| Jupiter | 11° | — |
| Venus | 10° | 8° |
| Saturn | 15° | — |

Use the calculator's `combust` flag; confirm the calculator uses these orbs (ask the calculator thread if different). Mercury is frequently combust; many authors soften the effect for Mercury.

## 8. Strength
### 8a. Qualitative (always available)
Dignity, house placement, D9 placement and vargottama, retrograde, combustion, aspects from benefics or malefics, dig bala position, paksha bala of the Moon.

**Dig bala** (directional strength), maximal in: Jupiter and Mercury – 1st; Moon and Venus – 4th; Saturn – 7th; Sun and Mars – 10th.

### 8b. Shadbala (when computed; not in calculator v1)
Six components (BPHS): Sthana, Dig, Kala, Chesta, Naisargika, Drik. Express in rupas (1 rupa = 60 virupas).

Commonly quoted minimum required strength **[VERIFY against BPHS edition; some sources differ]**:
| Sun | Moon | Mars | Mercury | Jupiter | Venus | Saturn |
|---|---|---|---|---|---|---|
| 6.5 | 6.0 | 5.0 | 7.0 | 6.5 | 5.5 | 5.0 |

Naisargika (natural) bala, virupas: Sun 60, Moon 51.43, Venus 42.86, Jupiter 34.29, Mercury 25.71, Mars 17.14, Saturn 8.57 (= 60 × n/7).

Report the ratio actual/required; above 1 = adequate.

### 8c. Ashtakavarga (when computed; not in calculator v1)
- Bhinnashtakavarga (BAV) bindu totals per graha: Sun 48, Moon 49, Mars 39, Mercury 54, Jupiter 56, Venus 52, Saturn 39. Sarvashtakavarga (SAV) total 337, so the average per sign is about 28 **[check: the calculator output should sum to these]**.
- A sign with SAV of 28 or more is generally supportive for the house it represents; well below 28 is weak (BPHS / PD ashtakavarga chapters **[VERIFY]**).
- In transit: a graha moving through a sign where it has 4 or more bindus in its own BAV tends to give good results; 0–3 weaker.
- Do not apply reductions (Trikona and Ekadhipatya shodhana) unless the calculator provides them.
