# Calculator contract

> Agreed with the calculator thread on 15 Dec 2026 (v1). If the scripts change, update this file.

## Commands

```bash
# Natal chart (D1 + D9 + Vimshottari), JSON to stdout
python scripts/chart.py --date 1985-03-21 --time 06:45:00 --tz Asia/Kolkata \
    --lat 13.0827 --lon 80.2707 --place "Chennai, India" --node mean --json

# Same chart plus transits for a date
python scripts/chart.py ... --transit-date 2027-01-15T12:00 --json

# Chart graphic
python scripts/render_chart.py --input chart.json --style south --varga d1 --out d1_south.png
python scripts/render_chart.py --input chart.json --style north --varga d9 --out d9_north.png
```

- `--tz` takes an offset (`+05:30`) or an IANA name (`Asia/Kolkata`). Prefer the IANA name: it handles historical offsets (for example wartime time in India in 1942–45) **[VERIFY that the library handles these for India]**.
- `--node mean|true`, default `mean`. State which was used in the report.
- Ayanamsa is always Lahiri (Chitrapaksha).

## Output keys (v1)

| Key | Content |
|---|---|
| `meta` | `ayanamsa_name`, `ayanamsa_value_deg`, `jd_ut`, `node_type`, `house_system` ("whole_sign"), `ephemeris` ("moshier" or "swiss_files"), `dasha_year_days` (365.25) |
| `lagna` | `sign`, `longitude_deg`, `nakshatra`, `pada` |
| `planets[]` | `name`, `longitude_deg` (sidereal 0–360), `sign`, `degree_in_sign`, `nakshatra`, `pada`, `nakshatra_lord`, `retrograde`, `speed_deg_per_day`, `combust`, `house_d1`, `dignity`, `d9_sign` |
| `d9` | `lagna_sign`, `planets` {name: sign} |
| `vimshottari` | `balance_at_birth`, `mahadashas[]` → `antardashas[]` → `pratyantardashas[]`, each with `lord`, `start`, `end` |
| `transits` | Present only with `--transit-date` |

**Not in v1:** Shadbala and Ashtakavarga. Until they exist, say in the report that these were not computed, and use the qualitative strength indicators in `core-rules.md`. Do not estimate Shadbala numbers by hand.

## How to use the output
- Copy positions into the report table exactly; round degrees to DD°MM' for display.
- `ephemeris: "moshier"` is accurate to about an arc-second for modern dates, adequate for astrology; note it in the report footer **[VERIFY accuracy figure against Swiss Ephemeris documentation]**.
- Dasha dates depend on the year length (365.25 days here). Other software may use 360 or 365.2422, so dates can differ by days or weeks; say this if the person compares with another chart.

## Birth-time sensitivity (always check)
Flag in the report if any of these hold:
- Lagna within **1°** of a sign boundary (the lagna moves about 1° every 4 minutes on average; varies by sign and latitude).
- Moon within 1° of a nakshatra boundary (changes the dasha lord at birth).
- Any graha or the lagna within about 0.5° of a navamsa boundary (each navamsa is 3°20') – D9 placement uncertain.
- Birth time given to the nearest hour or marked "approximately".

When flagged, re-run at ±10 minutes (or the stated uncertainty) and report what changes. Birth-time rectification is out of scope for v1 **[GUESS]**.
