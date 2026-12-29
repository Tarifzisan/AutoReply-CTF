# The Forgotten Identity 

**Category:** OSINT / Astronomy  
**Points:** 100  
**Status:** Solved

## Challenge Description

Some identities are forgotten on Earth. Others survive somewhere beyond it.

An observer died 48 years before a geographical feature bearing his surname was officially adopted. 72 years after its adoption, two researchers published an investigation into the identity behind the name.

The objective was to identify the feature and recover its official feature ID, the IDs of satellite features N, Q and R, and the diameter of R.

## Investigation

### 1. Identifying the geographical feature

The date clues suggested that the feature was named after someone who had died before its official adoption.

I searched for historical astronomical and lunar nomenclature records and found a matching feature: **Kinau**, a lunar crater.

The USGS Gazetteer of Planetary Nomenclature provided the following information:

- Feature: Kinau
- Target: Moon
- Feature ID: 3035
- Approval date: 1935
- Named after: Adolph Gottfried Kinau
- Lifetime: 1814–1887

The death-to-adoption difference is:

1935 − 1887 = 48 years.

This matches the first clue.

Official record: https://planetarynames.wr.usgs.gov/Feature/3035

### 2. Verifying the historical investigation

The Gazetteer references a research article:

**Discovery of the Real Person Behind the Name of the Lunar Crater Kinau**

Authors: Robert A. Garfinkle and Bernd Pfeiffer.

Published in the *Journal of the British Astronomical Association*, April 2007.

The second date clue also matches:

2007 − 1935 = 72 years.

### 3. Recovering the satellite feature IDs

The USGS Gazetteer lists the satellite features associated with Kinau.

I checked the individual official records:

| Feature | Official Feature ID |
|---|---:|
| Kinau N | 10338 |
| Kinau Q | 10340 |
| Kinau R | 10341 |

Official records:

- https://planetarynames.wr.usgs.gov/Feature/10338
- https://planetarynames.wr.usgs.gov/Feature/10340
- https://planetarynames.wr.usgs.gov/Feature/10341

### 4. Recovering the diameter of Kinau R

The official USGS record for Kinau R lists its diameter as:

**61.47 km**

This completes the required information.

## Final Answer

- Parent Feature ID: 3035
- N ID: 10338
- Q ID: 10340
- R ID: 10341
- R Diameter: 61.47 km

## Flag

`ARCTF{3035_10338_10340_10341_61.47}`

## References

1. USGS Gazetteer — Kinau: https://planetarynames.wr.usgs.gov/Feature/3035
2. USGS Gazetteer — Kinau N: https://planetarynames.wr.usgs.gov/Feature/10338
3. USGS Gazetteer — Kinau Q: https://planetarynames.wr.usgs.gov/Feature/10340
4. USGS Gazetteer — Kinau R: https://planetarynames.wr.usgs.gov/Feature/10341

**Key takeaway:** Official planetary nomenclature records can be extremely useful for OSINT investigations involving astronomical features and historical identities.
