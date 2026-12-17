# State aid learning

## Imputability Trainer

`imputability-trainer.html` is a single-file learning app for the imputability condition of Article 61(1) EEA / Article 107(1) TFEU.

Live version: https://claude.ai/artifact/DCjMkVP7kXpD67akQqxoMP

**What's in it**

- **8 units, 84 cards**: Foundations, Stardust Marine, the indicators (RODIN-LSA), proof in hard cases (Commerz, Comune di Milano, Tercas), public objectives in governance documents (built from the user's own case map, checked against the sources: SACE, Tercas, Landsbankinn, PostNord, Gagnaveita, Comune di Milano, AG Jacobs), levies and intermediaries (Pearle, Doux Élevage, Steinike), EEA-law obligations (Deutsche Bahn, NoA ¶44–46), and traps and distinctions.
- **Case Ladder** (unit 02, in Foundations): 18 cases unlocked one at a time, ordered from most to least important for imputability work: Stardust Marine, Commerz Nederland, Comune di Milano, Tercas, PostNord, Van der Kooy, Landsbankinn (ESA), Gagnaveita (ESA), Pearle, Doux Élevage, Deutsche Bahn, Vent De Colère, SACE, Steinike & Weinlig, ENEA, PreussenElektra, Fondul Proprietatea, Synnøve Finden. Each level shows a case brief (number, court, date, facts, holding, memory hook), then 5 questions on that case only: facts to name, holding, a key passage to complete, a key detail, and name recall. Case numbers are shown for reference but never tested. Missing at most one passes the level. The case then joins "Practise the mix" and the spaced review, and the next level unlocks. About two-thirds of the mix is "fill the gaps and name the case": 50 key passages, each specific to one case (formulas that later judgments repeat are left out), and both the gaps and the case must be right. As an alternative to the mix, **Match the cases** shows up to 12 unlocked case briefs (the card shown on Replay), 4 per round. The case name and number, and any country, nationality, city, local company or body and national currency, are blacked out. The memory hook is available as a hint. You match each brief to one of 6 names (2 are decoys). Cases you mix up come back in fix rounds until you match them first time.
- **Exercise types**: multiple choice, true/false, fill the gaps, match the pairs, put in order.
- **Spaced review** using Leitner boxes (1, 3, 7, 14, 30 and 60 days), interleaved across units.
- **Confidence check**: "I'm guessing" versus "Check". Confident mistakes come back fastest.
- **Case Lab**: 8 fictional EEA scenarios built on real case patterns. You sort the facts (supports / against / not decisive), then give a verdict.
- **Explain it**: 9 free-recall prompts, including drafting a decision recital. Claude grades them against the key points, or you grade yourself.
- **Notes**: one primer per unit, plus a one-line case deck.

Answer options are balanced, so guessing the longest (or shortest) option does worse than chance. Across 82 multiple-choice questions and verdicts, the correct answer is the longest 18% of the time and the shortest 17%, against 25% for a random guess.

Every answer cites the pinpoint paragraph and links to the official text (EUR-Lex / EFTA Court).

## GBER Trainer

The same app has a second course, reached with the **Imputability / GBER** switch in the header. It covers Commission Regulation (EU) No 651/2014 as consolidated on 1 July 2023:

- **6 units, 55 cards:** architecture and scope (Arts 1, 3, 58–59; EEA point 1j of Annex XV), thresholds and transparent aid (Arts 4, 5, 7(2), 2(26)), incentive effect (Art. 6, start of works in Art. 2(23)), intensity, costs and cumulation (Arts 7–8), publication, reporting and monitoring (Arts 9–12), and **Article 26: investment aid for research infrastructures** (with Art. 2(91), recital 49 and the EUR 35 million threshold in Art. 4(1)(j)).
- **2 Case Lab scenarios** (a university imaging centre; an early equipment order), **2 Explain-it prompts**, and a **key-numbers** table in the notes.
- Review, progress and Case Lab are kept per course.

Regulation 651/2014 applies until 31 December 2026 (Art. 59). The Commission consulted on a draft new GBER (25 February to 23 April 2026) and plans entry into force on 1 January 2027, so the content will need updating once the new text is adopted.

## Air Transport Trainer

A third course, **Air transport** in the header switch, teaches the Commission services' 2026 draft *Guidelines on State aid to the air transport sector* and how they differ from the 2014 *Guidelines on State aid to airports and airlines*, with the EEA implementation angle:

- **7 units, 66 cards:**
  - the big picture;
  - scope, definitions and the new 150 km / 90 minutes catchment area;
  - investment aid (up to 3 million passengers; 75% / 50% plus bonuses; green conditions for new capacity; notification triggers);
  - operating aid (up to 1 million passengers, until 3 April 2032; losses plus reasonable profit with claw-back);
  - what disappears (start-up aid, the existence-of-aid section, the 3–5 million band) and what replaces it;
  - SGEI, social aid and common rules;
  - bringing it into the EEA (ESA's corresponding guidelines, Treaty equivalences, remote regions in Norway and Iceland).
- **3 Case Lab scenarios** (a terminal extension, an operating grant, an island route), **3 Explain-it prompts**, and a **2014 vs 2026** comparison table in the notes.
- Each answer cites the draft's point numbers and the 2014 point it replaces. The ESA decisions adopting the 2014 Guidelines (216/14/COL) and prolonging the transitional period (152/23/COL) are linked.

The draft has not been adopted by the Commission. Figures in [brackets] (for example [500 000] passengers, the [5]-year decarbonisation plan, the [3]-year payback) and the [●] deadline are still open, so check the final text once it is adopted.

## Terminology Trainer

A fourth course, **Terminology** in the header switch, teaches the working vocabulary of ESA's Competition and State Aid Directorate: what each term is called and what it means in practice.

- **8 units, 66 cards:**
  - before notification (pre-notification, the standstill obligation, comfort letters, the simplified procedure, a complete notification);
  - the preliminary examination (phase 1 decisions, the two-month period, requests for information, deemed authorisation);
  - the formal investigation (the opening decision, publication in the EEA Supplement, interested parties, positive, conditional and negative decisions);
  - unlawful aid and recovery (misuse of aid, suspension and recovery injunctions, recovery interest, the 10-year limitation period);
  - existing aid, schemes and monitoring (appropriate measures, annual reports, evaluation plans);
  - complaints, confidentiality and national courts;
  - inside ESA (the College, written and delegation procedures, COL numbering, Protocols 3 and 4 to the SCA);
  - competition: antitrust and mergers (dawn raids, the statement of objections, access to the file, the hearing officer, commitments, leniency, fines, how cases are allocated between ESA and the Commission).
- **2 Case Lab scenarios** (a ski lift and a ferry operator), **3 Explain-it prompts**, and a **filterable glossary of 74 terms** in the notes.
- Informal terms ("phase 1", "comfort letter", "dawn raid") are taught alongside the formal ones in Protocol 3 and Protocol 4.

**Sources**:
- Protocols 3 and 4 to the Surveillance and Court Agreement (SCA), the EEA Agreement and Protocol 24 to it.
- ESA's guidance: Best Practice Guidelines (534/09/COL), simplified procedure (533/09/COL), professional secrecy, recovery interest, national courts (81/23/COL), the complaints, network and leniency notices, and the hearing officer's terms of reference (442/12/COL).
- ESA decisions and comfort letters.

Internal jargon that does not appear in public documents could not be checked.

## Access to Documents Trainer

A fifth course, **Access to docs** in the header switch, teaches ESA's *Rules on public access to documents* (College Decision 015/21/COL of 3 March 2021, in force 8 March 2021):

- **8 units, 64 cards:**
  - purpose, scope and definitions (any natural or legal person, no reasons, drafts excluded, homogeneity with Regulation 1049/2001);
  - exceptions without a public interest override (Article 4(1) security, Article 4(3) public interest and privacy);
  - exceptions with an override (Article 4(2) ESA proceedings and cooperation, 4(4)–4(7));
  - third-party consultation, partial access and the 30-year limit (Article 4(8)–(10), Article 5);
  - making and clarifying a request (the Registry, the list of documents, Articles 6–8);
  - deadlines and the confirmatory application (15 and 30 working days, the College Member's Decision on Public Access, Article 36 SCA);
  - how access is given and what ESA publishes routinely (Articles 11–16, Appendices I–III);
  - the case law: DB Schenker (E-14/11), Risdal Touring (E-4/12), Technische Glaswerke Ilmenau (C-139/07 P), Sweden v MyTravel (C-506/08 P) and ClientEarth (T-424/14).
- **2 Case Lab scenarios** (a journalist's request about an open State aid case, and a damages claimant asking for a closed competition file), **3 Explain-it prompts**, and an **at-a-glance table** of deadlines and exceptions in the notes.
- The EFTA Court judgments were given under earlier versions of the Rules (407/08/COL and 300/12/COL), whose article numbers differ. The paragraphs cited were checked against the judgments.

**Sources**: ESA Guidelines on the notion of State aid (Decision 3/17/COL) ¶38–46, and the judgments cited in the app. Paragraph references were checked against the full texts.

**Learning design**: retrieval practice and distributed practice, the two "high utility" techniques in Dunlosky et al. (2013), *Improving Students' Learning With Effective Learning Techniques*, Psychological Science in the Public Interest 14(1). The app adds interleaving, elaborative feedback, the hypercorrection effect and application to fact patterns.
