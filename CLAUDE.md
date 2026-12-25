# CLAUDE.md — `apac-regulations`

> **Scope:** Project-level memory for the APAC financial-services regulatory research reference.

## What this repo is

A **research reference** covering financial-services regulatory and technology constraints across **10 APAC markets**:

| Market | Primary Regulator(s) | Key Frameworks |
|---|---|---|
| Australia | APRA, ASIC, OAIC | CPS 234, CPS 230, Privacy Act |
| China | PBOC, NFRA, CAC | DSL, PIPL, MLPS 2.0, Cybersecurity Law |
| Hong Kong | HKMA, SFC, PCPD | SA-2, OR-2, PDPO |
| India | RBI, SEBI, MeitY | RBI Cyber Framework, DPDP Act 2023 |
| Indonesia | OJK, BI, Komdigi | OJK 11/POJK.03/2022, PDP Law (UU PDP) |
| Japan | FSA, PPC | FISC Security Guidelines, APPI |
| Malaysia | BNM, Securities Comm. | RMiT, PDPA |
| Singapore | MAS, IMDA, PDPC | MAS TRM, MAS Notice FSM-N05, PDPA |
| Taiwan | FSC, NCC | Cybersecurity Mgmt Act, PDPA |
| Thailand | BOT, SEC | BOT Notification on IT Risk, PDPA |

The brief also carries one **comparator from outside APAC**: the European Union, limited to banks supervised by the European Central Bank (EU law plus the ECB's own instruments, such as DORA, the GDPR and the ECB's guide on outsourcing cloud services). It is not one of the ten and is not ranked with them. Member-State rules, the United Kingdom, and insurance-only or markets-only rules are out of its scope.

## Coverage Domains (per market)

For each market, structure findings under:

1. **Data localisation** — must data be stored in-country? Which classes? Cross-border transfer rules.
2. **System localisation** — must systems run in-country? Disaster recovery requirements.
3. **Legal entity segregation** — must local entities have separate infra/data plane?
4. **Cloud adoption mandates** — public cloud allowed? Notification/approval thresholds? Outsourcing rules.
5. **Cyber & operational resilience** — incident reporting timelines, board-level accountability, third-party risk.
6. **Identity / KYC / AML** — local KYC norms, biometric rules, AML obligations.
7. **AI / model risk** — emerging AI governance frameworks where they exist.

## Sourcing Rules

- **Primary sources only** for normative text (regulator websites, gazetted notices, official English translations).
- **Secondary sources** (Big 4 advisories, law firm bulletins) acceptable as interpretation aids — always cite alongside the primary.
- **Date every claim** — APAC regulation moves fast; an unsourced "as of" claim ages badly.
- **No machine translation as authoritative** — flag where only an unofficial translation is available.

## What This Repo Is NOT

- **Not legal advice.** Every page should make this clear in a banner.
- **Not a snapshot in time** — must track which regulations are in force, in transition, in consultation.
- **Not exhaustive** — focused on **financial services + cloud + cyber**. Tax, employment, consumer protection are out of scope unless they touch the above.

## Structure & File Conventions

- `index.html` is the brief: one section per market (`#indonesia` to `#thailand`), then the European Union comparator (`#eu`), then the comparative matrix (`#matrix`), the glossary and the per-market list of primary sources (`#sources`).
- `presentation.html` is a slide deck derived from `index.html`: update it whenever the page's facts change.
- `VERIFICATION.md` records the last source check: what was verified, against which sources, and the known gaps.
- Living document: the page carries a **"Last reviewed"** date in the masthead and in the JSON-LD `dateModified`; update both when facts change.

## Companion Repo

- The `zta-financial-institution-c4-ai` reference architecture references this repo for regional constraints. When updating regulatory facts here, consider whether the C4 reference needs a companion update.

## What NOT to Do

- **Don't paraphrase a regulation in a way that could be read as legal interpretation.** Quote the source, then summarise — never invert.
- **Don't reproduce regulator text verbatim** beyond fair-use snippets — link to the primary.
- **Don't generalise across "APAC"** — every market is materially different. Comparison tables are fine; sweeping statements are not.
- **Don't include screenshots of paywalled content.**

## When Asked to Add a Market

Push back if the market doesn't have a financial-services regulator with public English-language guidance — better to keep the set tight and accurate than broad and stale.
