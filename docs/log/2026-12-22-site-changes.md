# Site Change Log: December 22, 2026

| | |
|---|---|
| Author | Rob Tyrie, Ironstone Advisory |
| Date | Tuesday, December 22, 2026 |
| For | Dot (Robot(Dot)), who edits ironstoneadvisory.com |
| Status | Work order for ironstoneadvisory.com, not canonical |
| Sources | Site and repo check, Dec 22, 2026; Rob's rulings of Oct 28 and Nov 23, 2026 |
| License | [CC BY 4.0](../../LICENSE-docs) |

> **Reading note.** This is Dot's work order for ironstoneadvisory.com. Logs record what happened; RFCs define. The canonical source wins: where the site and an RFC disagree, the site changes. For the Creation Model the canonical source is Ironstone-Advisory/Ironstone-Creation-Model-Legacy (private). This log replaces the [November 23 work order](2026-11-23-site-changes.md) and carries forward everything still open. Work from this one only.

## What the check found

**Done or overtaken since November 23:**

- Methods page: "the Ironstone xLab" is gone (old change 5b).
- Methods page: the Cube link now reads "Read Critical Cube v1.5, its prompt and worked example". That names the version, so old change 5a is closed.
- Methods page, Creation Model guide and glossary: Execute now comes before Archive, and competition is listed as the fourth outside force. Both match RFC-0005 1.8.
- Glossary: the updated date now reads "Updated December 20, 2026."
- Licensing & Attribution: a NeoLibrary paragraph now states Apache 2.0 for the code and tests and CC BY 4.0 for the documents, with links to both license files on GitHub. That covers part of old change 3.

**New on the site:**

- The Creation Model guide and the Methods page now cite a "working specification", v2.0.2. The guide calls it "RFC-0005 v2.0.2" and calls this repo's RFC-0005 (1.8) the "earlier NeoLibrary RFC". This check couldn't read the private Creation Model repo, so it can't confirm that version.
- The AI Practitioner Maturity Model (AIP-MM) has a glossary entry and a [field note](https://www.ironstoneadvisory.com/insights/field-notes-essays/how-much-of-the-work-can-you-own-with-ai), December 20, 2026.

**Still open:** the Cube foundation and Cynefin check, "faces" for the Cube, the methods license statement and the MetaRAG glossary entry.

**Limits of the check:** pages were read through a tool that summarizes, so some wording wasn't seen in full. The Books and Templates pages came back as stored copies from October 17, 2026, so their current content wasn't checked.

## Instructions for Dot

### Rules

1. The site is a Google Site. Edit it in the Google Sites editor while signed in as rob@ironstoneadvisory.com.
2. Make only the changes below. Don't reword anything else, and don't change layout, navigation or images.
3. Copy replacement text exactly as written here, including capitals and punctuation. Don't add em dashes.
4. If the text to find isn't on the page, or appears more than once where this log expects one, stop and report it. Don't guess.
5. Before editing, compare the editor draft with the published site. If the draft already has a change, don't type it again; note it in your report. Don't restore an old version yourself.
6. Click **Publish** once, after every change is made, then check each page against its "Check" line.
7. Report the result to Rob: which changes you made, which were already in the draft, and any step that failed and what the page showed.

### Change 1: Critical Cube page, foundation and Cynefin check (open since October 28)

**Page:** https://www.ironstoneadvisory.com/what-we-do/ironstone-methods/ironstone-critical-thinking-cube

**1a. Add the foundation.** Insert this section just before "1. The 5 Ws: establish the situation":

> **Before the Cube: the foundation**
>
> Write three lines before turning the Cube at all:
>
> - **Base assumption.** What are we taking as true?
> - **Context.** What's happening around this?
> - **Key question.** The one question the analysis has to answer.
>
> If you can't write the key question in one sentence, you're not ready for the Cube.

**1b. Add the Cynefin check.** Insert this section just after the "SWOT checks every aspect" section (change 2 renames that heading) and before "Use the Cube within the Creation Model":

> **After the Cube: the Cynefin check**
>
> Close by placing each part of the problem in a Cynefin domain (Dave Snowden's framework):
>
> - **Clear:** known answers. Apply best practice.
> - **Complicated:** answerable by experts. Analyse, then act.
> - **Complex:** unknowns that only experiments reveal. Probe, then act.
> - **Chaotic:** no stable pattern yet. Act to stabilize first.
>
> Then state how uncertain the whole picture is. The Cynefin check tells you which parts of the plan to execute and which to run as experiments.

**Check:** the foundation comes before the 5 Ws, the Cynefin check comes after the SWOT section, and the page still says Version 1.5.

### Change 2: "Faces", not "aspects", for the Cube (open since November 23)

RFC-0006 calls the Cube's six parts faces. The Methods page is new in this change.

**2a. Methods page:** https://www.ironstoneadvisory.com/what-we-do/ironstone-methods

| Find | Replace with |
|---|---|
| Critical Cube v1.5 examines it through six aspects: | Critical Cube v1.5 examines it through six faces: |
| SWOT checks each aspect. | SWOT checks each face. |

**2b. Glossary:** https://www.ironstoneadvisory.com/insights/glossary

| Find | Replace with |
|---|---|
| A method for examining a decision through six aspects: | A method for examining a decision through six faces: |
| Version 1.5 applies SWOT to each aspect. | Version 1.5 applies SWOT to each face. |
| SWOT checks every aspect; it is not an additional aspect. | SWOT checks every face; it is not an additional face. |

**2c. Critical Cube page:** https://www.ironstoneadvisory.com/what-we-do/ironstone-methods/ironstone-critical-thinking-cube

First find "SWOT is now a check applied to every aspect, not a separate face." and replace it with "SWOT is now a check applied to every face, not a separate face of its own."

Then change "aspect" to "face" and "aspects" to "faces" everywhere else the word means one of the Cube's six parts, including the headings "The six aspects" and "SWOT checks every aspect", "six-aspect", and the reusable prompt. List every sentence you changed in your report.

Don't change the [archived earlier guide](https://www.ironstoneadvisory.com/insights/field-notes-essays/critical-cube-earlier-guide).

**Check:** none of the three pages uses "aspect" for the Cube's parts.

### Change 3: Licensing & Attribution page (open since October 28, shortened)

**Page:** https://www.ironstoneadvisory.com/licensing-and-attribution

Leave the existing NeoLibrary, Grey Swan Guild and photo credit text as it is. Directly after "Original Ironstone Advisory content is © Ironstone Advisory.", insert:

**3a. Now:**

> **Ironstone methods.** The source documents for the Ironstone Critical Thinking Cube (Critical Cube) and the Evidence Ladder are published as RFCs at github.com/Ironstone-Advisory/neolibrary under Creative Commons Attribution 4.0 (CC BY 4.0). You may share and adapt them. Credit: "Rob Tyrie, Ironstone Advisory."
>
> **NeoLibrary Commons.** The test corpus at github.com/Ironstone-Advisory/neolibrary-commons is CC BY 4.0.
>
> All of Ironstone Advisory's public repositories are at github.com/Ironstone-Advisory.

**3b. Only after Rob has merged both Compass license pull requests** ([bullshit-compass-v2 #2](https://github.com/Ironstone-Advisory/bullshit-compass-v2/pull/2) and [BullshitCompass #1](https://github.com/Ironstone-Advisory/BullshitCompass/pull/1)). Both were open on December 22. If either is still open, skip 3b and report it. Otherwise insert this after the "Ironstone methods" paragraph:

> **Bullshit Compass.** The Bullshit Compass method documents (the RFC FS02 specification, its specs and use cases) are under Creative Commons Attribution 4.0 (CC BY 4.0), and its code is under the MIT License. Both are published at github.com/Ironstone-Advisory/bullshit-compass-v2 (current) and github.com/Ironstone-Advisory/BullshitCompass (v1).

Link targets:

- github.com/Ironstone-Advisory/neolibrary → https://github.com/Ironstone-Advisory/neolibrary
- github.com/Ironstone-Advisory/neolibrary-commons → https://github.com/Ironstone-Advisory/neolibrary-commons
- github.com/Ironstone-Advisory/bullshit-compass-v2 → https://github.com/Ironstone-Advisory/bullshit-compass-v2
- github.com/Ironstone-Advisory/BullshitCompass → https://github.com/Ironstone-Advisory/BullshitCompass
- github.com/Ironstone-Advisory → https://github.com/Ironstone-Advisory
- CC BY 4.0 → https://creativecommons.org/licenses/by/4.0/

**Check:** the page names CC BY 4.0 for the Cube and the Evidence Ladder, and every GitHub link opens the right repository.

### Change 4: Glossary, add MetaRAG (open since October 28)

**Page:** https://www.ironstoneadvisory.com/insights/glossary

**4a.** Add this entry directly after "RAG" and before "NeoLibrary", in the same format as the others. The text is from RFC-0001 1.1:

> **MetaRAG:** Retrieval-augmented generation that uses meta information about documents, such as tags, an ontology and the documents' own structure (contents, headings, summaries, index), to ground what is retrieved and the answers that large language models give. It does not need the full text of the documents. The ontology and meta information can be created in many ways.

**4b.** Find "Updated December 20, 2026." and replace the date with the day you publish, in the same format.

**Check:** MetaRAG follows RAG and reads exactly as above.

## Waiting on Rob

Dot doesn't touch these until Rob decides and a work order says so:

| # | Question | What the check saw |
|---|---|---|
| 1 | Which Creation Model version is current, and should RFC-0005 here follow it? | The site cites "RFC-0005 v2.0.2". RFC-0005 in this repo is 1.8, Accepted. The canonical private repo couldn't be read, so v2.0.2 is unconfirmed |
| 2 | What Ideate produces | Site guide: "IDEATE generates possibilities." RFC-0005 1.8: "ideas: options not yet judged" |
| 3 | Energies or forces | The site keeps "energy" for the eight intrinsic ones and calls fans, skeptics, competition and law "forces". RFC-0005 1.8 calls all twelve energies |
| 4 | The Cube page's Creation Model link | It goes to RFC-0005 1.8 on GitHub, which the site's own guide calls "earlier". Keep it, or point it to the site guide |
| 5 | Creation Model license statement | Rob approved a CC BY 4.0 statement on October 28 that included the Creation Model. The site now says only the earlier v1.8 RFC is CC BY 4.0. Change 3a leaves the Creation Model out until the license of the current version is settled |
| 6 | Trademark sentence for NeoLibrary and the Helix (from October 28) | Not on the site. It follows this repo's NOTICE file and hasn't been reviewed by a lawyer |
| 7 | Two repos on the site index (from November 3) | neocrm and ImportantPublicDocumentsTemplates are still linked there. neocrm is also linked from the Methods page and the glossary. Keep, or remove whichever isn't meant to be public |

## Status

- [ ] Draft compared with the published site
- [ ] Change 1: Critical Cube foundation and Cynefin check (1a, 1b)
- [ ] Change 2: faces, not aspects (2a, 2b, 2c)
- [ ] Change 3: Licensing & Attribution (3a; 3b after the Compass PRs merge)
- [ ] Change 4: Glossary (4a, 4b)
- [x] Old change 5: Ironstone Methods page, closed December 22
- [ ] Published, checked and reported to Rob
