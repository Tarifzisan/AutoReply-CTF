# The Shark That Became Sand

**Category:** OSINT  
**Points:** 500  
**Challenge:** The Shark That Became Sand  
**Flag Format:** `ARCTF{D_A_G_T_B}`

## Challenge Description

A shark, a changing coastline, and a trail through Chinese public records.

The objective was to identify a historic coastal locality using historical clues, reconcile the proposed and approved sea-use figures, and identify the named No. 1 buoy from a 2021 Shenzhen maritime notice.

The challenge provided a ZIP archive containing two files:

- `QUESTION.md`
- `research-card.txt`

## 1. Extracting the Challenge Files

First, I extracted the supplied ZIP archive and read both documents.

The question file defined five required fields:

| Field | Description |
|---|---|
| D | Official approval date |
| A | Approved bathing area in square metres |
| G | Difference between approved total and proposed total |
| T | Approved term in years |
| B | Coordinates of the named No. 1 buoy |

The research card provided several historical clues:

- Catalogue tags: `鹽埠 / 關廠 / 古商道`
- Trade connections between Huizhou, Dongguan and Bao'an.
- A historical nickname comparing the locality to a northern capital.
- Proposed sea-use total: **3.0861 hectares**
- Proposed term: **40 years**
- Proposed floating pier length: **34 metres**

The most useful approach was to search these clues in Chinese because the relevant records were published by Chinese government authorities.

## 2. Identifying the Historic Locality

The first task was to identify the place described in the research card.

The Chinese keywords were:

- `沙鱼涌` — Shayuyong
- `盐埠` — Salt wharf
- `缉私关厂` — Anti-smuggling customs outpost
- `小北京` — Little Beijing
- `惠州 东莞 宝安` — Huizhou, Dongguan and Bao'an

A historical report published by China News Network described Shayuyong's origins as a salt wharf during the Ming dynasty. It also mentioned the Qing-era anti-smuggling customs outpost and its importance as a trading port.

The report further confirmed that Shayuyong was historically a major commercial centre connecting Huizhou, Dongguan and Bao'an.

Another historical account described Shayuyong as being nicknamed **Little Beijing (小北京)**.

These clues matched the research card.

**Identified locality: 沙鱼涌 (Shayuyong), Dapeng New District, Shenzhen, China.**

Sources:
- [China News Network – Shenzhen Shayuyong Ancient Village](https://www.chinanews.com/cul/2014/03-03/5901317.shtml)
- [Dapeng Government – Shayuyong](https://www.dpxq.gov.cn/zjdp/xqmxp/dpyx/content/post_3228356.html)

## 3. Finding the 2024 Official Sea-Use Approval

After identifying the locality, I searched for its coastal recreation project's official approval announcement.

Useful search keywords:

`深圳市大鹏新区沙鱼涌滨海项目用海批复`

This led to the official Shenzhen Government announcement:

[Official 2024 Sea-Use Approval Announcement](https://www.sz.gov.cn/cn/xxgk/zfxxgj/tzgg/content/mpost_11189920.html)

The announcement confirmed that the project had received approval.

It contained the following information:

| Approved sea-use category | Area |
|---|---:|
| Permeable structures | 0.1215 hectares |
| Open area – bathing beach | 1.3804 hectares |
| Open area – recreation area | 1.7548 hectares |

The approval date was **29 February 2024**, and the approved term was **25 years**.

### Field D — Approval Date

The announcement gives:

`2024年2月29日`

Required format: `YYYYMMDD`

Therefore:

`D = 20240229`

### Field A — Approved Bathing Area

The question specifically requested:

`开放式（一级）中的浴场（二级）`

The approved area was:

`1.3804 hectares`

Conversion:

1 hectare = 10,000 square metres

Therefore:

`1.3804 × 10,000 = 13,804 m²`

So:

`A = 13804`

## 4. Reconciling the Proposed and Approved Areas

This was an important part of the challenge.

The research card provided the original proposed sea-use total:

`3.0861 hectares`

However, the official approval announcement contained three approved categories.

Approved total:

`0.1215 + 1.3804 + 1.7548`

`= 3.2567 hectares`

Convert both totals into square metres:

**Proposed total:**

`3.0861 × 10,000 = 30,861 m²`

**Approved total:**

`3.2567 × 10,000 = 32,567 m²`

The question requested:

`G = Approved total - Application total`

Therefore:

`G = 32,567 - 30,861`

`G = 1,706 m²`

So:

`G = 1706`

The approved area was 1,706 square metres larger than the proposed application total.

## 5. Finding the Approved Term

The official announcement listed the approved sea-use term as:

`25年`

The research card mentioned a proposed term of 40 years, but the question explicitly asked for the **approved term**, not the proposed term.

Therefore:

`T = 25`

## 6. Identifying the No. 1 Buoy

The final field required coordinates from the 2021 Shenzhen maritime notice adjusting yacht-restricted waters.

The important distinction was that the question requested the coordinates of the named No. 1 buoy, not the locality's geographical centre.

I searched for the 2021 Shenzhen maritime notice using Chinese keywords:

- `深圳海事局`
- `2021 游艇限制水域`
- `下洞及鲨鱼涌码头水域`
- `沙鱼涌1号浮`

The relevant notice section is titled:

`下洞及鲨鱼涌码头水域`

Within this section, the No. 1 buoy is identified as:

`沙鱼涌1号浮`

Its published CGCS2000 coordinates are:

- Latitude: `22°36′25″N`
- Longitude: `114°23′47″E`

The challenge explicitly instructed us to copy the published degrees/minutes/seconds coordinates directly without transforming the datum.

Removing the symbols and spaces:

Latitude:

`223625N`

Longitude:

`1142347E`

Combining both:

`B = 223625N1142347E`

**Important:** The coordinate format must be preserved exactly as published. No decimal-degree conversion or datum transformation is required.

## 7. Final Flag Construction

After obtaining all five fields:

| Field | Value |
|---|---|
| D | `20240229` |
| A | `13804` |
| G | `1706` |
| T | `25` |
| B | `223625N1142347E` |

The required format was:

`ARCTF{D_A_G_T_B}`

### Final Flag

```text
ARCTF{20240229_13804_1706_25_223625N1142347E}
```

## Conclusion

This challenge was a combination of historical OSINT, Chinese-language government document research, numerical reconciliation, and maritime coordinate analysis.

The most important lesson was to distinguish between proposed and approved project information. The original proposal contained a 40-year requested term and a 3.0861-hectare application total, whereas the official approval granted a 25-year term and 3.2567 hectares.

Finally, the 2021 maritime notice provided the exact No. 1 buoy coordinates needed to complete the flag.

**OSINT is not always about finding one hidden webpage. Sometimes it is about connecting several public records to reconstruct the complete picture.**
