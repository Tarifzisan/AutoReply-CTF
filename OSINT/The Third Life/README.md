# The Third Life — OSINT Writeup

**Category:** OSINT  
**Difficulty:** Challenge  
**Flag:** `ARCTF{98000787_13000690_IA-51_N223_N658_30000_55250}`

## Challenge Description

> I have lived three lives.
>
> In my first, I carried machines. In my second, I carried travelers. In my third, I became a memory.
>
> I lost my official recognition fourteen calendar years after receiving it and regained it the following year under a different identity.

The objective was to identify a historic structure and recover:

1. Original federal registration number.
2. New federal registration number.
3. Historical engineering survey number.
4. Two unprocessed field note identifiers.
5. Historical society grant for relocation.
6. Historical society grant for restoration.

## Investigation

### 1. Identifying the Structure

The first clue describes three different stages in the structure's history:

- **First life:** It served as part of a railroad bridge, carrying trains.
- **Second life:** It was reused as a road bridge, carrying vehicles.
- **Third life:** It was relocated and preserved as a historic structure.

These clues pointed toward a historic bridge in Iowa, USA.

Further investigation led to the **White Water Creek Bridge**, also known as the **Dunleith and Dubuque Bridge**.

The Iowa Department of Transportation provides historical information about the bridge and its original railroad purpose.

Source: [Iowa DOT — Dunleith and Dubuque Bridge](https://iowadot.gov/transportation-development/location-environment/all-historic-bridges/pratt/duneleith-and-dubuque-bridge)

### 2. Recovering the Federal Registration Numbers

The next step was locating the bridge's National Register of Historic Places documentation.

The National Park Service nomination document revealed that:

- The structure was originally listed as White Water Creek Bridge.
- Its original registration number was `98000787`.
- It was removed from the National Register in 2012 following an unapproved relocation.
- It was nominated again in 2013 under the name Dunleith and Dubuque Bridge.
- Its new registration number was `13000690`.

This matches the clue about losing official recognition fourteen calendar years after receiving it and regaining recognition the following year under a different identity.

Source: [National Park Service — Dunleith and Dubuque Bridge Nomination](https://npgallery.nps.gov/GetAsset/845291b1-43df-4010-859d-6d071f4d9e90)

### 3. Finding the Engineering Survey Number and Field Notes

The next source was the Library of Congress Prints and Photographs Division.

Searching for the White Water Creek Bridge in the HAER collection revealed its archival record.

The record contained:

- Survey number: `HAER IA-51`
- Unprocessed Field Note: `N223`
- Unprocessed Field Note: `N658`

Since the challenge explicitly requested omitting the `HAER` prefix, the survey number becomes:

`IA-51`

Source: [Library of Congress — White Water Creek Bridge](https://www.loc.gov/pictures/item/ia0427/)

### 4. Recovering the Historical Society Grants

The final two values were hidden in the historical documentation of the National Park Service nomination.

Looking through the continuation sheets, particularly Section 8, Page 16, revealed two grants awarded by the State Historical Society of Iowa.

The document specifies:

- Historic Resources Development Grant: **$30,000** for relocating the bridge to Bergfeld Recreation Area.
- Historic Sites Preservation Grant: **$55,250** for restoring and erecting the bridge.

Therefore:

- Relocation grant: `30000`
- Restoration grant: `55250`

Source: [National Park Service — Nomination Document, Section 8](https://npgallery.nps.gov/GetAsset/845291b1-43df-4010-859d-6d071f4d9e90)

## Final Flag

Combining all seven values in the required order:

| Field | Value |
|---|---|
| Old Registration | `98000787` |
| New Registration | `13000690` |
| Survey Number | `IA-51` |
| Field Note 1 | `N223` |
| Field Note 2 | `N658` |
| Relocation Grant | `30000` |
| Restoration Grant | `55250` |

**Flag:**

```text
ARCTF{98000787_13000690_IA-51_N223_N658_30000_55250}
```

## Conclusion

This challenge was an interesting OSINT investigation involving historical records, government archives, and engineering documentation.

The key was connecting the bridge's three historical purposes with its National Register history, then cross-referencing the National Park Service and Library of Congress records to recover the required identifiers and funding amounts.

**Key resources:**
- [Iowa Department of Transportation](https://iowadot.gov/)
- [National Park Service](https://www.nps.gov/)
- [Library of Congress](https://www.loc.gov/)
