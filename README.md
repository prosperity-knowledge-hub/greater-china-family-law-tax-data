# Greater China Comparative Family Law & Tax Dataset (`INOTES-DS-01` v1.0.1)

**English Title:** Comparative Legal Dataset on Matrimonial Property Regimes and Inheritance Laws across Taiwan, Mainland China, and Hong Kong (2026–2027 Baseline)
**繁體中文標題：** 兩岸三地（台灣、中國大陸、香港）婚姻財產制與繼承法比較數據集（2026–2027 基準）

**Publisher / 研究發表主體：** Prosperity Knowledge Hub Limited（傳富智庫有限公司） — https://inotes.tw/
**Lead Author / 研究主持：** Kuang Yuan Chen（ORCID: https://orcid.org/0009-0009-9627-0833 ）
**Version / 版本：** `v1.0.1` (Updated: `2026-12-25`)
**License / 授權條款：** [CC BY 4.0](LICENSE)
**Concept DOI (Always points to latest version):** https://doi.org/10.5281/zenodo.25627820 (`10.5281/zenodo.25627820`)
**Version 1.0.0 DOI:** https://doi.org/10.5281/zenodo.25627821 (`10.5281/zenodo.25627821`)

---

## 1. Overview / 研究簡介

This open-access comparative legal dataset compiles **12 core statutory dimensions** across **Taiwan, Mainland China, and Hong Kong** covering matrimonial property regimes, divorce asset division, intestate succession, testamentary freedom, and cross-strait spousal inheritance. It also provides a **10-item structured fact-checking dataset** addressing widespread legal misconceptions spread by Mainland Chinese short dramas and short-form videos watched by Traditional Chinese audiences.

本開放比較法數據集整理**台灣、中國大陸與香港**三地在**婚姻財產制、離婚財產分配、法定繼承順位、遺囑自由限制與兩岸跨境繼承**的 **12 項核心法規維度**，並隨附 **10 項破解社群短劇法律誤導之結構化對照表**，提供兩岸三地婚姻家庭、台商／台幹、研究人員與媒體快速對照與引用。

---

## 2. Key 2026–2027 Legislative Highlight / 關鍵修法時間軸

- **Mainland China SPC Marriage & Family Interpretation (II) Article 8 (`法釋〔2025〕1號`):** Promulgated January 15, 2025, effective **February 1, 2025** — clarifies divorce division rules for property purchased with parents' contributions during marriage (verified on `flk.npc.gov.cn`).
- **Taiwan Civil Code Article 1223 Amendment (Siblings' Compulsory Portion Removed):** Passed by the Legislative Yuan on **July 28, 2026**, promulgated on **August 17, 2026**, and entering into force on **February 17, 2027** (pursuant to Article 12 of the Enforcement Act of the Part of Succession of the Civil Code).
- **重要區別提醒：** 台灣修法**僅刪除兄弟姊妹之「特留分」**，並未刪除《民法》第 1138 條第三順位之「法定繼承權」。若未立遺囑且無前順位繼承人，兄弟姊妹仍得依法繼承；立有合法遺囑排除時，自 2027-02-17 起（繼承於施行日含當日後開始者）始不受特留分扣減。

---

## 3. Repository Structure & Data Dictionary / 檔案結構

| File | Description | Format |
| :--- | :--- | :--- |
| `greater_china_marriage_inheritance_2026_v1.csv` | 12 statutory dimensions (`DIM-01` to `DIM-12`) comparing Taiwan, Mainland China, and Hong Kong, with statute citations, source URLs, and verification status. | UTF-8 CSV |
| `cross_strait_short_drama_myths_2026_v1.csv` | 10 common short-drama/short-video legal myths (`MYTH-01` to `MYTH-10`) mapped to actual Taiwan, Mainland China, and Hong Kong rules. | UTF-8 CSV |
| `CITATION.cff` | Machine-readable citation metadata for GitHub and Zenodo. | YAML |
| `.zenodo.json` | Zenodo release ingestion metadata (title, bilingual abstract, ORCID, license). | JSON |
| `LICENSE` | Creative Commons Attribution 4.0 International (CC BY 4.0). | Text |

### Key Columns (`greater_china_marriage_inheritance_2026_v1.csv`)
- `dimension_id` (`DIM-01`–`DIM-12`): Unique identifier for each comparative legal dimension.
- `category`: Domain grouping (`婚姻財產制` / `繼承制度` / `跨境規則`).
- `taiwan_rule_zh`, `taiwan_statute`, `taiwan_source_url`: Taiwan rule summary, statute reference, and official URL.
- `mainland_china_rule_zh`, `mainland_china_statute`, `mainland_china_source_url`: Mainland China rule summary, statute reference, and official portal URL.
- `hong_kong_rule_zh`, `hong_kong_statute`, `hong_kong_source_url`: Hong Kong rule summary, ordinance reference, and official portal URL.
- `effective_baseline`: Applicable effective date baseline (`2026-2027` or `2027-02-17生效`).
- `verification_status`: Honest verification audit status. Rows noting pending primary-page checks will be updated in subsequent patch releases.
- `last_checked_date`: Date of last retrieval/check (`YYYY-MM-DD`).

---

## 4. Official Source Portals / 官方來源入口

- **Taiwan (台灣｜全國法規資料庫):**
  - Civil Code (`B0000001`): https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=B0000001
  - Enforcement Act of the Part of Succession (`B0000006`): https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=B0000006
  - Act Governing Relations between the People of the Taiwan Area and the Mainland Area (`Q0010001`): https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=Q0010001
- **Mainland China (中國大陸｜國家法律法規數據庫／最高人民法院):**
  - NPC National Database of Laws and Regulations: https://flk.npc.gov.cn/
  - Supreme People's Court: https://www.court.gov.cn/
- **Hong Kong (香港｜電子版香港法例):**
  - Cap. 10 Probate and Administration Ordinance: https://www.elegislation.gov.hk/hk/cap10
  - Cap. 30 Wills Ordinance: https://www.elegislation.gov.hk/hk/cap30
  - Cap. 73 Intestates' Estates Ordinance: https://www.elegislation.gov.hk/hk/cap73
  - Cap. 182 Married Persons Status Ordinance: https://www.elegislation.gov.hk/hk/cap182
  - Cap. 192 Matrimonial Proceedings and Property Ordinance: https://www.elegislation.gov.hk/hk/cap192
  - Cap. 481 Inheritance (Provision for Family and Dependants) Ordinance: https://www.elegislation.gov.hk/hk/cap481

---

## 5. Companion Guide & Citation / 中文導讀與引用格式

- **Companion Guide（中文完整導讀與更新維護頁）:** https://inotes.tw/
- **Suggested Citation (All versions):**
  > Chen, K. Y., & Prosperity Knowledge Hub Limited. (2026). *Comparative Legal Dataset on Matrimonial Property Regimes and Inheritance Laws across Taiwan, Mainland China, and Hong Kong (2026–2027 Baseline)* [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.25627820

### Changelog / 版本更新紀錄
- **`v1.0.1` (2026-12-25):** Completed primary-page verbatim verification across Taiwan (`law.moj.gov.tw`), Mainland China (`flk.npc.gov.cn`), and Hong Kong (`elegislation.gov.hk/hk/cap10`, `cap30`, `cap73`, `cap182`, `cap192`, `cap481`). Added SPC Interpretation (II) Art. 8 (`法釋〔2025〕1號`, effective 2025-02-01) for parents' housing purchase contributions and Hong Kong 2006-02-11 estate duty abolition note.
- **`v1.0.0` (2026-12-25):** Initial public dataset release (`10.5281/zenodo.25627821`).

---

## 6. Legal Disclaimer / 免責聲明

This dataset is compiled strictly for comparative legal research, public education, and informational reference. It does not constitute legal, tax, accounting, or financial advice. Official statutory texts, judicial interpretations, and qualified local counsel should always be consulted for individual cases.
