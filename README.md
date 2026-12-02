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

**Sources**: ESA Guidelines on the notion of State aid (Decision 3/17/COL) ¶38–46, and the judgments cited in the app. Paragraph references were checked against the full texts.

**Learning design**: retrieval practice and distributed practice, the two "high utility" techniques in Dunlosky et al. (2013), *Improving Students' Learning With Effective Learning Techniques*, Psychological Science in the Public Interest 14(1). The app adds interleaving, elaborative feedback, the hypercorrection effect and application to fact patterns.
