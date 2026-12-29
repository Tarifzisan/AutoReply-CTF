# Terra Ex Nihilo

**Category:** OSINT / Geology / Scientific Research  
**Points:** 100  
**Status:** Solved

## Challenge Description

Two pieces of land were born where no land existed.

Between their formation, the surrounding region experienced a seismic swarm.

The geological model of the second eruption contained a feeder dyke 20% longer than the first.

The objective was to identify both islands and their volcanic system, then recover the official volcano number, modeled dyke coordinates, and moment magnitudes of Fault I and Fault II from the original scientific publication.

## Investigation

### 1. Identifying the volcanic islands

The clues pointed toward two volcanic islands that emerged in the southern Red Sea.

Searching for scientific publications about newly formed volcanic islands led to a 2015 research paper:

**Birth of two volcanic islands in the southern Red Sea**

Authors:
- Wenbin Xu
- Joël Ruch
- Sigurjón Jónsson

Published in *Nature Communications* on 26 May 2015.

Paper: https://www.nature.com/articles/ncomms8104

The paper describes two newly formed volcanic islands in the Zubair archipelago:

1. Sholan Island — formed during the 2011–2012 eruption.
2. Jadid Island — formed during the 2013 eruption.

The islands were therefore listed in chronological order as Sholan followed by Jadid.

### 2. Understanding the seismic swarm

The research paper discusses seismic activity between the two eruptions.

The December 2012 earthquake swarm was associated with faulting observed on Center Peak Island.

The researchers modeled two normal faults to explain the observed ground deformation.

This matches the challenge's reference to a seismic swarm occurring between the two island-forming events.

### 3. Verifying the feeder dyke lengths

The most important clue was the 20% difference between the modeled feeder dyke lengths.

According to Table 1 of the scientific paper:

| Model | Island | Dyke Length |
|---|---|---:|
| Dyke 2011 | Sholan | 10 km |
| Dyke 2013 | Jadid | 12 km |

Calculation:

((12 − 10) / 10) × 100 = 20%

Therefore, the second eruption's modeled feeder dyke was exactly 20% longer.

This confirms that the two identified islands match the challenge.

### 4. Identifying the official volcano number

The Smithsonian Institution's Global Volcanism Program identifies the volcanic system as the **Zubair Group**.

Its official volcano number is:

**221020**

Official record:

https://volcano.si.edu/volcano.cfm?vn=221020

The Smithsonian record also documents the formation of Sholan in 2011–2012 and Jadid in 2013.

### 5. Recovering the modeled dyke coordinates

Table 1 of the original Nature Communications paper provides the modeled coordinates.

**Dyke 2011 — Sholan**

- Latitude: 15.145
- Longitude: 42.101
- Length: 10 km

**Dyke 2013 — Jadid**

- Latitude: 15.126
- Longitude: 42.132
- Length: 12 km

These coordinates are used in the flag in the requested order.

### 6. Recovering Fault I and Fault II magnitudes

The same table provides the moment magnitudes of the two modeled faults on Center Peak Island.

| Fault | Moment Magnitude |
|---|---:|
| Fault I | 5.6 |
| Fault II | 5.2 |

The values are reported as Mw in the original publication.

## Final Answer

| Required Information | Value |
|---|---|
| Volcano ID | 221020 |
| First island | sholan |
| Second island | jadid |
| Dyke 2011 latitude | 15.145 |
| Dyke 2011 longitude | 42.101 |
| Dyke 2013 latitude | 15.126 |
| Dyke 2013 longitude | 42.132 |
| Fault I Mw | 5.6 |
| Fault II Mw | 5.2 |

## Flag

`ARCTF{221020_sholan_jadid_15.145_42.101_15.126_42.132_5.6_5.2}`

## References

1. Xu, W., Ruch, J., & Jónsson, S. (2015). Birth of two volcanic islands in the southern Red Sea. Nature Communications, 6, 7104.  
   https://www.nature.com/articles/ncomms8104

2. PubMed Central — Full scientific paper:  
   https://pmc.ncbi.nlm.nih.gov/articles/PMC4455101/

3. Smithsonian Global Volcanism Program — Zubair Group:  
   https://volcano.si.edu/volcano.cfm?vn=221020

## Key Takeaway

Scientific publications are valuable OSINT resources. By combining geological modeling, historical eruption records, seismic observations, and official volcano databases, it is possible to reconstruct the exact information required by a challenge.
