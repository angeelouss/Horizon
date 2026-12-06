---
layout: default
title: "Horizon Summary: 2026-12-06 (EN)"
date: 2026-12-06
lang: en
---

> From 208 items, 31 important content pieces were selected

---

**AI News \(Tomorrow\)**
1. [Anthropic and OpenAI restrict access to undisclosed cryptography findings](#item-ai-news-1) ⭐️ 8.5/10
2. [Nvidia Delays 10-Q Filing Amid Board Probe of CEO and Export-Control Review](#item-ai-news-2) ⭐️ 8.0/10
3. [Senate Grills Nvidia&\#x27;s Jensen Huang Over Chip Diversion to China](#item-ai-news-3) ⭐️ 8.0/10
4. [OpenAI Claims Disproof of Smooth 4D Poincaré Conjecture, Pending Review](#item-ai-news-4) ⭐️ 8.0/10
5. [Warren says Nvidia CEO Huang lied to Congress, calls for prosecution referral](#item-ai-news-5) ⭐️ 7.5/10
6. [Crypto Firms Race to Upgrade Security Over AI Encryption Concerns](#item-ai-news-6) ⭐️ 7.5/10
7. [MiniMax M4 debuts with domestic-chip support as shares jump up to 42%](#item-ai-news-7) ⭐️ 7.5/10
8. [Jensen Huang Faces Closed-Door House Scrutiny Over Nvidia Chip Exports](#item-ai-news-8) ⭐️ 7.5/10
9. [DoorDash Breach Exposes Contact Details; Company Cites &\#x27;Automated AI Tools&\#x27;](#item-ai-news-9) ⭐️ 7.0/10
10. [OpenAI and AWS Expand Partnership for Enterprise Cyber Defense and AI](#item-ai-news-10) ⭐️ 7.0/10
11. [Google&\#x27;s Gemini 4 Live models promise much faster voice replies](#item-ai-news-11) ⭐️ 7.0/10
12. [Anthropic Delays Next Model Pretraining Six Weeks for Safety and Security Work](#item-ai-news-12) ⭐️ 7.0/10
13. [OpenAI Sues Apple Over Trade Secrets and Supplier Access](#item-ai-news-13) ⭐️ 7.0/10
14. [Jensen Huang&\#x27;s House testimony transcript shows repeated &\#x27;I do not recall&\#x27; answers](#item-ai-news-14) ⭐️ 7.0/10
15. [OpenAI&\#x27;s Annualized Revenue Reportedly Flat Near $50B, Below Projections](#item-ai-news-15) ⭐️ 7.0/10
16. [Huang&\#x27;s Testimony Widens Congressional Scrutiny of Nvidia Chip Exports](#item-ai-news-16) ⭐️ 7.0/10
17. [Hugging Face Blog Announces Qwen 4 With On-Device Positioning](#item-ai-news-17) ⭐️ 7.0/10
18. [Huang&\#x27;s Senate Testimony on China Chip Smuggling Could Aid Nvidia Investor Suits](#item-ai-news-18) ⭐️ 7.0/10
19. [OpenAI Says Ad Business Reached $3B Annualized Run Rate](#item-ai-news-19) ⭐️ 7.0/10
20. [MI6 Chief Urges AI Crisis Hotlines With China](#item-ai-news-20) ⭐️ 7.0/10
21. [DeepSeek Safety Policy May Keep Top Models Closed-Weight](#item-ai-news-21) ⭐️ 7.0/10
22. [Nvidia B300 Server Prices Rise 50% on China&\#x27;s Grey Market](#item-ai-news-22) ⭐️ 7.0/10
23. [Nvidia&\#x27;s Huang Denies Sharing Chip Secrets at Closed-Door Congressional Hearing](#item-ai-news-23) ⭐️ 7.0/10
24. [Tencent, Alibaba, ByteDance Shift Part of 2027 Nvidia Budgets to Domestic Chips](#item-ai-news-24) ⭐️ 7.0/10
25. [Ai2&\#x27;s DR Tulu 2 Trains a 4B Research Agent in a $17.52 Simulated Web](#item-ai-news-25) ⭐️ 7.0/10
26. [YouTube Excludes &\#x27;Fully AI&\#x27; Songs From Music Payouts and Adds Voice Detection](#item-ai-news-26) ⭐️ 7.0/10
27. [Amazon Requires Pre-Approval for AI-Enabled Children&\#x27;s Toys](#item-ai-news-27) ⭐️ 6.5/10
28. [OpenAI and Apollo Research dispute scope of independent safety evaluation access](#item-ai-news-28) ⭐️ 6.5/10
29. [Ai2 Releases Molmo 3 With 3D Understanding and Grounding](#item-ai-news-29) ⭐️ 6.5/10
30. [DeepSeek open-sources Huawei Ascend inference code for V4.1 Flash](#item-ai-news-30) ⭐️ 6.5/10
31. [Anthropic CEO backs US-China AI incident hotline, drawing chip-control criticism from Chinese commentators](#item-ai-news-31) ⭐️ 6.5/10

---

## AI News \(Tomorrow\)

<a id="item-ai-news-1"></a>
### [Anthropic and OpenAI restrict access to undisclosed cryptography findings](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 8.5/10

Anthropic and OpenAI issued a joint statement saying they have made recent advances in cryptography. They have restricted access to these findings, tightened security around their most capable models, and are not publishing their methods or exact discovery timelines. The source material available here does not state what was found, so claims that public-key encryption has been weakened remain unverified speculation.

hackernews · aghuang · Dec 5, 17:22 · [Discussion](https://news.ycombinator.com/item?id=50775641)

**「Background on public-key cryptography and earlier elliptic-curve work」** Public-key schemes such as RSA and elliptic-curve cryptography protect web traffic and digital signatures, and NIST has published post-quantum standards as a successor path; the joint statement reports weaknesses in some online cryptography but says those standards are unaffected. Horizon&\#x27;s October 18 digest reported that Anthropic&\#x27;s Claude traced the seed values of five NIST elliptic curves to the C library&\#x27;s lrand48 generator seeded with a Unix timestamp, which addressed long-standing suspicion of a hidden backdoor while leaving the B-163 seed unexplained. That earlier work concerned curve parameter origins rather than attacks on key strength, so it does not establish what the current findings are.

**「Impact」** Security teams and organizations that rely on public-key cryptography cannot currently assess whether their algorithms or key sizes are affected, because the statement withholds the specifics of the findings.

**「Community discussion」** Commenters questioned the secrecy, with one arguing that defenders need the information for risk management and that both companies&\#x27; independent discoveries suggest others could find the same issue. Another commenter pointed out that the statement&\#x27;s claim that slowing research will not stop adversaries seems at odds with restricting access, while a linked hypothesis about reduced elliptic-curve key strength remains unconfirmed.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent advances in ...</a></li>
<li><a href="https://www.anthropic.com/research/ecdsa-curve-origins">2026-10-18 — Claude traces origins of NIST elliptic curve seeds to lrand48</a></li>

</ul>
</details>

**Tags**: `#AI and cryptography`, `#frontier AI labs`, `#encryption security`, `#joint disclosure`, `#restricted research`

---

<a id="item-ai-news-2"></a>
### [Nvidia Delays 10-Q Filing Amid Board Probe of CEO and Export-Control Review](https://techcrunch.com/2026/12/04/in-new-sec-filing-nvidia-faults-its-own-bosses-as-huang-probe-continues/) ⭐️ 8.0/10

Nvidia missed its routine deadline for its quarterly 10-Q report and filed a notification of late filing, saying it expects to file by December 9 under a five-day extension. The notice says the board is still investigating CEO Jensen Huang&\#x27;s relationship with a former executive at Megaspeed, a Singapore-based customer suspected of smuggling Nvidia chips to China, and whether it violated U.S. law or company policy. It also discloses a probe of former head of sales Ajay Puri&\#x27;s relationship with a former Super Micro sales leader, possible export-control violations, material weaknesses in internal control over financial reporting, and a re-evaluation of certain controlled-product shipments in Taiwan. These are the company&\#x27;s disclosures of ongoing reviews, not findings of wrongdoing.

rss · TechCrunch - AI · Dec 5, 01:29

**「背景」** Horizon&\#x27;s November 22 digest reported that Nvidia&\#x27;s board accepted Jensen Huang&\#x27;s resignation as CEO on November 12, 2026, after he admitted to extramarital affairs, with CFO Colette Kress becoming interim CEO. That digest also said U.S. officials reportedly believed one of his alleged romantic interests, Megaspeed executive Alice Huang, was a Chinese spy, and that Megaspeed, a Singapore AI infrastructure firm, was under a Justice Department investigation for suspected chip smuggling to China. Separately, federal prosecutors charged Super Micro co-founder Yih-Shyan &quot;Wally&quot; Liaw and two others in March 2026 with diverting about $2.5 billion in servers with Nvidia GPUs to China, which is the backdrop for the scrutiny of Nvidia&\#x27;s former head of sales and his relationship with a Super Micro executive.

**「Who is affected」** Investors and analysts should not rely on Nvidia&\#x27;s earlier conclusion that its financial reporting controls were effective, or on PwC&\#x27;s opinion on those controls, until the identified weaknesses are fixed. The company also warns that a material misstatement could go undetected in upcoming quarterly or annual reports during that period.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/19/nvidia-ceo-jensen-huangs-affair-with-alleged-chinese-spy-a-timeline/">2026-11-22 — Jensen Huang&#x27;s Nvidia exit and the alleged Megaspeed espionage link</a></li>
<li><a href="https://www.cnn.com/2026/03/19/politics/super-micro-computer-founder-charged-ai-chips-china">Co-founder of tech company charged with diverting $2.5 ... - CNN</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#export controls`, `#SEC filing`, `#corporate governance`, `#AI chips`

---

<a id="item-ai-news-3"></a>
### [Senate Grills Nvidia&\#x27;s Jensen Huang Over Chip Diversion to China](https://techcrunch.com/2026/12/03/nvidia-ceo-jensen-huangs-credibility-takes-a-beating-in-the-senate/) ⭐️ 8.0/10

On Thursday, the Senate Banking, Housing, and Urban Affairs Committee questioned Nvidia CEO Jensen Huang for three hours about whether Nvidia chips reached China through smuggling, third-country intermediaries, or remote computing arrangements. Huang acknowledged that chip smuggling to China occurs but said Nvidia did not knowingly sell to customers it believed would divert chips, and he said Nvidia&\#x27;s own investigations did not substantiate diversion by Megaspeed, though the company is still reviewing recent reports, including a Bloomberg report of Blackwell chips found in a Chinese facility linked to Megaspeed. Senators from both parties challenged his credibility, and Senator Pete Ricketts said, &quot;I don&\#x27;t believe a single word that you say.&quot; The hearing followed a nearly 12-hour House session earlier in the week, and the source does not report any new rule, penalty, or finding from either hearing.

rss · TechCrunch - AI · Dec 4, 00:35

**「Megaspeed probes behind the hearing」** The hearing builds on a Megaspeed investigation that predates it. Horizon&\#x27;s November 22 digest reported that the Justice Department was leading a criminal probe of the Singapore-based Nvidia customer over possible export-control violations, after the Commerce Department opened its inquiry in 2024. Horizon&\#x27;s November 29 digest reported that Commerce later added Megaspeed and its affiliates to its restricted-trade list over concerns about Nvidia GPUs allegedly diverted to China. A Bloomberg report, which the hearing coverage cites, also described Chinese firms installing Nvidia Blackwell chips in a Shanghai data center linked to Alice Huang.

**「Impact」** Nvidia has committed to strengthening its controls through new compliance and intelligence roles, a board oversight committee, enhanced physical and cybersecurity measures, and its Fleet Intelligence chip-tracking technology, so customers and regional partners, particularly those handling Southeast Asian data-center deals, should expect closer scrutiny of downstream end users. The source also reports that Trump said he would pull his support for Huang if new information emerged, a claim the article attributes to The New York Times and that the item does not independently verify.

<details><summary>References</summary>
<ul>
<li><a href="https://www.scmp.com/tech/tech-war/article/3374742/us-details-criminal-probe-nvidia-customer-megaspeed-over-potential-chip-diversion">2026-11-22 — US Criminal Probe into Nvidia Customer Megaspeed Over Chip Diversion</a></li>
<li><a href="https://techcrunch.com/2026/11/25/the-questions-jensen-huang-and-nvidia-will-still-have-to-answer-about-megaspeed/">2026-11-29 — Nvidia faces probes as Megaspeed is added to U.S. trade blacklist</a></li>
<li><a href="https://finance.yahoo.com/technology/articles/nvidia-blackwell-chips-turn-china-114546617.html">Nvidia Blackwell Chips Turn Up at China Site Tied to Alice Huang</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI chip export controls`, `#Chip smuggling to China`, `#US Congress hearings`, `#Megaspeed investigation`

---

<a id="item-ai-news-4"></a>
### [OpenAI Claims Disproof of Smooth 4D Poincaré Conjecture, Pending Review](https://the-decoder.com/an-openai-model-could-close-a-chapter-in-mathematics-spanning-more-than-a-century-if-its-claimed-proof-holds-up/) ⭐️ 8.0/10

OpenAI says its AI model has disproved the smooth four-dimensional Poincaré conjecture, a long-open problem in topology, and presented its case in six manuscripts dated December 4, including a preprint on alphaXiv. The claim is unverified: independent review is still pending, and Nature reports that Paul Wedrich sees one of the two arguments as apparently verified in the Lean proof assistant. Stanford mathematician Ciprian Manolescu says the work partly builds on his own research but also &quot;involves some new ideas.&quot;

rss · The Decoder · Dec 6, 09:57

**「Background」** The original Poincaré conjecture, posed in 1904, concerns whether a three-dimensional space with the properties of a sphere must be a sphere; Grigori Perelman&\#x27;s proof in the early 2000s resolved that case. The smooth four-dimensional version asks whether every smooth structure on the 4-sphere is the standard one, and mathematicians have long been unable to settle this because it is not known whether exotic smooth structures exist on the 4-sphere at all. A disproof would therefore require constructing such an exotic structure, which is why the claim is significant if it survives review.

**「What to watch」** If the proof holds, it would resolve the last open case of the generalized Poincaré conjecture, which dates to 1904 and was addressed in three dimensions by Grigori Perelman. Until review is complete, readers should treat the result as a claim, since only one of the two arguments has been reported as formally checked.

<details><summary>References</summary>
<ul>
<li>OpenAI: Smooth four-dimensional Poincaré conjecture disproved [pdf]</li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI for mathematics`, `#Poincaré conjecture`, `#topology`, `#formal verification`

---

<a id="item-ai-news-5"></a>
### [Warren says Nvidia CEO Huang lied to Congress, calls for prosecution referral](https://techcrunch.com/2026/12/03/jensen-huang-lied-to-congress-and-should-be-prosecuted-warren-says/) ⭐️ 7.5/10

At Thursday&\#x27;s Senate Banking Committee hearing, ranking Democrat Elizabeth Warren said Nvidia CEO Jensen Huang &quot;demonstrably lied to Congress&quot; about chip diversion to China, calling it a felony. She said she would discuss referring Huang to the Department of Justice, but it is unclear whether the committee would back a referral before Democrats take control in January, and the Justice Department has said it is not investigating Nvidia. Warren&\#x27;s accusation is her own assessment, and the article notes it is unclear which specific statements she meant. In the hearing, Huang testified that the investigations he knew of at the time related mainly to Megaspeed and that he did not believe Megaspeed diverted chips to China.

rss · TechCrunch - AI · Dec 4, 00:14

**「Megaspeed investigation background」** Warren&\#x27;s allegations build on a months-long inquiry into Megaspeed, a Singapore-based Nvidia customer that the Commerce and Justice departments are investigating for possible chip diversion to China. Horizon&\#x27;s November 22 digest reported that the Justice Department was leading a criminal probe into Megaspeed, which Commerce had opened in 2024 \[tool-1-1\], and a later digest reported that Megaspeed and its affiliates had been added to Commerce&\#x27;s restricted-trade list \[tool-1-3\]. That same earlier digest reported that Nvidia&\#x27;s board accepted Huang&\#x27;s resignation as CEO on November 12, 2026 \[tool-1-2\], which conflicts with the Warren article&\#x27;s description of him as CEO, so his current title should be confirmed against primary reporting.

**「Why it matters」** Warren said the committee can vote to release Nvidia&\#x27;s export license applications publicly, which would make the company&\#x27;s statements to the Commerce Department open to scrutiny. The article does not report that such a vote has been scheduled or taken.

<details><summary>References</summary>
<ul>
<li><a href="https://www.scmp.com/tech/tech-war/article/3374742/us-details-criminal-probe-nvidia-customer-megaspeed-over-potential-chip-diversion">2026-11-22 — US Criminal Probe into Nvidia Customer Megaspeed Over Chip Diversion</a></li>
<li><a href="https://techcrunch.com/2026/11/19/nvidia-ceo-jensen-huangs-affair-with-alleged-chinese-spy-a-timeline/">2026-11-22 — Jensen Huang&#x27;s Nvidia exit and the alleged Megaspeed espionage link</a></li>
<li><a href="https://techcrunch.com/2026/11/25/the-questions-jensen-huang-and-nvidia-will-still-have-to-answer-about-megaspeed/">2026-11-29 — Nvidia faces probes as Megaspeed is added to U.S. trade blacklist</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#Jensen Huang`, `#AI chip export controls`, `#Congressional hearing`, `#Chip smuggling`

---

<a id="item-ai-news-6"></a>
### [Crypto Firms Race to Upgrade Security Over AI Encryption Concerns](https://www.scmp.com/business/cryptocurrency/article/3376870/extreme-panic-over-code-red-crypto-sector-assets-lose-us200b-nsa-warning) ⭐️ 7.5/10

According to SCMP, crypto firms are rushing to upgrade their security systems after concerns that AI advances could threaten encryption, with reports that digital asset values fell by about US$200 billion. Industry executives have tried to reassure investors that recent AI advances do not pose a near-term threat to crypto assets, while urging &quot;immediate action&quot; to prepare for more sophisticated attacks. The truncated excerpt does not include the specifics of the NSA warning it cites, and it does not establish that AI caused the market drop.

rss · SCMP - Tech · Dec 5, 06:00

**「Background」** The NSA&\#x27;s recent guidance calls for an immediate transition to post-quantum cryptography, citing threats alongside existing concerns about quantum computing. Coverage of the NSA statement reports that agencies see AI-related discoveries from frontier companies as affecting some cryptography in use, but not as an immediate, widespread threat, which is narrower than the market reaction implies. Time reported that online fears spread that advanced AI systems would soon be able to break the encryption protecting governments and cryptocurrencies.

<details><summary>References</summary>
<ul>
<li><a href="https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/">Why the NSA and Big Tech Are Warning About AI and Encryption</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://www.forbes.com/sites/larsdaniel/2026/12/04/did-ai-break-encryption-what-the-nsa-encryption-warning-says/">What The NSA Encryption Warning Says About AI - Forbes</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency security`, `#AI threats to encryption`, `#NSA warning`, `#digital assets market`, `#industry response`

---

<a id="item-ai-news-7"></a>
### [MiniMax M4 debuts with domestic-chip support as shares jump up to 42%](https://www.scmp.com/tech/big-tech/article/3376802/minimax-shares-soar-after-debut-ai-model-built-huawei-alibaba-other-chinese-chips) ⭐️ 7.5/10

MiniMax released its M4 text-and-image model, a mixture-of-experts model with 2.74 trillion total parameters, 66 billion active at a time, and a one-million-token context window. Its Artificial Analysis Intelligence Index score of 47 ties Kimi K3.1 Pro as the highest among open Chinese models, and MiniMax says an index task costs $1.74 on M4 versus $3.68 on Kimi K3.1 Pro. The company also claims M4 runs on Huawei&\#x27;s Ascend 950DT and T-Head chips, with three times the throughput of Kimi K3.1 on Nvidia&\#x27;s GB300 at 100 output tokens per second; these are vendor claims, and MiniMax&\#x27;s shares rose as much as 42% after the debut. The open weights are delayed while security reviews are completed after the model showed strong cyber-offensive capabilities in testing, and the license has not been disclosed.

rss · SCMP - Tech · Dec 4, 04:00

**「Earlier MiniMax release」** Horizon&\#x27;s October 19 digest reported that MiniMax had launched M3.1 Flash, which the company called a &quot;generational leap&quot; in agentic tasks, coding, computer use, and cybersecurity, with weights scheduled for October 23. That report relied on MiniMax&\#x27;s own claims and included no independent benchmarks. M4&\#x27;s open weights have no fixed date, as MiniMax says they will follow in the coming weeks once security reviews are complete.

**「Impact」** Developers who want to self-host or fine-tune M4 cannot do so yet, because MiniMax expects to publish the weights on GitHub only in the coming weeks and has not disclosed the license terms. Until then, access is limited to MiniMax&\#x27;s API, M Plan, and MiniMax Code.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techmeme.com/261019/p30#a261019p30">2026-10-19 — MiniMax launches M3.1 Flash, with weights due October 23</a></li>

</ul>
</details>

**Tags**: `#MiniMax`, `#M4 model`, `#Huawei Ascend`, `#AI chips and export controls`, `#Chinese AI industry`

---

<a id="item-ai-news-8"></a>
### [Jensen Huang Faces Closed-Door House Scrutiny Over Nvidia Chip Exports](https://www.scmp.com/plus/tech/tech-war/article/3376501/jensen-huangs-opening-statement-congress) ⭐️ 7.5/10

Nvidia CEO Jensen Huang appeared before a closed-door joint session of the House Foreign Affairs Committee and the House Select Committee on China on Tuesday. Lawmakers from both parties questioned his personal conduct, national security risks tied to an alleged Chinese spy, and whether Nvidia&\#x27;s advanced chips bypassed US export controls to reach China. The article describes the session as following a &quot;controversial reinstatement&quot; of Huang as Nvidia&\#x27;s head, but the excerpt does not explain this, and the session&\#x27;s findings and outcomes are not reported.

rss · SCMP - Tech · Dec 2, 02:56

**「背景」** Horizon&\#x27;s October 4 digest reported that a US tech CEO was arrested for allegedly orchestrating a $300 million scheme to smuggle Nvidia chips into China, an earlier enforcement action against AI hardware export-control evasion. Horizon&\#x27;s November 22 digest reported FT and WSJ allegations, not verified findings, that a network linked to Alice Huang, a Chinese executive in a relationship with an Nvidia-linked executive, moved Nvidia chips to China, and the digest could not confirm Jensen Huang&\#x27;s own role. CBS News has since reported that the committees released a 253-page transcript of the closed-door interview.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cbsnews.com/news/jensen-huang-nvidia-house-interview-transcript-read/">Read the full transcript of Jensen Huang&#x27;s closed-door ...</a></li>
<li><a href="https://arstechnica.com/tech-policy/2026/10/us-arrests-tech-ceo-accused-of-smuggling-300m-in-nvidia-chips-into-china/">2026-10-04 — US arrests tech CEO for allegedly smuggling $300M Nvidia chips to China</a></li>
<li><a href="https://www.techmeme.com/261121/p9#a261121p9">2026-11-22 — FT Investigation Links Alice Huang to Alleged Nvidia Chip Smuggling Network</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI chip export controls`, `#US-China tech relations`, `#Congressional oversight`, `#National security`

---

<a id="item-ai-news-9"></a>
### [DoorDash Breach Exposes Contact Details; Company Cites &\#x27;Automated AI Tools&\#x27;](https://www.theverge.com/tech/1050304/doordash-november-cyberattack-ai-tools-data-breach) ⭐️ 7.0/10

DoorDash disclosed a data breach from a cyberattack in November in which, according to its notice, hackers used &quot;automated AI tools&quot; to access its systems. The exposed data for most users was contact information: names, email addresses, phone numbers, and delivery addresses or drop-off locations. For a small subset of Dashers \(delivery drivers\), the number of deliveries, date of first delivery, and some referral bonus amounts may also have been accessed. DoorDash said no full banking information or passwords were taken, but it has not disclosed how many people were affected or how long the data was exposed before detection. A secondary report citing Bloomberg says the attackers probed the systems between October 22 and November 25, and that users in the US, Canada, Australia, and New Zealand were notified, while Deliveroo and Wolt were not affected; these details were not confirmed in the primary notice excerpt.

rss · The Verge - AI · Dec 4, 13:57

**「Attack timeline and prior AI use」** According to a report from The Decoder, attackers probed DoorDash&\#x27;s systems from October 22 to November 25, and the company says it discovered and blocked the unauthorized access in November. DoorDash also says it already used AI to find and fix vulnerabilities before this incident, so the breach shows that existing AI-assisted defenses did not prevent the intrusion.

**「What affected users should do」** Because attackers may hold names, email addresses, phone numbers, and delivery addresses, affected users should treat unexpected messages about their DoorDash account as possible phishing. DoorDash says users do not need to change their passwords, but it advises them to watch for suspicious account activity.

**Tags**: `#data breach`, `#cybersecurity`, `#AI-enabled attacks`, `#DoorDash`, `#consumer privacy`

---

<a id="item-ai-news-10"></a>
### [OpenAI and AWS Expand Partnership for Enterprise Cyber Defense and AI](https://openai.com/index/openai-aws-reinvent-2026) ⭐️ 7.0/10

OpenAI and AWS announced an expanded partnership at AWS re:Invent aimed at helping enterprises strengthen cyber defenses and move AI into production. The source excerpt does not specify the products, terms, availability, or timeline of the expansion. The announcement is a stated plan from the companies, and the item does not report any shipped capability or independent results.

rss · OpenAI News · Dec 1, 16:30

**「Earlier Daybreak Integration」** Horizon&\#x27;s August 16 digest reported that OpenAI&\#x27;s Daybreak cybersecurity models had become available on Amazon Bedrock, letting AWS customers use them within their AWS environments. The re:Invent announcement extends that earlier integration, and Dataconomy reports that it links AWS Continuum with Daybreak and describes the partnership as multibillion-dollar. The primary OpenAI post in this item does not give those details, so the Continuum link and the deal size rest on that secondary report.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/daybreak-models-are-now-available-on-aws">2026-08-16 — OpenAI Daybreak Cybersecurity Models Now Available on AWS Bedrock</a></li>
<li><a href="https://dataconomy.com/2026/12/02/openai-and-aws-reaffirm-multibillion-dollar-ai-partnership/">OpenAI and AWS reaffirm multibillion-dollar AI partnership at re : Invent</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AWS`, `#enterprise AI`, `#cybersecurity`, `#cloud partnerships`

---

<a id="item-ai-news-11"></a>
### [Google&\#x27;s Gemini 4 Live models promise much faster voice replies](https://arstechnica.com/ai/2026/12/google-reveals-gemini-4-live-and-gemini-4-live-translate-with-a-major-speed-boost/) ⭐️ 7.0/10

Google has announced Gemini 4 Live and Gemini 4 Live Translate, which will replace Gemini 3.8 Live and Gemini 3.5 Live Translate across its AI products, including its upcoming eyewear. According to Google, Gemini 4 Live is more than three times faster than its predecessor, cutting first-reply latency to 0.39 seconds, and it is rolling out in the Gemini app and Antigravity. Gemini 4 Live Translate, which supports more than 70 languages, reportedly replies almost twice as fast, reducing the initial translation wait from 3.2 seconds to 1.83 seconds. These latency figures are Google&\#x27;s own claims and have not been independently measured.

rss · Ars Technica - AI · Dec 2, 19:21

**「Predecessor models and the Gemini 4 rollout」** Horizon&\#x27;s September 20 digest reported Gemini 3.8 Live and 3.8 Live Extended Thinking as speech-to-speech models for real-time, interruptible voice conversation, the line that Gemini 4 Live now replaces. Google&\#x27;s text-side Gemini 4 rollout came earlier, with Gemini 4 Neon released on November 18, 2026 in the Gemini API, Google AI Studio, and paid Google Antigravity and Gemini app tiers.

**「Practical implications」** Developers building voice agents can adjust thinking levels on the fly, and Gemini 4 Live can acknowledge a user immediately while a slower request or multi-tool task runs in parallel. Teams designing voice interfaces should account for these interim acknowledgments in their conversation flows. The source does not specify API availability or pricing for either model.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Sep/15/gemini-live/">2026-09-20 — Google Launches Gemini 3.8 Live for Real-time Conversational AI</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">Introducing Gemini 4 Neon - The Keyword</a></li>

</ul>
</details>

**Tags**: `#Gemini 4 Live`, `#voice AI`, `#real-time translation`, `#Google`, `#multimodal models`

---

<a id="item-ai-news-12"></a>
### [Anthropic Delays Next Model Pretraining Six Weeks for Safety and Security Work](https://arstechnica.com/ai/2026/11/anthropic-delays-ai-model-training-to-address-safety-self-improvement-concerns/) ⭐️ 7.0/10

Anthropic has delayed the pretraining of its next model by six weeks, moving its training cycle from November to January, according to a blog post by CEO Dario Amodei. Amodei said the delay was a proactive step, not a response to a specific security incident, to address newly identified security concerns in internal systems, replace third-party dependencies with internally developed code, and meet a higher standard of alignment and security. Dozens of technical staff have been moved from pretraining to alignment, security, monitoring, and safeguards work indefinitely, and more than 100 additional employees are making a similar shift. The article also notes that Amodei cited building highly restricted compute clusters designed to make model weights harder to steal, and it reports that OpenAI took a similar training pause in September. These are company statements as reported by secondary coverage, and the article does not independently verify them.

rss · Ars Technica - AI · Nov 30, 17:22

**「Earlier proposals behind the delay」** Horizon&\#x27;s September 20 digest reported that Dario Amodei had proposed a three-step plan to slow AI development, including embedded third-party evaluators in AI labs, coordination across the domestic industry, and international agreements. A related &quot;Pace the Frontier&quot; proposal from the same digest drew support from OpenAI&\#x27;s Sam Altman and criticism from Nvidia&\#x27;s Jensen Huang. The new pretraining delay is the company&\#x27;s first concrete step, as described in the source, toward those earlier ideas, though the digest described those items as proposals rather than commitments.

**「Implications for release timing」** The next Anthropic model&\#x27;s release is now conditional: Amodei said it will be delayed further if the internal safety and security goals are not met by January. Users and developers planning around the model should treat its timing as uncertain rather than fixed.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/997706/the-ai-regulation-smackdown-isnt-over">2026-09-20 — Anthropic CEO Proposes Three-Step Plan for AI Regulation</a></li>
<li><a href="https://techcrunch.com/video/dario-amodei-and-other-ai-leaders-want-to-pace-the-frontier-buthow/">2026-09-20 — Anthropic CEO Dario Amodei Proposes &quot;Pace the Frontier&quot; AI Development Plan</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#AI safety`, `#frontier models`, `#model alignment`, `#AI security`

---

<a id="item-ai-news-13"></a>
### [OpenAI Sues Apple Over Trade Secrets and Supplier Access](https://arstechnica.com/tech-policy/2026/11/openai-says-apple-is-trying-to-crush-its-hardware-ambitions/) ⭐️ 7.0/10

OpenAI has filed a lawsuit against Apple in a California court, accusing it of stealing trade secrets and using its supply-chain clout to block OpenAI&\#x27;s access to hardware suppliers as OpenAI prepares to launch its own personal devices. OpenAI alleges that Apple is using its &quot;size and wealth to forestall competition,&quot; including threats against suppliers that might work on those devices, and it describes &quot;a wide variety of unlawful, unfair, and tortious conduct.&quot; The suit responds to Apple&\#x27;s earlier accusation that OpenAI stole top-secret information this summer. These are OpenAI&\#x27;s allegations; the source does not provide the complaint&\#x27;s specific evidence, Apple&\#x27;s response, or any court ruling.

rss · Ars Technica - AI · Nov 30, 14:40

**「Earlier Apple lawsuit」** Apple first sued OpenAI, two former employees, and io Products in July 2026, alleging that the employees took confidential hardware material to support OpenAI&\#x27;s consumer device plans. Horizon&\#x27;s July 13 digest reported that the suit centered on alleged hardware trade-secret theft by former Apple staff now at OpenAI. The new filing is OpenAI&\#x27;s counterclaim in that dispute, and its allegations about supplier pressure are untested claims in a complaint.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theverge.com/tech/964350/apple-openai-lawsuit-trade-secrets">2026-07-13 — Apple Sues OpenAI and Jony Ive&#x27;s Startup Over Alleged Hardware Trade Secret Theft</a></li>
<li>Apple sues two OpenAI employees for theft of hardware secrets - Reddit</li>

</ul>
</details>

**Tags**: `#OpenAI`, `#Apple`, `#lawsuit`, `#trade secrets`, `#AI hardware`

---

<a id="item-ai-news-14"></a>
### [Jensen Huang&\#x27;s House testimony transcript shows repeated &\#x27;I do not recall&\#x27; answers](https://techcrunch.com/2026/12/05/jensen-huang-does-not-recall/) ⭐️ 7.0/10

The full transcript of Nvidia CEO Jensen Huang&\#x27;s closed-door testimony to the House Foreign Affairs Committee is now public, with the committee stating he said &quot;I do not recall&quot; 138 times and &quot;I don&\#x27;t know&quot; 122 times. Questions covered Megaspeed, a Singapore cloud access partner where Alice Huang was an executive, whether he had reviewed diligence materials, his national security clearance, and his relationship with Alice Huang, whom he acknowledged having had an affair with. Committee chairs Brian Mast and John Moolenaar criticized his &quot;willful blindness&quot; and said Congress must pass export control legislation before the end of the year. The transcript is a record of testimony, not a formal finding or sanction, and the excerpt does not report any policy change.

rss · TechCrunch - AI · Dec 5, 16:45

**「Background」** Horizon&\#x27;s November 22 digest reported that the U.S. Justice Department was leading a criminal investigation into Megaspeed, a Singapore-based cloud company and Nvidia customer, over possible violations of chip export controls, following a Commerce Department inquiry opened in 2024. The same digest reported that Nvidia&\#x27;s board accepted Jensen Huang&\#x27;s resignation as CEO on November 12, 2026, after he admitted to extramarital affairs, and that CFO Colette Kress became interim CEO. The current article still calls Huang Nvidia&\#x27;s CEO, so his current title is unresolved in the supplied sources and should be checked against Nvidia&\#x27;s filings.

**「Investor disclosure impact」** Nvidia shareholders and anyone relying on its SEC reporting are affected, because the company said it will miss the deadline for its quarterly 10-Q filing while the board investigates Huang and other executives. Its investigation has also reportedly uncovered failures in how the company disclosed information, so investors should expect the filing delay to persist until that review is complete.

<details><summary>References</summary>
<ul>
<li><a href="https://www.scmp.com/tech/tech-war/article/3374742/us-details-criminal-probe-nvidia-customer-megaspeed-over-potential-chip-diversion">2026-11-22 — US Criminal Probe into Nvidia Customer Megaspeed Over Chip Diversion</a></li>
<li><a href="https://techcrunch.com/2026/11/19/nvidia-ceo-jensen-huangs-affair-with-alleged-chinese-spy-a-timeline/">2026-11-22 — Jensen Huang&#x27;s Nvidia exit and the alleged Megaspeed espionage link</a></li>
<li><a href="https://www.businessinsider.com/nvidia-jensen-huang-investigation-sec-filing-delays-material-weaknesses-2026-12">Nvidia delays SEC filing after Jensen Huang probe uncovered ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/04/nvidia-says-quarterly-earnings-filing-will-be-delayed.html">Nvidia delays 10-Q report, investigates ex-sales chief ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#Jensen Huang`, `#congressional investigation`, `#AI chip export controls`, `#China national security`

---

<a id="item-ai-news-15"></a>
### [OpenAI&\#x27;s Annualized Revenue Reportedly Flat Near $50B, Below Projections](https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/) ⭐️ 7.0/10

According to sources speaking to the Wall Street Journal, OpenAI reached about $50 billion in annualized revenue by the end of November, roughly unchanged from two months earlier and short of its projections for the quarter. OpenAI did not respond to comment requests, so these figures are unconfirmed. The report also cites CFO Sarah Friar&\#x27;s Axios AI+Summit remarks that OpenAI&\#x27;s advertising business annualized a $3 billion run rate on Cyber Monday, up from $2 billion less than a month earlier, though she cautioned that the figure was extrapolated from a single high-traffic day. Separately, Reuters reports that OpenAI&\#x27;s planned fundraising has reportedly been scaled back from $30 billion as of October to around $20 billion.

rss · TechCrunch - AI · Dec 5, 00:14

**「Earlier revenue reports and funding context」** Horizon&\#x27;s September 30 digest reported that OpenAI&\#x27;s annualized revenue was nearing $70 billion, up about 70% since the start of Q3. This report&\#x27;s roughly $50 billion figure is far below that, and the source does not reconcile the two, so they should be treated as conflicting reports rather than a confirmed decline. Separately, reporting from late October and early December said OpenAI cut its targeted funding round from $30 billion to $20 billion amid investor concern about its valuation.

**「Impact for Subscribers」** OpenAI said a billing mistake at the launch of GPT-6.2 incorrectly discounted Astra and Sol usage for most users, and that the issue has been fixed. Subscribers were told they will reach their usage limits 40% faster on GPT-6.2 Astra and 25% faster on Sol, so users who rely heavily on these models may need to buy more credits or upgrade their plans.

<details><summary>References</summary>
<ul>
<li><a href="https://the-decoder.com/chatgpt-now-reaches-1-2-billion-people-every-week-openai-says/">2026-09-30 — ChatGPT Reaches 1.2 Billion Weekly Users; OpenAI Nears $70 Billion Annualized Revenue</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/openai-cuts-valuation-close-20-141000609.html?fr=sycsrp_catchall">OpenAI Cuts Valuation To Close $20 Billion Funding Round</a></li>
<li><a href="https://www.reuters.com/business/openai-cuts-funding-target-by-10-billion-ft-reports-2026-10-31/">OpenAI slashes funding target by $10 billion amid tech rout ...</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI business and revenue`, `#AI advertising`, `#AI funding and IPO`, `#GPT model launches`

---

<a id="item-ai-news-16"></a>
### [Huang&\#x27;s Testimony Widens Congressional Scrutiny of Nvidia Chip Exports](https://techcrunch.com/2026/12/04/jensen-huangs-testimony-has-made-nvidias-mess-a-lot-bigger/) ⭐️ 7.0/10

At this week&\#x27;s congressional hearings, Jensen Huang was questioned about Nvidia Blackwell chips reaching China despite a long-standing export ban, and he said Nvidia requires its computer-company customers to comply with export controls but that the downstream supply chain is complex. TechCrunch&\#x27;s commentary argues that his answers raised new questions about Nvidia&\#x27;s revenue reporting, his security clearance, and the government&\#x27;s role in his reinstatement, and expects months of further investigation. The piece is opinion analysis rather than a reporting of new findings, and the excerpt does not establish any wrongdoing or a formal enforcement action.

rss · TechCrunch - AI · Dec 4, 18:52

**「Earlier Smuggling and Alice Huang Reports」** Horizon&\#x27;s November 22 digest reported a Financial Times investigation that alleged Alice Huang, who was in a romantic relationship with an Nvidia-linked executive, had ties to shell companies that moved Nvidia chips to China, though those findings remain unverified allegations. Horizon&\#x27;s August 31 digest reported the indictment of an Nvidia senior manager over an alleged scheme to smuggle AI servers to China, which followed earlier warnings issued to Supermicro. The hearing now puts Jensen Huang&\#x27;s own answers about that relationship and export compliance under direct congressional scrutiny.

**「Practical consequence」** Sen. Tim Scott asked Nvidia for a complete accounting of revenue from, and chips sold or shipped to, Singapore, Malaysia, and other Southeast Asian countries and companies, and Huang said his team would be &quot;delighted to work with&quot; the committee. Nvidia therefore faces likely requests for sales and shipment data in that region, which is relevant because the company stopped breaking out Singapore sales after August 2025.

<details><summary>References</summary>
<ul>
<li><a href="https://arstechnica.com/tech-policy/2026/08/nvidia-senior-manager-linked-to-supermicro-scheme-smuggling-ai-servers-to-china/">2026-08-31 — Nvidia Senior Manager Indicted in AI Server Smuggling Scheme to China</a></li>
<li><a href="https://www.techmeme.com/261121/p9#a261121p9">2026-11-22 — FT Investigation Links Alice Huang to Alleged Nvidia Chip Smuggling Network</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#Jensen Huang`, `#AI chip export controls`, `#Congressional hearings`, `#China chip smuggling`

---

<a id="item-ai-news-17"></a>
### [Hugging Face Blog Announces Qwen 4 With On-Device Positioning](https://huggingface.co/blog/qwen4) ⭐️ 7.0/10

The Hugging Face Blog published a post dated December 4, 2026, announcing Qwen 4 and describing it as delivering &quot;cutting-edge intelligence on-device.&quot; The supplied item contains only the headline and metadata, so model sizes, benchmarks, hardware requirements, licensing, and availability cannot be verified from this source. The on-device claim should be read as the announcement&\#x27;s framing rather than an independently measured result.

rss · Hugging Face Blog · Dec 4, 00:00

**「背景」** Horizon&\#x27;s August 16 digest reported that Qwen 3.8 was a 27-billion-parameter open-weight model under the Apache 2.0 license, aimed at coding and office tasks with a 262,000-token context window. A Qwen4 GitHub repository lists Qwen4-35B-A3B as available on Hugging Face Hub and ModelScope on 2026-12-04, the same date as this item, and the transformers documentation for a qwen4\_exp model describes a residual design that combines Hyper-Connection with GatedNorm. These sources do not establish whether Qwen4-35B-A3B is the model in this on-device announcement, or what its license or hardware requirements are.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/QwenLM/qwen4">GitHub - QwenLM/Qwen4: Qwen4 is the foundation model ...</a></li>
<li><a href="https://github.com/huggingface/transformers/blob/main/docs/source/en/model_doc/qwen4_exp.md">transformers/docs/source/en/model_doc/qwen4_exp.md at main ...</a></li>
<li><a href="https://the-decoder.com/alibabas-qwen-team-releases-qwen-3-8-models-with-open-weights-under-the-apache-2-0-license/">2026-08-16 — Alibaba&#x27;s Qwen team releases Qwen 3.8 models with open weights under the Apache 2.0 license</a></li>

</ul>
</details>

**Tags**: `#Qwen 4`, `#on-device AI`, `#model release`, `#open models`, `#Hugging Face`

---

<a id="item-ai-news-18"></a>
### [Huang&\#x27;s Senate Testimony on China Chip Smuggling Could Aid Nvidia Investor Suits](https://www.techmeme.com/261205/p13#a261205p13) ⭐️ 7.0/10

Bloomberg reports that Nvidia CEO Jensen Huang was questioned by senators on Thursday about whether Nvidia misled the public regarding chip smuggling to China. Lawyers quoted in the report view his testimony as helpful to investor lawsuits that are already pending, as well as derivative complaints against Nvidia&\#x27;s officers and directors. The excerpt is brief and does not state what Huang said, any court ruling, or any new filing, so the litigation impact is the lawyers&\#x27; assessment rather than a confirmed legal outcome.

rss · Techmeme · Dec 5, 19:55

**「Earlier smuggling reporting」** Horizon&\#x27;s November 15 digest reported a WSJ investigation alleging that Southeast Asian data centers gave Chinese firms access to Nvidia chips by exploiting a gap in US sanctions. Horizon&\#x27;s November 22 digest reported that WSJ, citing unnamed sources, linked Li Ming, whom Singapore charged with fraud in 2025, to smuggling restricted AI chips to China; these were allegations, not regulatory findings. Before the hearing, Huang said in remarks reported by CNBC that Nvidia had not sold restricted chips to any customer it believed was diverting them to China.

**「Litigation exposure for Nvidia and its leaders」** Shareholders and plaintiffs&\#x27; lawyers can now point to Huang&\#x27;s Senate testimony in suits that were already pending against Nvidia and its officers and directors, which the cited lawyers say strengthens those claims. The cited reporting describes this as lawyers&\#x27; assessment rather than a court finding, and the outcome of the suits remains unresolved.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techmeme.com/261122/p1#a261122p1">2026-11-22 — WSJ: Singapore-charged Li Ming central to smuggling AI chips to China</a></li>
<li><a href="https://www.techmeme.com/261115/p1#a261115p1">2026-11-15 — WSJ Report: Southeast Asian Data Centers Gave Chinese Firms Access to Nvidia Chips</a></li>
<li><a href="https://www.cnbc.com/2026/12/02/jensen-huang-nvidia-chips-china-testimony.html">Jensen Huang says Nvidia chips reached China: Lawmakers - CNBC</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-05/lawyers-suing-nvidia-seize-gold-mine-in-huang-senate-testimony">Nvidia Faces Investor Lawsuits Over Huang’s Admission of Chip ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#Jensen Huang`, `#AI chips`, `#export controls`, `#securities litigation`

---

<a id="item-ai-news-19"></a>
### [OpenAI Says Ad Business Reached $3B Annualized Run Rate](https://www.techmeme.com/261205/p11#a261205p11) ⭐️ 7.0/10

OpenAI&\#x27;s CFO said the company&\#x27;s advertising business reached a $3B annualized run rate after Cyber Monday, less than a month after hitting $2B, according to TechCrunch&\#x27;s report. The CFO also said it &quot;will take a bit&quot; for the ad business to become steady, so the figures should be read as early and not yet stable. Separately, sources told the Wall Street Journal that OpenAI&\#x27;s annualized revenue reached about $50 billion by the end of November; that figure comes from anonymous sources and is not confirmed in the supplied material.

rss · Techmeme · Dec 5, 16:45

**「Background」** ChatGPT&\#x27;s ad business launched in February, according to Adweek&\#x27;s report on OpenAI CFO Sarah Friar&\#x27;s remarks at Axios&\#x27; AI+ Summit in San Francisco. Friar said the $3 billion figure was calculated by taking ad revenue from one day, Cyber Monday, and multiplying it across a full year, so it is an annualized single-day figure rather than a full-year total. Horizon&\#x27;s September 27 digest reported ChatGPT Ads expanding to Southeast Asia and Taiwan, and its October 25 digest reported expansion to 26 more countries and more than 100,000 advertisers.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/chatgpt-ads-expands-26-new-countries">2026-10-25 — ChatGPT Ads Expands to 26 More Countries</a></li>
<li><a href="https://openai.com/index/chatgpt-ads-expands-southeast-asia-taiwan">2026-09-27 — ChatGPT Ads Expands to Southeast Asia and Taiwan</a></li>
<li><a href="https://www.adweek.com/media/chatgpt-ads-hit-a-3b-run-rate-as-openais-growth-stalls/">ChatGPT Ads Hit a $3B Run Rate as OpenAI&#x27;s Growth Stalls</a></li>
<li><a href="https://officechai.com/ai/openais-3-billion-ads-run-rate-is-calculated-by-annualizing-a-single-days-sales-on-cyber-monday-reveals-cfo-sarah-friar/">OpenAI&#x27;s $3 Billion Ads Run Rate Is Calculated By Annualizing ...</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI business models`, `#advertising in AI`, `#AI revenue`, `#AI industry finance`

---

<a id="item-ai-news-20"></a>
### [MI6 Chief Urges AI Crisis Hotlines With China](https://www.techmeme.com/261205/p10#a261205p10) ⭐️ 7.0/10

The head of Britain&\#x27;s foreign intelligence service, MI6, has called for crisis hotlines between Western countries and China on AI and said the world should prepare for &quot;a period of broad, complex cyber disruption,&quot; according to a Bloomberg report aggregated by Techmeme. The supplied excerpt is truncated, so it does not include the specific proposals, timelines, or any government or Chinese response. The item reports a senior official&\#x27;s call and warning, not an agreement, regulation, or operational hotline.

rss · Techmeme · Dec 5, 16:01

**「Earlier US–China AI hotline talks」** Horizon&\#x27;s October 18, 2026 digest reported that China and the United States were holding regular AI talks and working to finalize an AI incident hotline and a formal dialogue process, aiming for a basic framework for handling AI incidents before the Xi–Trump meeting at APEC in Shenzhen. That digest also noted that China had confirmed its first AI talks with the US on September 24, 2026. The MI6 proposal concerns the same type of mechanism, but the current source does not say whether those bilateral talks produced a finished hotline.

<details><summary>References</summary>
<ul>
<li><a href="https://www.scmp.com/plus/tech/tech-war/article/3371013/china-us-discuss-ai-chip-stock-rout-hits-asian-markets?utm_source=rss_feed">2026-10-18 — China and US Hold Talks on AI Incident Hotline Before Xi-Trump Summit</a></li>

</ul>
</details>

**Tags**: `#AI governance`, `#US-China relations`, `#AI cybersecurity`, `#MI6 and intelligence`, `#AI safety`

---

<a id="item-ai-news-21"></a>
### [DeepSeek Safety Policy May Keep Top Models Closed-Weight](https://www.scmp.com/tech/tech-trends/article/3376814/deepseek-may-keep-its-most-powerful-ai-models-closed-source-safety) ⭐️ 7.0/10

DeepSeek published a safety policy late on Thursday that lays out a three-tier framework, with progressively stricter safeguards as its models approach the global frontier. The policy also introduces a mechanism to withhold cutting-edge models from open-weight release, which signals that its most powerful future systems may not be freely downloadable. The excerpt does not specify the criteria for each tier, the thresholds that trigger withholding, or any specific model affected, and the article is truncated.

rss · SCMP - Tech · Dec 4, 05:00

**「Background」** Open-weight models make their trained parameters publicly downloadable, so anyone can run or modify them outside the developer&\#x27;s own servers and safeguards. Secondary coverage of DeepSeek&\#x27;s policy describes an L1–L3 classification across cyber, chemical/biological, manipulation, and loss-of-control risks, in which L3 models at or above a frontier reference set cannot ship as open weights unless red-line analysis documents an internal safety margin. These reports also say open-weight candidates are tested with service safeguards disabled, because API-side protections do not travel with downloaded weights.

**「Impact」** Developers and organizations that have built on DeepSeek&\#x27;s open-weight models should not assume that future frontier-level releases will be downloadable, because the policy&\#x27;s withholding mechanism could limit them. The source does not say which models or capability levels would be affected, so the practical scope remains unclear.

<details><summary>References</summary>
<ul>
<li><a href="https://aiweekly.co/alerts/deepseek-sets-three-tier-gate-on-frontier-open-weight-releases">DeepSeek sets three-tier gate on frontier open-weight ...</a></li>
<li><a href="https://www.unite.ai/deepseek-requires-safety-margin-for-frontier-open-weight-releases/">DeepSeek Requires Safety Margin for Frontier Open-Weight ...</a></li>

</ul>
</details>

**Tags**: `#DeepSeek`, `#open-weight models`, `#AI safety policy`, `#frontier AI`, `#AI governance`

---

<a id="item-ai-news-22"></a>
### [Nvidia B300 Server Prices Rise 50% on China&\#x27;s Grey Market](https://www.scmp.com/tech/tech-trends/article/3376587/nvidia-servers-hit-us3m-chinas-grey-market-us-closes-loopholes) ⭐️ 7.0/10

SCMP reports that Nvidia B300 AI servers, each housing eight B300 chips, have held at about 22 million yuan \(US$3 million\) on China&\#x27;s grey market over the past few weeks. That is up nearly 50% from about 15 million yuan a few months earlier, as US export controls tighten and Chinese model developers struggle to move away from Nvidia&\#x27;s ecosystem. The article attributes the prices to three sources, but the supplied excerpt is cut off before describing them, so the exact basis for the figures can&\#x27;t be verified from this text.

rss · SCMP - Tech · Dec 2, 13:00

**「Background」** Export controls restrict Nvidia&\#x27;s B300 from shipping to China, so Chinese buyers who want the chip depend on unofficial channels. A search snippet dated November 16, 2026 describes new US rules aimed at closing a loophole involving Chinese firms, though the snippet is truncated and does not explain the mechanism. Horizon&\#x27;s November 29 digest reported Bloomberg findings, based on Chinese regulatory filings, that Blackwell-generation servers had been installed at a Shanghai data center, which shows restricted hardware reaching Chinese buyers.

**「Impact」** For Chinese AI developers who depend on B300 hardware, the reported rise means acquiring this capacity through the grey market has become substantially more expensive. These are reported unofficial prices, not Nvidia list prices, so buyers should treat them as market indicators rather than fixed costs.

<details><summary>References</summary>
<ul>
<li><a href="https://the-decoder.com/banned-nvidia-blackwell-chips-turn-up-in-a-shanghai-data-center-linked-to-alice-huang-bloomberg-reports/">2026-11-29 — Banned Nvidia Blackwell Servers Found in Shanghai Data Center, Bloomberg Reports</a></li>
<li>U.S. Export Controls and China: Advanced Semiconductors</li>
<li>New US rules aim to close loophole, restrict Chinese firms&#x27; remote ...</li>

</ul>
</details>

**Tags**: `#Nvidia`, `#export controls`, `#AI chips`, `#China`, `#grey market`

---

<a id="item-ai-news-23"></a>
### [Nvidia&\#x27;s Huang Denies Sharing Chip Secrets at Closed-Door Congressional Hearing](https://www.scmp.com/plus/tech/tech-war/article/3376578/nvidias-huang-denies-sharing-chip-secrets-marathon-testimony) ⭐️ 7.0/10

After a nearly 12-hour closed-door congressional interview on Tuesday, Nvidia CEO Jensen Huang denied sharing chip secrets, according to SCMP&\#x27;s reporting. House Foreign Affairs Committee Chairman Brian Mast told reporters that Huang showed &quot;wilful blindness&quot; to national security concerns about Nvidia chips, and lawmakers were skeptical of his answers about an alleged affair with a Chinese spy. In a five-page opening statement that Nvidia sent to SCMP, Huang argued that restricting American technology suppliers could strengthen Chinese rivals such as Huawei and urged Washington not to repeat what he called its mistakes in the 5G telecom race. The source excerpt is truncated, so the full scope of the lawmakers&\#x27; findings and any follow-up actions are not established.

rss · SCMP - Tech · Dec 2, 09:20

**「Background」** Horizon&\#x27;s November 29 digest reported that Jensen Huang was reinstated as Nvidia&\#x27;s CEO after weekend pressure from White House officials, including Vice President JD Vance, and a call from President Trump to the board. Horizon&\#x27;s November 8 digest reported, citing a New York Times account and a memo that multiple outlets said was reportedly based on U.S. intelligence, that China&\#x27;s Ministry of State Security had recruited Alice Huang, an executive at the Singapore-based Nvidia customer Megaspeed, to gather information on American AI chips. That recruitment detail remained unconfirmed, and the source item here does not establish whether it is connected to the alleged affair that lawmakers questioned Huang about.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/24/yales-sonnenfeld-nvidia-is-a-detriment-to-u-s-industrial-might-not-a-champion/">2026-11-29 — Sonnenfeld Calls Nvidia a Detriment to U.S. Industrial Might After Huang&#x27;s Return</a></li>
<li><a href="https://www.theverge.com/tech/1029338/nvidia-ceo-jensen-huang-china-spy">2026-11-08 — Reported Chinese Spy Recruitment Targets Nvidia CEO Jensen Huang</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#Jensen Huang`, `#AI chip export controls`, `#US-China relations`, `#congressional hearing`

---

<a id="item-ai-news-24"></a>
### [Tencent, Alibaba, ByteDance Shift Part of 2027 Nvidia Budgets to Domestic Chips](https://www.scmp.com/tech/big-tech/article/3376564/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-sources) ⭐️ 7.0/10

According to Reuters, which cites four anonymous people familiar with the matter, Tencent, Alibaba and ByteDance are redirecting part of their 2027 budgets for Nvidia chips and computing services to domestic alternatives. The reported shift follows new US restrictions, including tightening by the Commerce Department last month, and heightened US scrutiny of Nvidia&\#x27;s business in China. The source excerpt is truncated and gives no figures, budget shares, or details of the rules, so the scale of the shift and the exact restrictions remain unverified.

rss · SCMP - Tech · Dec 2, 08:50

**「Background: the US remote-access curbs」** The US Commerce Department&\#x27;s Bureau of Industry and Security issued an interim final rule that extends export controls to remote access to advanced AI chips and servers, closing a loophole that had let Chinese entities rent restricted chips in data centers in countries such as Indonesia, Malaysia and Singapore; Horizon&\#x27;s November 22 digest reported that the rule takes effect 90 days after Federal Register publication. AP and WSJ reported the rules in mid-November as part of a broader Commerce effort to limit chip shipments to China. Horizon&\#x27;s November 29 digest reported, citing a Wall Street Journal report, that Nvidia had told Dell and Super Micro to pause server shipments to four Southeast Asian countries while it assesses partners&\#x27; compliance with US export requirements.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/26/nvidia-hits-pause-on-chip-shipments-to-southeast-asia/">2026-11-29 — Nvidia Reportedly Pauses Server Shipments to Four Southeast Asian Countries</a></li>
<li><a href="https://arstechnica.com/tech-policy/2026/11/us-moves-to-cut-chinas-remote-access-to-ai-chips/">2026-11-22 — US Rule Closes Remote-Access Loophole for Restricted AI Chips</a></li>
<li><a href="https://apnews.com/article/nvidia-export-controls-chips-china-remote-access-60f868d3bb430b85a8657b27d421096e">Trump administration moves to restrict China from indirect ...</a></li>
<li><a href="https://www.wsj.com/politics/national-security/commerce-department-moves-to-crack-down-on-chip-exports-65b8f3c2">Commerce Department Moves to Crack Down on Chip Exports</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI chips`, `#US export controls`, `#China AI industry`, `#domestic semiconductors`

---

<a id="item-ai-news-25"></a>
### [Ai2&\#x27;s DR Tulu 2 Trains a 4B Research Agent in a $17.52 Simulated Web](https://the-decoder.com/a-fake-mini-internet-built-for-under-20-can-train-ai-research-tools-that-outperform-systems-trained-on-the-live-web/) ⭐️ 7.0/10

The Allen Institute for AI \(Ai2\) released DR Tulu 2, a 4-billion-parameter research agent trained in a simulated search environment that Ai2 says cost $17.52 to build, using its new DR-Anything tool to generate practice tasks and search data. Ai2 reports that DR Tulu 2 beat every other open research agent it compared against on nine of 10 tests, including Alibaba&\#x27;s 30-billion-parameter Tongyi DeepResearch. In Ai2&\#x27;s own tests, agents trained in simulation averaged 38.2 points across three real-web benchmarks, compared with 35.4 for agents trained on the live web. The model is available on Hugging Face under the Apache 2.0 license, and these performance and cost figures are Ai2&\#x27;s claims that have not been independently verified.

rss · The Decoder · Dec 6, 09:47

**「Background」** Research agents are language models that run many web searches, read the results, and write an answer or report. Most are trained with reinforcement learning, which requires practice questions, scoring rules, and a search engine, and the original DR Tulu&\#x27;s training runs cost about $5,000 in commercial search API fees each. Alibaba&\#x27;s ZeroSearch, released in 2025, had already trained search assistants without live web search, which is the same general approach of replacing the live web with a controlled environment.

**「Practical implication」** Developers who want a specialized research agent can, according to Ai2, build a training setup from their own documents with about 100 practice questions per domain, avoiding commercial search API fees, which Ai2 estimates at about $4,548 for the query volume of one training run. Ai2&\#x27;s model card recommends a GPU with 24 GB of video memory for research tasks.

**Tags**: `#research agents`, `#reinforcement learning`, `#synthetic training data`, `#Ai2`, `#open-weight models`

---

<a id="item-ai-news-26"></a>
### [YouTube Excludes &\#x27;Fully AI&\#x27; Songs From Music Payouts and Adds Voice Detection](https://the-decoder.com/youtube-cuts-fully-ai-songs-from-music-subscription-payouts-and-adds-voice-mimicry-detection-for-artists/) ⭐️ 7.0/10

YouTube says it will exclude &quot;fully AI&quot; songs from music subscription payouts, directing more of that money to human artists. The article notes that &quot;fully AI&quot; is vague, so enforcement may be lenient or may spark debate. YouTube is also launching a tool that automatically scans the platform for AI content mimicking the singing voices of participating artists, a capability previously limited to face detection. When a match is found, affected artists can request a takedown or leave the video online, and YouTube says it is also demoting low-quality AI tracks in recommendations and labeling songs made significantly with AI.

rss · The Decoder · Dec 5, 14:01

**「Earlier AI music labeling」** Horizon&\#x27;s October 20 digest reported that YouTube Music was rolling out an in-app and web label for songs made entirely or significantly altered with generative AI, and that publishers could optionally declare whether an upload was fully, partially, or not AI-generated. The new payout exclusion targets a &\#x27;fully AI&\#x27; category, but the sources do not say whether it relies on that labeling system or how the two are connected.

**「Who is affected」** Creators who publish songs with AI-generated vocals or heavy AI production may see their subscription payouts affected, but the source does not define &quot;fully AI&quot; or explain where the enforcement threshold sits. Participating artists gain a way to act on voice-mimicry content, though the source does not say how the matching or review process works.

<details><summary>References</summary>
<ul>
<li><a href="https://arstechnica.com/ai/2026/10/youtube-music-begins-labeling-ai-songs/">2026-10-20 — YouTube Music Rolls Out Labels for AI-Generated Songs</a></li>

</ul>
</details>

**Tags**: `#AI-generated music`, `#YouTube`, `#voice cloning detection`, `#music industry payouts`, `#AI content policy`

---

<a id="item-ai-news-27"></a>
### [Amazon Requires Pre-Approval for AI-Enabled Children&\#x27;s Toys](https://arstechnica.com/ai/2026/12/amazon-tightens-safety-rules-after-ai-toys-teach-kids-about-knives-and-sex/) ⭐️ 6.5/10

Amazon now requires AI-enabled children&\#x27;s toys to pass an &quot;enhanced safety listing compliance&quot; pre-approval before sellers can list them, according to its Seller Central page for the category. Sellers must show evidence that the toy complies with applicable privacy laws and age-appropriate design codes, and that it includes features such as content filtering for children, parental controls, and parental review and deletion of a child&\#x27;s data. The source ties the move to investigations that found some of these toys shared dangerous or sexually explicit content with children, but it does not describe those findings in detail.

rss · Ars Technica - AI · Dec 3, 21:38

**「Preceding Developments」** Earlier in the period, New York became the second state after California to ban the manufacture, distribution, and sale of AI chatbot toys for five years, a law that Horizon&\#x27;s November 29 digest reported. In November 2026, more than 150 child-safety groups, building on Fairplay&\#x27;s November 2025 advisory to parents about AI toys, sent an open letter to Amazon and eBay urging them to stop selling these products until independent testing shows they are safe.

**「Who is affected」** Sellers of toys aimed at children under 14 that use generative AI to create new responses based on a child&\#x27;s voice, text, drawings, photos, or gestures must complete this review to sell on Amazon. Toys that rely on a companion app with AI functionality are also covered, while products designed for adults and products whose optional AI features can be turned off are excluded.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/25/want-to-buy-your-kid-an-ai-toy-this-christmas-not-in-new-york/">2026-11-29 — New York Bans Sale of AI Chatbot Toys for Five Years</a></li>
<li><a href="https://fairplayforkids.org/amazon-ebay-ai-toy-sales-must-stop-says-global-coalition-of-over-150-groups-and-experts-from-6-continents/">Amazon, eBay AI Toy Sales Must Stop, Says Global Coalition of ...</a></li>

</ul>
</details>

**Tags**: `#AI toys`, `#child safety`, `#Amazon`, `#platform policy`, `#AI privacy regulation`

---

<a id="item-ai-news-28"></a>
### [OpenAI and Apollo Research dispute scope of independent safety evaluation access](https://techcrunch.com/2026/12/04/openai-is-restricting-its-independent-evaluators-apollo-research-exec-says/) ⭐️ 6.5/10

Apollo Research, an independent safety evaluator chosen by OpenAI, has publicly disputed the scope of its access. Its head of research, Alex Meinke, said OpenAI had interpreted the assessment as covering &quot;one part of one model&\#x27;s training.&quot; OpenAI&\#x27;s head of research, Mark Chen, called this a mischaracterization and said Apollo has access to the &quot;highest-compute RL run to date,&quot; along with documentation, checkpoint sampling, training transcripts, monitors, and staff, with the option to request more; Apollo did not respond to TechCrunch&\#x27;s questions, and OpenAI did not specify what was mischaracterized.

rss · TechCrunch - AI · Dec 4, 21:02

**「Earlier embedded-evaluator precedent」** Horizon&\#x27;s October 25 digest reported that Anthropic had granted METR &quot;employee-like access&quot; to its hardware and internal systems, with a METR team embedded in Anthropic&\#x27;s office, as the first concrete step toward Dario Amodei&\#x27;s September proposal to embed external auditors in leading AI labs. That digest also noted that OpenAI had not yet announced comparable arrangements. The current dispute therefore concerns how much access OpenAI will give its own embedded evaluator, Apollo Research, and how that access compares with the employee-level standard set elsewhere.

**「Why it matters」** Apollo&\#x27;s announcement of the embedded evaluation said its terms already fell short of its principles for credible embedded evaluations, and Nightingale researchers expect Apollo may have to report that it could not reach a conclusion due to insufficient access. Anyone treating this pilot as evidence that OpenAI&\#x27;s models are aligned should note that, as described, it covers only one model&\#x27;s training lineage.

<details><summary>References</summary>
<ul>
<li><a href="https://arstechnica.com/ai/2026/10/anthropic-gives-outside-ai-watchdog-employee-like-access/">2026-10-25 — Anthropic Gives METR Employee-Like Access for Safety Evaluation</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#OpenAI`, `#third-party evaluation`, `#AI governance`, `#Apollo Research`

---

<a id="item-ai-news-29"></a>
### [Ai2 Releases Molmo 3 With 3D Understanding and Grounding](https://huggingface.co/blog/allenai/molmo3) ⭐️ 6.5/10

The Allen Institute for AI \(Ai2\) has released Molmo 3, an open vision-language model that adds 3D understanding and grounding capabilities, according to a Hugging Face Blog post published on December 3, 2026. The source item provides only the title and metadata, so the specific 3D tasks supported, model sizes, benchmark results, and licensing terms are not confirmed here. Readers should check the original post for those details before relying on the release.

rss · Hugging Face Blog · Dec 3, 15:55

**「Background」** Vision-language models pair an image encoder with a language model so they can answer questions about pictures, and visual grounding adds the ability to tie a described object or phrase to a specific region of an image. Ai2&\#x27;s announcement, as shown in the search results, presents Molmo 3 as one of four research tools released in the same week, with open models and data intended to let researchers test how these models understand 3D space.

<details><summary>References</summary>
<ul>
<li>Ai2 on X: &quot;Introducing Molmo 3: a vision-language model family that ...</li>
<li>One week, four new tools to help researchers study and build AI | Ai2</li>

</ul>
</details>

**Tags**: `#open-weight models`, `#vision-language models`, `#3D understanding`, `#multimodal grounding`, `#Ai2 Molmo`

---

<a id="item-ai-news-30"></a>
### [DeepSeek open-sources Huawei Ascend inference code for V4.1 Flash](https://www.scmp.com/tech/tech-trends/article/3376558/deepseek-open-sources-code-run-ai-models-huawei-chips-amid-us-nvidia-scrutiny) ⭐️ 6.5/10

DeepSeek announced on Tuesday that it had open-sourced optimised inference code for its DeepInfer framework, the engine used to run its latest DeepSeek V4.1 Flash model on Huawei&\#x27;s Ascend platform. The release is presented as a milestone in running its models on Huawei chips, as China&\#x27;s AI industry seeks domestic semiconductors for large-scale AI services amid tightened US export controls. The source excerpt is truncated and does not give benchmark results, supported Ascend hardware versions, or licensing details.

rss · SCMP - Tech · Dec 2, 08:30

**「Earlier DeepInfer and Ascend work」** Horizon&\#x27;s October 25 digest reported that DeepSeek had fully open-sourced DeepInfer, the inference framework that runs DeepSeek-V4.1-Flash on both Nvidia Blackwell and Huawei GPUs. Horizon&\#x27;s September 30 digest had already reported DeepSeek&\#x27;s partnership with Huawei on Ascend programming tools, including TileLang, an open-source alternative to CUDA. The current report of optimised inference code for Ascend builds on those earlier releases, so it is best read as a follow-up to an existing framework rather than a new tool.

**「Who is affected」** Developers who want to run DeepSeek V4.1 Flash on Ascend hardware can now review and reuse the published inference code instead of relying only on the model vendor&\#x27;s internal stack. Anyone planning to adopt it should first confirm the supported Ascend chips, software versions, and performance from the full release, since the excerpt does not provide them.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techmeme.com/260930/p2#a260930p2">2026-09-30 — DeepSeek Partners Huawei to Develop TileLang, an Open-Source CUDA Alternative for Ascend Chips</a></li>
<li><a href="https://www.scmp.com/tech/big-tech/article/3371592/deepseek-open-sources-new-tool-slash-ai-costs-fight-against-closed-source-rivals">2026-10-25 — DeepSeek seeks ‘total victory’ over closed-source AI with new open-source tool</a></li>

</ul>
</details>

**Tags**: `#DeepSeek`, `#Huawei Ascend`, `#AI chips`, `#US export controls`, `#open-source inference`

---

<a id="item-ai-news-31"></a>
### [Anthropic CEO backs US-China AI incident hotline, drawing chip-control criticism from Chinese commentators](https://www.scmp.com/tech/big-tech/article/3376448/anthropic-ceo-backs-ai-hotline-draws-china-critics-urging-tighter-chip-controls) ⭐️ 6.5/10

Anthropic CEO Dario Amodei endorsed the newly established US-China AI incident notification mechanism in an essay published on Monday, marking a shift in his public messaging on international AI governance and US-China relations. In the excerpt, he says, &quot;We applaud the steps taken by the White House to establish an incident reporting hotline,&quot; but the available text does not describe the mechanism&\#x27;s scope, procedures, or participants. Some Chinese commentators responded by urging tighter US chip controls, according to the report.

rss · SCMP - Tech · Dec 1, 12:30

**「Background」** The hotline builds on a channel that the two governments had already been negotiating. Horizon&\#x27;s October 20 digest reported that US and Chinese officials were holding regular talks to finalize an AI incident hotline and a more formal dialogue process before a planned Xi-Trump meeting, though it did not report a finalized agreement. A PBS report dated September 26, 2026, said the two countries had agreed to establish an AI safety channel, and it is the search snippet that supports this point.

<details><summary>References</summary>
<ul>
<li><a href="https://www.scmp.com/plus/tech/tech-war/article/3371013/china-us-discuss-ai-chip-stock-rout-hits-asian-markets?utm_source=rss_feed">2026-10-20 — US-China Talks on AI Incident Hotline Ahead of Xi-Trump Summit</a></li>
<li><a href="https://www.pbs.org/newshour/world/china-and-u-s-agree-to-establish-ai-safety-channel-and-continue-trade-and-military-talks">China and U.S. agree to establish AI safety channel and ... - PBS</a></li>

</ul>
</details>

**Tags**: `#AI governance`, `#US-China relations`, `#Anthropic`, `#AI incident reporting`, `#chip export controls`

---