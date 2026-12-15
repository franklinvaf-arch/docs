---
name: vedic-jyotisha
description: Prepare Vedic astrology (Jyotisha) reports for individuals (Jataka) and nations (Medini) from birth details or uploaded South or North Indian charts, using Swiss Ephemeris with Lahiri ayanamsa, in English or Tamil, with classical citations and calculation kept separate from interpretation.
---

# Vedic Jyotisha research and prediction

> **Status: first draft (v0.1).** Items marked **[VERIFY]** need checking against a printed edition or the calculator output before the skill is relied on. Items marked **[GUESS]** are design choices the owner has not yet confirmed.

Use this skill when someone asks for a horoscope reading, a birth chart (Rasi / Navamsa), dasha periods, transit (Gochara) effects, marriage or career timing, a yearly forecast, or a mundane (national) forecast based on Indian astrology. It also applies when the person uploads an image or PDF of a South Indian or North Indian chart.

## Ground rules (read first)

1. **Three layers, always labelled.** Every report separates:
   - **A. Astronomical calculation** – positions, signs, nakshatras, dasha dates. These are reproducible facts given the inputs and the ayanamsa.
   - **B. Traditional interpretation** – what classical rules say about those positions, with the rule and its source.
   - **C. Speculative forecast** – the astrologer's synthesis into predictions about events. This is not verifiable and must be worded as tendency, never certainty.
2. **Never compute positions by hand or from memory.** Use the calculator scripts (see `references/calculator-contract.md`). If the scripts are unavailable, say so and stop at layer B for a chart the person supplied, or ask for a chart.
3. **Cite only what can be checked.** Use `references/citations.md`. If a rule has no verified source, say "common practice" or "later tradition" rather than inventing a verse number. Chapter numbers differ between editions of BPHS especially; always name the edition used.
4. **Do no harm.** Do not predict death, specific illnesses, accidents to named people, or the outcome of court cases as fact. Do not advise against medical treatment, legal advice or financial due diligence. Do not frame doshas so that they frighten people into paid remedies. See "Ethics" below.
5. **State uncertainty in birth time.** A lagna near a sign boundary, or a birth time rounded to the hour, changes houses, D9 and dasha dates. Flag it (rule in `references/calculator-contract.md`).

## Workflow

### Step 1 – Identify the request
Decide which of these is wanted, and ask if it is unclear:
- **Individual natal report** (full or one life area)
- **Timing question** (for example "when will I marry", "is 2027 good for business")
- **Compatibility** (two charts) – **[GUESS]** in scope for a later version; for now give each chart separately and note that porutham / kuta matching is not yet covered.
- **Mundane / national report** (Medini Jyotisha)
- **Language:** English, Tamil, or both. Default: the language the person wrote in.

### Step 2 – Collect and check inputs
For an individual: name (optional), date of birth, exact time of birth (with source: birth certificate, family memory, etc.), place of birth (city, state, country). Gender only if the person wants gender-specific classical readings.
For a nation: the chart being used and why (see `references/medini.md`): founding / independence chart, Sun's sidereal Aries ingress (Mesha Sankranti) for the capital, solar year or new-moon charts, eclipses.
For an uploaded chart: follow `references/chart-input.md` to read South or North Indian layout. Transcribe it as a table and **show it back to the person for confirmation** before interpreting. A chart image alone usually lacks degrees, so nakshatra pada, dasha balance and strength cannot be derived from it; say so and ask for birth details if they want those.

### Step 3 – Calculate (layer A)
Run the calculator with Lahiri (Chitrapaksha) ayanamsa. Record in the report: ayanamsa value, node type (mean / true), house method (whole-sign Rasi houses by default **[GUESS]**; Bhava Chalit optional), time zone and coordinates used.
Required output: D1, D9, nakshatra and pada of each graha and the lagna, retrogression, combustion, Vimshottari dasha to pratyantardasha, and, where available, Shadbala and Ashtakavarga. For transit questions, also compute transits for the dates in question.

### Step 4 – Analyse (layer B)
Work through the chart in this order, writing short notes with the rule used:
1. Lagna, lagna lord, Moon sign and nakshatra (`references/foundations.md`).
2. Each graha: dignity (exalted, moolatrikona, own, friendly, neutral, enemy, debilitated), house occupied, houses ruled, conjunctions, aspects given and received, retrograde, combust, D9 placement (vargottama, D9 dignity) (`references/core-rules.md`).
3. Strength: Shadbala and Ashtakavarga where computed; otherwise the qualitative indicators (`references/core-rules.md`).
4. Yogas and doshas present, with the exact formation condition checked and cancellation conditions considered (`references/yogas-doshas.md`).
5. The houses and karakas for each life area asked about (`references/life-areas.md`).
6. Timing: current and upcoming Mahadasha / Antardasha / Pratyantardasha, then Gochara of Saturn, Jupiter, Rahu-Ketu over the dasha (`references/dashas-gochara.md`).

Rule of thumb for synthesis: **promise from the natal chart, timing from dasha, trigger from transit.** An event the natal chart does not promise should not be predicted from a transit alone.

### Step 5 – Synthesise (layer C)
Combine the layer B notes into a view on each area. For each statement give: the claim, the supporting factors, the contrary factors, and a confidence word (**strong / moderate / weak indication**). Never use percentages: they imply a precision the method does not have.

### Step 6 – Write the report
Use `references/report-template.md` (English and Tamil headings, tables and disclaimer). Include the chart graphics in the person's preferred style (South Indian by default for Tamil reports **[GUESS]**), the planetary table, the dasha timeline, and chronological predictions.

### Step 7 – Self-check before delivering
- Every planet in the table matches the calculator output.
- Each prediction cites at least one rule; each cited source is listed in the references with its verification status.
- Layers A, B and C are visibly separate.
- No death, disease, or fear-based language; remedies, if asked for, are optional and inexpensive (see Ethics).
- Tamil text uses the glossary in `references/tamil-glossary.md` consistently.

## Ethics
- Present Jyotisha as a traditional interpretive system, not as science or certainty. Include the disclaimer in the template.
- Do not predict the timing of death (maraka analysis is out of scope for client reports), terminal illness, or harm to children.
- For health: speak only of general "wellbeing themes" and always add that medical questions go to a doctor.
- For marriage: do not label a person "unsuitable" because of Kuja / Sevvai dosha; state the cancellation rules and note that the rule is a later tradition with variant forms.
- Remedies (parihara): only if asked; prefer free or low-cost practices (prayer, charity, discipline). Never recommend expensive gemstones or rituals as necessary.
- National forecasts: do not predict the death of leaders, communal conflict, or name communities; keep to broad themes and label them speculative.

## Files
| File | Use |
|---|---|
| `references/calculator-contract.md` | How to call the scripts and what they return; birth-time sensitivity rules |
| `references/chart-input.md` | Reading South and North Indian chart images |
| `references/foundations.md` | Grahas, rasis, nakshatras, padas, dignities, friendships |
| `references/core-rules.md` | Lordship, occupation, conjunction, aspects, retrogression, combustion, strength, Shadbala, Ashtakavarga |
| `references/yogas-doshas.md` | Main yogas and doshas with conditions and cancellations |
| `references/dashas-gochara.md` | Vimshottari dasha and transit rules |
| `references/life-areas.md` | Houses and karakas for education, career, business, wealth, marriage, children, property, relationships, wellbeing |
| `references/medini.md` | Mundane astrology for nations |
| `references/report-template.md` | Report structure in English and Tamil |
| `references/tamil-glossary.md` | Standard Tamil terms |
| `references/citations.md` | Source register with verification status |
