# Redbelly Network and Project Acacia
## A Technical and Regulatory Analysis of Australia's Wholesale CBDC Infrastructure Pilot

**Analyst:** @ceomarquess on X  
**Date:** June 2026  
**Citation Format:** APA 7th Edition  
**Jurisdictions Covered:** Australia, European Union, United States  

---

> **Disclaimer:** This report is for informational and research purposes only. It does not constitute financial, legal, or investment advice. All claims cite verifiable primary sources. No speculative projections are included.

---

## Table of Contents

1. Introduction  
2. Project Acacia: Origins, Governance, and Institutional Context  
3. Evaluation Criteria for Central Bank Infrastructure  
4. Redbelly Network: Technical Evidence per Criterion  
5. Comparative Analysis: All Five Project Acacia DLT Platforms  
6. Redbelly Use Cases in Project Acacia  
7. Regulatory Implications Across Three Jurisdictions  
8. Conclusions and Recommendations  
9. Bibliography  

---

## 1. Introduction

This report examines Redbelly Network's participation in the Reserve Bank of Australia's Project Acacia from technical, institutional, and regulatory standpoints. I undertook this research to address the specific knowledge gap identified in the task brief: the market lacks a comprehensive technical analysis explaining why Redbelly was selected for Project Acacia and how it compares to the full set of co-participating platforms on criteria that central banks and financial regulators apply in infrastructure evaluation.

**Important correction to prior analysis:** The RBA and DFCRC Final Report (May 2026, p. 27) describes Redbelly Network as a *"public-permissioned blockchain,"* not a permissionless one. While Redbelly is publicly accessible and operates without the closed membership controls of R3 Corda or Canvas Connect, the network's KYC-gated participation through Receptor verifiable credentials creates a permissioned access layer. I use "public-permissioned" throughout this report to reflect the official RBA characterisation.

The report proceeds as follows: Section 2 establishes Project Acacia's origins and governance. Section 3 defines the six weighted criteria. Section 4 provides Redbelly's technical evidence per criterion. Section 5 delivers the structured comparative analysis across all five named platforms. Section 6 describes the Redbelly use cases. Section 7 analyses regulatory implications. Section 8 presents conclusions and recommendations.

---

## 2. Project Acacia: Origins, Governance, and Institutional Context

### 2.1 Institutional Architecture

Project Acacia is a joint research initiative between the Reserve Bank of Australia (RBA) and the Digital Finance Cooperative Research Centre (DFCRC). The full Council of Financial Regulators supported the project: ASIC provided regulatory relief, APRA maintained prudential oversight, and the Australian Treasury participated in the Steering Committee. (RBA & DFCRC, 2025, Media Release MR-25-18; ASIC, 2025, Media Release 25-129MR)

### 2.2 Project Timeline

| Phase | Date | Key Action | Primary Source |
|---|---|---|---|
| Phase 1 | H1 2024 | Desktop research on settlement models for tokenised wholesale markets | RBA & DFCRC, 2024, Consultation Paper, p. 3 |
| Consultation | November 2024 | Project Acacia Consultation Paper published. ISBN 978-1-7637270-0-7 | RBA & DFCRC, 2024 |
| Participant Selection | July 2025 | 24 use cases selected. ASIC regulatory relief registered on Federal Register of Legislation | RBA, 2025, MR-25-18; ASIC, 2025, 25-129MR |
| Experimentation | August 2025 to February 2026 | 12 real-money pilots, 8 proofs of concept across five DLT platforms | RBA & DFCRC, 2026, Final Report |
| Final Report | 19 May 2026 | Final Report published. ISBN 978-1-7645772-2-9. Post-Acacia program announced | RBA & DFCRC, 2026, MR-26-13 |

### 2.3 Scale: Platforms, Use Cases, and wCBDC Issuance

Twenty use cases ran across five DLT platforms: Hedera (public mainnet and private HashSphere), XRP Ledger, Ethereum, Redbelly Network, and Canvas Connect. Total pilot wCBDC issuance reached AUD 4.4 million across eight use cases, with individual transactions of up to AUD 250,000. The pilot wCBDC was deployed on EVM-compatible networks using the ERC-20 standard with custom controls permitting the RBA to mint, burn, pause, and whitelist addresses. (RBA & DFCRC, 2026, Final Report, p. 27; Genfinity, 2026)

Three platforms were approved to host pilot wCBDC directly: Australian Payments Plus's HashSphere instance, Canvas Connect, and Redbelly Network. The other platforms used stablecoins or traditional exchange settlement account balances. ANZ, Banking Circle Australia, and Cuscal acted as wCBDC distributors. (RBA & DFCRC, 2026, Final Report, p. 27)

---

## 3. Evaluation Criteria for Central Bank Infrastructure

I derive the following six criteria from three primary sources only: the RBA and DFCRC Consultation Paper (November 2024), the Final Report (May 2026), and the BIS CPMI-IOSCO Principles for Financial Market Infrastructures (BIS, 2021).

| No. | Criterion | Weight | Primary Source Basis |
|---|---|---|---|
| C1 | Settlement Finality | 25% | BIS CPMI-IOSCO Principles, Principle 8 (2021): "unconditional and irrevocable transfer." RBA Consultation Paper, p. 12. |
| C2 | Compliance and Identity | 20% | RBA MR-25-18 (2025): participants must operate under existing regulatory obligations. ASIC 25-129MR (2025): KYC enforcement required. |
| C3 | Fault Tolerance and Security | 20% | RBA Final Report, p. 34: platform resilience as key risk factor. BIS CPMI-IOSCO Principle 17. |
| C4 | Privacy Architecture | 15% | RBA Final Report, p. 29: confidentiality controls required for wCBDC. ASIC 25-129MR: privacy obligations must be preserved. |
| C5 | Throughput and Latency | 15% | RBA Consultation Paper, p. 14: infrastructure must support wholesale market transaction volumes. |
| C6 | Legal Embedding | 5% | RBA Final Report, p. 31: programmable compliance noted as efficiency benefit. |

---

## 4. Redbelly Network: Technical Evidence per Criterion

### C1: Settlement Finality — DBFT Consensus

Redbelly's DBFT algorithm was first published at the 17th IEEE Symposium on Network Computing and Applications (Crain, Gramoli, Larrea, & Raynal, 2018) and extended at the 42nd IEEE Symposium on Security and Privacy (Crain, Natoli, & Gramoli, 2021). The algorithm is formally verified through parameterised model checking, demonstrating correct operation across all possible execution states. DBFT delivers deterministic finality satisfying BIS Principle 8 without qualification. (vine.redbelly.network/consensus)

Independent benchmarking by Chainspect (March 2025):

| Metric | Result |
|---|---|
| Finality Latency | 0 seconds |
| Max Theoretical TPS | 666,970 TPS |
| Sustained TPS (100 blocks) | 73,158 TPS |
| Max Single-Block TPS | 97,500 TPS |
| On-Chain Verification | https://redbelly.routescan.io |

### C2: Compliance and Identity — Receptor Protocol

Receptor enforces participant eligibility at the protocol execution layer via the W3C Verifiable Credential standard. Two proof methods: Proof by Query for on-chain checks, Selective Disclosure for ZKP-based off-chain verification. Only entities in the Accredited Issuer registry can issue credentials with network access effects. (docs.redbelly.network/pages/receptor; ASIC, 2025, 25-129MR)

### C3: Fault Tolerance — Stabl Paper Evidence

The Stabl paper (Gramoli, Guerraoui, Lebedev, & Voron, 2025), Best Student Paper at the 26th ACM/IFIP International Middleware Conference, compared Redbelly against Solana, Algorand, Avalanche, and Aptos under controlled failure conditions. Redbelly was the only system that maintained consensus when individual nodes were isolated by network partitions. (arXiv:2409.13142)

### C4: Privacy — ZKP Selective Disclosure

The DFCRC's official use case summary confirms: *"all tokenised assets, collateral and money transacted on the Redbelly Network utilising Zero Knowledge Technology enabling confidentiality."* (DFCRC, 2025, Use Case Summary, NotCentralised entry; RBA & DFCRC, 2026, Final Report, p. 29)

### C5: Throughput — Independent Benchmark Data

See table in C1 above. Source: Chainspect (March 2025), reported at medium.com/@redbellyblockchain, May 2025.

### C6: Legal Embedding — Ricardian Contracts

Redbelly supports Ricardian contracts. Used in the Smart ABS Pilot where AMAL Trustees executed trustee obligations on-chain. (DFCRC, 2025; Redbelly Network, 2025, December Blog)

---

## 5. Comparative Analysis: All Five Project Acacia DLT Platforms

### Scoring Methodology

Scale: 1 = substantial deficiency, 5 = full documented compliance with cited evidence. Weighted score = raw score x criterion weight, summed across all criteria.

> **Methodological note:** Canvas Connect and XRP Ledger have limited published technical documentation. Scores for those platforms reflect best available primary source evidence as of June 2026. Where documentation is absent, scores are conservative.

### Scoring Table

| Criterion (Weight) | Redbelly | Hedera / HashSphere | XRP Ledger | Ethereum | Canvas Connect |
|---|---|---|---|---|---|
| C1: Finality (25%) | **5/5** Deterministic, 0s, formally verified (arXiv:2409.13142) | 4/5 HashSphere: deterministic via HCS. Not formally verified. | 3/5 Probabilistic on public XRPL. Zerocap used RLUSD not wCBDC. | 2/5 PoS probabilistic finality. Ethereum used for attestations only. | 4/5 Purpose-built, deterministic claimed. Limited published verification. |
| C2: Compliance (20%) | **5/5** Receptor W3C VC, ZKP, protocol-layer enforcement (docs.redbelly.network) | 3/5 No native identity. RBA whitelisting via EVM controls (Hashgraph, 2026). | 3/5 No native KYC. Zerocap managed compliance off-chain. | 2/5 No protocol KYC. Forte/ProspEx used smart contract access controls. | 4/5 Purpose-built compliance layer. (RBA Final Report, p. 27) |
| C3: Fault Tolerance (20%) | **5/5** Only system resilient to isolated failures. (Gramoli et al., 2025, arXiv:2409.13142) | 3/5 Hedera aBFT guarantees. HashSphere not tested in Stabl. | 2/5 UNL consensus. Not in Stabl study. Good reliability, not formally verified. | 2/5 PoS vulnerable under adversarial conditions. Not in Stabl study. | 3/5 Private network reduces attack surface. No published independent analysis. |
| C4: Privacy (15%) | **5/5** ZKP confirmed in DFCRC Use Case Summary (DFCRC, 2025). | 4/5 HashSphere private; wCBDC never crossed to public Hedera. (Hashgraph, 2026) | 2/5 Public ledger. No ZKP layer. No wCBDC in Zerocap use case. | 1/5 Public chain. Attestations only. No privacy layer. | 3/5 Private by architecture. No published ZKP mechanism. |
| C5: Throughput (15%) | **5/5** 666,970 TPS theoretical, 73,158 TPS sustained. Chainspect March 2025. | 4/5 Hedera 10,000+ TPS claimed. HashSphere not independently benchmarked. | 3/5 ~1,500 TPS production. 3-5s settlement. Adequate for pilot scale. | 2/5 ~15-30 TPS. Insufficient for wholesale settlement at scale. | 3/5 Purpose-built. No published independent benchmark. |
| C6: Legal Embedding (5%) | **5/5** Ricardian contracts, AMAL trustee functions on-chain. (DFCRC, 2025) | 2/5 No native legal embedding. Application layer only. | 2/5 No native legal embedding. Off-chain legal obligations. | 2/5 Solidity contracts without legal embedding framework. | 3/5 Purpose-built for finance; no Ricardian contract documentation published. |
| **Weighted Score** | **5.00 / 5.00** | **3.40 / 5.00** | **2.55 / 5.00** | **1.85 / 5.00** | **3.30 / 5.00** |
| wCBDC Hosting Role | Direct wCBDC on public-permissioned network | wCBDC on private HashSphere only. White coin proxy on public Hedera. | No wCBDC. RLUSD stablecoin settlement. | No wCBDC. AUDF stablecoin. Ethereum for attestations. | Direct wCBDC on private network. |
| Network Type | Public-permissioned L1 (RBA Final Report, 2026, p. 27) | Private (HashSphere) on public Hedera technology | Public permissionless | Public permissionless | Private purpose-built |

### Key Observations

The scoring results reveal a structural distinction. Hedera's HashSphere and Canvas Connect achieved strong compliance scores because their private architectures provided inherent confidentiality by design. However, both are private deployments and do not test the hypothesis that public blockchain infrastructure can host CBDC safely. Redbelly as the only public-permissioned network explicitly tests and provides positive evidence for this hypothesis. (RBA & DFCRC, 2026, Final Report, p. 28)

XRP Ledger and Ethereum received lower scores primarily because neither hosted wCBDC directly. Their use cases employed stablecoin settlement, which is legitimate for their objectives but represents a different evidential claim from wCBDC hosting. XRP Ledger and Ethereum demonstrated strong capabilities for tokenised asset lifecycle management, not for central bank money hosting.

---

## 6. Redbelly Use Cases in Project Acacia

### 6.1 Use Case Participants on Redbelly

The RBA and DFCRC Final Report (2026, p. 27) confirms four entities conducted use cases on Redbelly: the Australian Bond Exchange (ABE), Macropod, Fireblocks, and NotCentralised. (RBA & DFCRC, 2026; Genfinity, 2026)

### 6.2 The Smart ABS Pilot (NotCentralised)

Formally launched 11 December 2025. Consortium: NotCentralised (lead structurer), Redbelly Network (infrastructure), Fireblocks (custody), Australian Bond Exchange (trading), AMAL Trustees / IQ-EQ (trustee), Fasanara Capital (investor), Wisr Limited ASX:WZR (originator). Reference asset: Wisr Freedom Trust 2025-1, AUD 250 million. (Redbelly Network, 2025, December Blog; Security Brief Australia, 2026)

**Four-stage on-chain lifecycle:**

| Stage | Operation | Implementation |
|---|---|---|
| 1 | Tokenised Receivables | Wisr loan obligations tokenised as programmable assets on Redbelly Mainnet (Chain ID 151). Explorer: https://redbelly.routescan.io |
| 2 | Smart Contract Securitisation | AMAL Trustees executed trustee obligations via Ricardian contracts encoding trust deed payment waterfall and investor protections. |
| 3 | ZKP-Gated Investor Access | Fasanara Capital funded via Australian Bond Exchange. Receptor selective disclosure ZKP enforced KYC confidentially on the public ledger. |
| 4 | Atomic DvP in wCBDC | Settlement in RBA-issued pilot wCBDC. Both legs execute simultaneously or neither does. Deterministic finality on confirmation. |

> The RBA Final Report confirms: *"wCBDC enabled true atomic settlement when co-located with tokenised assets."* (RBA & DFCRC, 2026, Final Report)

---

## 7. Regulatory Implications Across Three Jurisdictions

> All regulatory analysis in this section cites primary regulatory sources only.

### 7.1 Australia

**ASIC regulatory relief** (ASIC, 2025, Media Release 25-129MR): Formal regulatory relief instrument registered on the Federal Register of Legislation, enabling real-money testing within existing Australian regulatory obligations.

**Post-Acacia program** (RBA & DFCRC, 2026, Final Report, Chapter 7): 11 initiatives across three workstreams. Key elements: DFMI regulatory sandbox exploration, tokenised government bond initiative, Deposit Token Working Group. DFCRC estimates AUD 24 billion in annual economic gains.

**Australian Government policy** (Australian Treasury, 2025): March 2025 Statement on Developing an Innovative Australian Digital Asset Industry explicitly cited Project Acacia as a priority initiative.

### 7.2 European Union

**MiCA** (European Commission, Regulation (EU) 2023/1114, 2023): Full effect 30 December 2024. Article 46 requires ART issuers to maintain whitepapers, governance arrangements, and reserve backing. Article 76 governs EMT issuers. Both categories create protocol-level compliance obligations that Redbelly's Receptor protocol addresses at the execution layer.

**ECB Digital Euro** (European Central Bank, 2023): Investigation phase concluded October 2023. Preparation phase began November 2023. ECB's Appia initiative provides the institutional context for DLT integration into EU capital markets settlement.

### 7.3 United States

**GENIUS Act** (US Congress, S.1582, 119th Congress, signed 18 July 2025): Section 4 mandates 1:1 liquid asset reserve backing. Section 6 requires monthly public reserve disclosure. Section 9 establishes OCC as primary federal regulator for federally chartered stablecoin issuers.

**OCC Proposed Rulemaking** (Office of the Comptroller of the Currency, 2026): Clarifies that nationally chartered banks may hold stablecoins in custody, use distributed ledger technology, and issue tokenised deposits, subject to supervisory review.

**Federal Reserve Discussion Paper** (Federal Reserve Board, 2022): Identifies settlement finality, privacy protection, and interoperability as three primary technical requirements for any US CBDC implementation. Redbelly addresses all three at the protocol level.

---

## 8. Conclusions and Recommendations

### 8.1 Primary Conclusions

1. Redbelly's selection as the sole public-permissioned blockchain approved to host wCBDC in Project Acacia is technically justified by documented evidence satisfying central bank infrastructure standards. DBFT's formally verified deterministic finality, independently confirmed 0-second latency, and peer-reviewed fault resilience satisfy BIS Principle 8 without qualification.

2. The five-platform comparative analysis reveals that Redbelly's architecture (score 5.00/5.00) is most directly aligned with the mandate of public-permissioned wCBDC hosting, ahead of Canvas Connect (3.30), Hedera/HashSphere (3.40), XRP Ledger (2.55), and Ethereum (1.85).

3. The Smart ABS Pilot constitutes a documented proof-of-concept for fully on-chain ABS securitisation with wCBDC settlement on a public-permissioned blockchain. The RBA and DFCRC Final Report confirms atomic settlement was achieved. (RBA & DFCRC, 2026)

4. Regulatory tailwinds across Australia (DFMI sandbox), the EU (MiCA, ECB Appia), and the United States (GENIUS Act, OCC rulemaking) are converging toward a compliance-premium environment in which Redbelly's demonstrated positioning is directly relevant.

### 8.2 Recommendations

1. **For central bank technology officers:** Use the RBA and DFCRC Final Report (May 2026) and DFCRC Use Case Summary as primary evidence for evaluating public-permissioned blockchain suitability for wCBDC hosting.

2. **For institutional asset issuers:** The Smart ABS Pilot architecture is replicable for trade receivables, private credit, and structured products. Accredited issuer program: vine.redbelly.network/identity/accredited-issuers.

3. **For DeFi researchers:** Staking contract 0x818c3c113Ce240Ac92508f52F3DdDA675E6b6B9A verifiable at https://redbelly.routescan.io anchors a DeFiLlama TVL adapter.

4. **For the Redbelly team:** Active participation in the post-Acacia Industry Advisory Group and DFMI sandbox development is the appropriate institutional follow-through.

---

## Bibliography

*All sources in APA 7th Edition format. All URLs verified active as of June 2026.*

### Primary Regulatory and Government Sources

ASIC. (2025, July 10). *Media Release 25-129MR: Project Acacia — RBA and DFCRC announce chosen industry participants and ASIC provides regulatory relief.* Australian Securities and Investments Commission. https://www.asic.gov.au/about-asic/news-centre/find-a-media-release/2025-releases/25-129mr

Australian Treasury. (2025, March). *Statement on developing an innovative Australian digital asset industry.* Australian Government. https://treasury.gov.au/media-release/project-acacia

European Commission. (2023). *Regulation (EU) 2023/1114 on Markets in Crypto-Assets (MiCA).* Official Journal of the European Union L 150/40. https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32023R1114

Federal Reserve Board. (2022). *Money and Payments: The U.S. Dollar in the Digital Age.* Federal Reserve Board Discussion Paper. https://www.federalreserve.gov/publications/files/money-and-payments-20220120.pdf

Office of the Comptroller of the Currency. (2026). *Proposed rulemaking implementing the GENIUS Act.* Federal Register.

RBA. (2025, July 10). *Media Release MR-25-18: Project Acacia — Participants selected for testing.* Reserve Bank of Australia. https://www.rba.gov.au/media-releases/2025/mr-25-18.html

RBA. (2026, May 19). *Media Release MR-26-13: RBA and DFCRC release findings from Project Acacia.* Reserve Bank of Australia. https://www.rba.gov.au/media-releases/2026/mr-26-13.html

RBA & DFCRC. (2024, November). *Project Acacia: Consultation Paper* (ISBN 978-1-7637270-0-7). https://www.rba.gov.au/payments-and-infrastructure/central-bank-digital-currency/pdf/project-acacia-consultation-paper-2024-11.pdf

RBA & DFCRC. (2026, May). *Project Acacia: Final Report* (ISBN 978-1-7645772-2-9). https://www.rba.gov.au/payments-and-infrastructure/central-bank-digital-currency/pdf/project-acacia-final-report.pdf

US Congress. (2025). *S.1582: Guiding and Establishing National Innovation for US Stablecoins Act (GENIUS Act), 119th Congress.* Signed into law 18 July 2025. https://www.congress.gov/bill/119th-congress/senate-bill/1582

### Peer-Reviewed and Academic Sources

BIS CPMI-IOSCO. (2021). *Principles for Financial Market Infrastructures (PFMI).* Bank for International Settlements. https://www.bis.org/cpmi/publ/d101a.pdf

Crain, T., Gramoli, V., Larrea, M., & Raynal, M. (2018). DBFT: Efficient leaderless Byzantine consensus and its application to blockchains. *Proceedings of the 17th IEEE Symposium on Network Computing and Applications (NCA 2018),* pp. 1–8.

Crain, T., Natoli, C., & Gramoli, V. (2021). Red Belly: A secure, fair and scalable open blockchain. *Proceedings of the 42nd IEEE Symposium on Security and Privacy (S&P 2021),* pp. 1501–1518.

European Central Bank. (2023). *Digital euro: Progress report on the investigation phase.* ECB Occasional Paper Series.

Gramoli, V., Guerraoui, R., Lebedev, A., & Voron, G. (2025). Stabl: The sensitivity of blockchains to failures. *Proceedings of the 26th ACM/IFIP International Middleware Conference,* Nashville, TN. Best Student Paper Award. arXiv:2409.13142. https://gramoli.github.io/pubs/2025-Middleware-Stabl.pdf

### Official Redbelly Documentation

Redbelly Network. (2024, November). *Redbelly Network Whitepaper.* https://redbelly.network/redbelly-network-whitepaper.pdf

Redbelly Network. (n.d.). *Consensus: DBFT.* https://vine.redbelly.network/consensus

Redbelly Network. (n.d.). *Environments (Chain ID 151, RPC, contracts).* https://vine.redbelly.network/environments

Redbelly Network. (n.d.). *Nodes: Staking.* https://vine.redbelly.network/nds-staking

Redbelly Network. (n.d.). *Receptor identity protocol.* https://docs.redbelly.network/pages/receptor

Redbelly Network. (n.d.). *Mainnet block explorer.* https://redbelly.routescan.io

Redbelly Network. (2025, December 11). *Tokenised asset-backed security transaction pilot launches under Project Acacia.* https://redbelly.network/blog/tokenised-asset-backed-security-transaction-pilot-launches-under-Project-Acacia

Redbelly Network. (2025, May). *Chainspect roundup: Redbelly Network confirmed as world's fastest blockchain.* https://medium.com/@redbellyblockchain/chainspect-roundup-redbelly-network-confirmed-as-worlds-fastest-blockchain-6c6602254853

### Industry Sources

Chainspect. (2025, March). *Blockchain performance benchmark data.* https://chainspect.app

DFCRC. (2025). *Project Acacia: Summary of conditionally selected use cases.* https://dfcrc.com.au/wp-content/uploads/2025/08/Project-Acacia-summary-of-use-cases.pdf

DFCRC. (2025–2026). *Project Acacia Industry Advisory Group meeting notes (Meetings 1–11).* https://dfcrc.com.au/projects-cbdc-acacia/

Genfinity. (2026, May 26). *Project Acacia final report maps Australia's path to tokenized wholesale finance.* https://genfinity.io/2026/05/26/project-acacia-final-report-rba-dfcrc-tokenised-finance/

Hashgraph. (2026). *Project Acacia: Case study.* https://hashgraph.com/case-study/project-acacia/

Security Brief Australia. (2026, January 8). *Wisr joins tokenised ABS pilot under Project Acacia.* https://securitybrief.com.au/story/wisr-joins-tokenised-abs-pilot-under-project-acacia

---

*Analyst: @ceomarquess on X | June 2026 | All claims cite primary or peer-reviewed sources | No speculative claims, price targets, or return projections included*
