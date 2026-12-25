# Verification record

**Checked on 25 December 2026.** This file records the last source check of `index.html` and `presentation.html`: what was verified, against which sources, and what is still open. It describes a method and its limits. It is not legal advice.

## Scope

- The ten market sections of `index.html` (twelve dimensions and five implications each), the severity scores, the comparative matrix, the timeline and the glossary.
- `presentation.html`, which was then brought into line with the corrected page.
- The European Union comparator section, added on the same day. Its record is kept apart under [European Union comparator](#european-union-comparator), and the counts under Outcome leave it out.

## Method

- Each factual statement was compared with a primary text: the publication of the regulator or legislature, an official gazette or an official law database.
- Where an official site refused automated requests, a web-archive copy or a copy on another official site was read. The Sources list says so on the entries whose link is such a copy.
- Secondary commentary was used to locate instruments, not as authority. The exceptions are listed under Known gaps.
- A statement that could not be tied to a primary text was rewritten to say that no source was found, or removed.
- Texts available only in Indonesian, Chinese, Japanese or Thai were read in the original with machine assistance. Those readings are not authoritative translations, and the page marks them.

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

- 222 instruments are listed by market under [Sources](https://regulatory-apac-regulations.vercel.app/#sources), each with issuer, date and status. The European Union comparator adds 40, which gives the 262 shown on the page.
- For 97 of them the linked text is not in English: Indonesian 27, Chinese 39, Japanese 24, Thai 7. The list shows the language on those entries.
- Three entries carry dates that could not be confirmed at source, and the list marks them: Indonesia's GR 33/2026 and POJK 8/2023, and Malaysia's Policy Document on Open Finance.
- Some instruments that the page names are not in the list: international and industry standards such as FIPS 140-3, PCI DSS and FAPI, Malaysia's AMLA 2001, India's SPDI Rules 2011, the HKMA's C-RAF 2.0 framework, and the HKMA circulars of 2019 and 2021 on remote on-boarding that the 2026 circular replaced.
- A link check on 25 December 2026, before the European Union section was added, found 221 of the page's 242 external links answering normally. Of the other 21, 16 are sites that refuse or stall automated requests, three are links the checker misreads and two are font-host addresses that are not pages.

## Known gaps

- **Japan.** The FISC Security Guidelines are a paid publication and were not read. Statements about them rest on FISC's public pages.
- **Indonesia.** The gazetted text of GR 33/2026 was not reached. Its dates come from pages of two government agencies, and the page says so. The date of POJK 8/2023 was not confirmed; its entry links to OJK's press release.
- **Thailand.** sec.or.th refused every automated request, so no rule of the Thai SEC was read; the page names the SEC only as a regulator. The Bank of Thailand's business-continuity guideline of 2008 was not read. Seven of the fourteen Thai instruments were read in Thai only, the NCSC cloud security standard among them. The other seven were read in their issuers' unofficial English translations.
- **Malaysia.** BNM's listing pages refuse automated requests. Its policy documents were read as PDFs, some of them in web-archive copies. The final Policy Document on Open Finance, reported as issued on 17 November 2026, could not be opened, so the page describes the exposure draft of 18 November 2025 and says the final text was not read. The date of BNM's AML/CFT policy document comes from a citation in BNM's e-KYC policy document. Neither AMLA 2001 nor the Act that amended it was opened at an official source. The amending Bill was read; the commencement of the amendment on 1 March 2026 and the change it makes to the Act's short title are not confirmed.
- **China.** Several ministry pages could not be opened, so copies on other government sites were read; the Sources list marks them. The clause texts of GB/T 22239-2019 and of the JR/T financial standards could not be read on the official platforms, which showed record pages only. A PBOC notice of 2017 on NetsUnion (Yin Zhi Fu [2017] No. 209) was found only in secondary sources, and the page does not cite it.
- **Hong Kong.** e-Legislation could not be read by machine, so the Ordinances were checked through gazette notices, Legislative Council papers, government press releases and regulators' documents that cite them, not through the consolidated texts. The C-RAF 2.0 control text sits on the HKMA's restricted supervisory site and was not read. pcpd.org.hk and ia.org.hk block automated fetches, so the PCPD's model-clauses guidance and the Insurance Authority's GL20 were not read; their dates come from other official documents.
- **India.** No public NPCI or RBI source was found for NPCI's hosting or connectivity requirements. The SPDI Rules 2011 are not in the Sources list.
- **Taiwan.** fsc.gov.tw refuses automated requests, so web-archive copies were read. The current status of the NCC letter of 25 September 2012 was not confirmed. FISC's Open API standards are not published. The status of Microsoft's Taiwan cloud region rests on a press report of September 2026.
- **Australia.** cyber.gov.au refuses automated requests, so the ISM was read in a web-archive copy. The commencement provision of the AML/CTF Rules 2025 could not be read; the dates in the Sources list come from the version history on the Federal Register of Legislation.
- **Cloud regions.** Statements about which providers run regions in a market rest on the vendors' own announcements and documentation.
- **Details confirmed indirectly.** A few details were confirmed only from search-result extracts of official pages that could not be opened, for example the BNM department that acts as Malaysia's financial intelligence unit and the 2015 launch of Digital India on the timeline.
- **Absence of a rule.** More than 40 lines on the page say that no rule or source was found. Each records what the texts read did not contain. None proves that no rule exists.
- **Implications.** The architectural implications are design advice. Seven implications and one dimension line are labelled as design advice or design choices where they go further than the rules cited.
- **Companion repository.** The reference architecture in `zta-financial-institution-c4-ai` was not checked against these corrections.

## European Union comparator

**Added and checked on 25 December 2026.** The section on banks supervised by the European Central Bank (ECB) is a comparator from outside APAC. It is not one of the ten markets.

- **Scope.** EU law and the ECB's own instruments as they apply to banks under ECB supervision. Member-State rules, the United Kingdom, and insurance-only or markets-only rules are left out.
- **Statements.** The section holds 64 statements: 59 lines across the twelve dimensions and five implications. They were written from the sources and were not corrections of an earlier draft, so there is no table of outcomes. Each statement is tied to passages in the official English texts, 248 passages in all, and each passage was matched word for word against a saved copy of its text.
- **Sources.** 40 instruments are listed under S.11, all in English: 30 legal acts on EUR-Lex, and 10 documents and pages of the ECB, the European Banking Authority (EBA), the European Commission and the European Parliament.
- **Texts read.** EUR-Lex answers automated requests with a holding response, so the acts were read in copies from the Publications Office of the European Union. Most were read as first published. Ten were read in a consolidated version, so that articles inserted or changed by later acts were read as they now stand: Directive 2013/36/EU (versions of 11 July 2026 and 11 January 2027), Directive (EU) 2015/849, Directive (EU) 2015/2366, Regulation (EU) No 260/2012, Regulation (EU) No 910/2014, Delegated Regulation (EU) 2018/389, Guideline (EU) 2022/912, Regulation (EU) 2024/1620, Regulation (EU) 2024/1689 and Implementing Regulation (EU) 2024/2979.
- **Links.** The 45 external links that came with the section all answered on 25 December 2026: 15 to an automated request, and the 30 EUR-Lex links in a browser, where each opened on the act named.
- **Severity scores.** Light for data localisation, for system and process localisation and for legal entity segregation, and Moderate for workload isolation. They are the author's assessment on the page's scale. Moderate is arguable for legal entity segregation, because the rules on an intermediate EU parent undertaking and on branches of third-country undertakings are binding.

Known gaps in the comparator:

- **PSD3 and the Payment Services Regulation.** The final texts were not read, and their publication in the Official Journal was not confirmed. The page relies on the European Parliament's press release of 15 December 2026 and marks both as not yet in force.
- **Proposals in progress.** The status of the digital euro Regulation, of the Financial Data Access proposal and of the Digital Omnibus proposal comes from pages of the ECB, the European Parliament and the European Commission. The ECB's opinion CON/2026/9 on the Digital Omnibus proposal could not be downloaded and was not read; the page does not cite it.
- **Identity wallets.** Whether each Member State provided a European Digital Identity Wallet by 24 December 2026 was not checked, and the page says so.
- **EBA guidelines on third-party risk (EBA/GL/2026/09).** They are final but have no application date yet. The page marks them as in transition.
- **Directives.** Directives take effect through national law. The page describes the directives' own text, and no national transposition was read.
- **Cloud regions.** Unlike the ten market sections, the comparator does not say which providers run regions in the Union.
- **Absence of a rule.** Nine lines say that no rule, or no named standard, was found. Each records what the texts named in the line did not contain. None proves that no rule exists.
- **Implications.** Two of the five implications are labelled as design advice where they go further than the rules cited.
- **Deck.** The glossary slides of `presentation.html` do not carry the five European Union entries added to the page's glossary.

## How to re-check

1. Open each link in the Sources list and compare issuer, date and status with the entry.
2. Before relying on a line in a market section, read the paragraph or article it cites.
3. After any change of fact, update the "Last reviewed" date in the masthead and `dateModified` in the JSON-LD, then `presentation.html` and this file.
