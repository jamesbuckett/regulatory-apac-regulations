# Verification record

**Checked on 25 December 2026.** This file records the last source check of `index.html` and `presentation.html`: what was verified, against which sources, and what is still open. It describes a method and its limits. It is not legal advice.

## Scope

- The ten market sections of `index.html` (twelve dimensions and five implications each), the severity scores, the comparative matrix, the timeline and the glossary.
- `presentation.html`, which was then brought into line with the corrected page.

## Method

- Each factual statement was compared with the primary text: the publication of the regulator or legislature, an official gazette or an official law database. Secondary commentary was used only to locate instruments.
- A statement that could not be tied to a primary text was rewritten to say that no source was found, or removed.
- Texts that exist only in Indonesian, Chinese, Japanese or Thai were read in the original with machine assistance. Those readings are not authoritative translations, and the page marks them.

## Outcome

| Result | Statements |
|---|---|
| Confirmed as written | 241 |
| Imprecise, reworded to match the source | 194 |
| Out of date, updated | 72 |
| Wrong, corrected | 60 |
| No primary source found, rewritten to say so or removed | 59 |
| **Total** | **626** |

Three severity scores changed as a result:

- India, system and process localisation: Strict to Moderate
- Australia, data localisation: None to Light
- Thailand, data localisation: Light to Moderate

## Sources

- 222 instruments are listed by market under [Sources](https://regulatory-apac-regulations.vercel.app/#sources), each with issuer, date, status and language.
- 97 of them were read in a language other than English: Indonesian 27, Chinese 39, Japanese 24, Thai 7.
- Three dates in the list could not be confirmed at source and are marked there.
- A link check on 25 December 2026 found 221 of the page's 242 external links answering normally. Of the other 21, 16 are sites that refuse or stall automated requests, three are links the checker misreads and two are font-host addresses that are not pages.

## Known gaps

- **Japan.** The FISC Security Guidelines are a paid publication and were not read. Statements about them rest on FISC's public pages.
- **Indonesia.** The gazetted text of GR 33/2026 was not reached, so its dates come from a government agency notice. POJK 8/2023 is dated from OJK's press release only.
- **Thailand.** sec.or.th refuses automated requests, so SEC rules were not checked. The BOT business-continuity guideline of 2008 was not read. The NCSC cloud security standard exists only in Thai.
- **Malaysia.** bnm.gov.my refuses automated requests, so BNM policy documents were read in web-archive copies. The final Open Finance policy document (17 November 2026) could not be opened. The Act amending AMLA 2001 was not opened, and AMLA 2001 is not in the Sources list.
- **China.** Several ministry pages could not be opened, so copies on other government sites were used and are marked in the Sources list. The texts of GB/T 22239-2019 and of the JR/T financial standards could not be read on the official platforms, which showed record pages only. One PBOC notice of 2017 was found only in secondary sources.
- **Hong Kong.** The C-RAF 2.0 control text is restricted to institutions. pcpd.org.hk and ia.org.hk block automated fetches. e-Legislation pages render by script and were not machine-read.
- **India.** NPCI data-centre arrangements could not be verified from public sources. The SPDI Rules 2011 are not in the Sources list.
- **Taiwan.** fsc.gov.tw refuses automated requests, so web-archive copies were read. The current status of the NCC letter of 25 September 2012 was not confirmed.
- **Australia.** cyber.gov.au refuses automated requests, so the ISM was read in a web-archive copy. The commencement section of the AML/CTF Rules 2025 could not be read.
- **Cloud regions.** Statements about which providers run regions in a market rest on the vendors' own announcements.
- **Absence of a rule.** 44 statements on the page say that no rule or source was found. Each records what the texts read did not contain. None proves that no rule exists.
- **Implications.** The architectural implications are design advice. Seven are labelled as design advice or design choices where they go further than the rules cited.
- **Companion repository.** The reference architecture in `zta-financial-institution-c4-ai` was not checked against these corrections.

## How to re-check

1. Open each link in the Sources list and compare issuer, date and status with the entry.
2. Before relying on a line in a market section, read the paragraph or article it cites.
3. After any change of fact, update the "Last reviewed" date in the masthead and `dateModified` in the JSON-LD, then `presentation.html` and this file.
