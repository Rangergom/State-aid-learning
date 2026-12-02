# State aid learning

## Imputability Trainer

`imputability-trainer.html` is a single-file learning app for the imputability condition of Article 61(1) EEA / Article 107(1) TFEU.

Live version: https://claude.ai/artifact/DCjMkVP7kXpD67akQqxoMP

**What's in it**

- **8 units, 84 cards**: Foundations, Stardust Marine, the indicators (RODIN-LSA), proof in hard cases (Commerz, Comune di Milano, Tercas), public objectives in governance documents (built from the user's own case map, checked against the sources: SACE, Tercas, Landsbankinn, PostNord, Gagnaveita, Comune di Milano, AG Jacobs), levies and intermediaries (Pearle, Doux Élevage, Steinike), EEA-law obligations (Deutsche Bahn, NoA ¶44–46), and traps and distinctions.
- **Case Ladder** (unit 02, in Foundations): 18 cases unlocked one at a time, ordered from most to least important for imputability work: Stardust Marine, Commerz Nederland, Comune di Milano, Tercas, PostNord, Van der Kooy, Landsbankinn (ESA), Gagnaveita (ESA), Pearle, Doux Élevage, Deutsche Bahn, Vent De Colère, SACE, Steinike & Weinlig, ENEA, PreussenElektra, Fondul Proprietatea, Synnøve Finden. Each level shows a case brief (number, court, date, facts, holding, memory hook), then 5 questions on that case only: facts to name, holding, a key passage to complete, a key detail, and name recall. Case numbers are shown for reference but never tested. Missing at most one passes the level. The case then joins "Practise the mix" and the spaced review, and the next level unlocks. About two-thirds of the mix is "fill the gaps and name the case": 50 key passages, each specific to one case (formulas that later judgments repeat are left out), and both the gaps and the case must be right.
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

**Sources**: ESA Guidelines on the notion of State aid (Decision 3/17/COL) ¶38–46, and the judgments cited in the app. Paragraph references were checked against the full texts.

**Learning design**: retrieval practice and distributed practice, the two "high utility" techniques in Dunlosky et al. (2013), *Improving Students' Learning With Effective Learning Techniques*, Psychological Science in the Public Interest 14(1). The app adds interleaving, elaborative feedback, the hypercorrection effect and application to fact patterns.
