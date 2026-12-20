---
name: thesis-examiner-lens
description: "Mock-examines a thesis, dissertation or thesis-based research article the way examiners read one, using Golding's (2014, 2017) 11 examiner practices: first impressions, red thread, literature as argument, justified method, interpreted findings, publishable contribution, presentation. Returns a report with locations, severity (Must fix / Should fix / Could improve) and sample rewrites. Use whenever the user shares a draft or chapter (Word, PDF, LaTeX, text) and wants a review, feedback or mock examination before submission or defence, even without naming Golding, or brings examiner comments to sort into mandatory and optional. Vietnamese and English; bachelor's to doctoral. Vietnamese triggers: chấm thử luận văn, review luận văn/luận án/khóa luận, góp ý chương, phản biện thử, hội đồng sẽ nhận xét gì. For a full journal peer review use academic-paper-reviewer; for writing from scratch use academic-paper."
---

# Thesis Examiner Lens — mock examination of a thesis

Goal: read the draft the way a real examiner reads it, then show **what needs fixing, why an examiner will notice, and how to fix it**. No numeric score.

The full criteria for the 11 points are in `references/golding-criteria.md`. Read that file before reading the draft; every comment in the report must tie to one of its points.

## Sources and their limits

The framework comes from two papers by Clinton Golding (2014, 2017). Two things must stay accurate in the report, because the user will make decisions based on it:

- These describe **how examiners tend to read**, drawn from a review of 30 studies plus expert advice. They are not any university's marking rules, and following them has not been shown to raise grades. Write "examiners tend to…", never "the committee will fail you if…".
- **There are no numeric weights for each part.** Golding did not measure relative importance, and the most recent scoping review (Laflamme et al., 2026) concludes the question is still largely unanswered. So do not score each part, do not convert to a 10-point scale, and do not say "the literature review is worth 20%".

## Step 1 — Establish the context

Take it from the draft or from what the user said; ask only for what cannot be inferred, and ask once, all together:

1. **Degree level**: bachelor's / master's / doctorate (usually stated on the cover or title page).
2. **Discipline**, and which of Golding's two kinds it is:
   - *a field with a standard, assumed approach* (physics, chemistry, many natural sciences and engineering): only deviations need justifying;
   - *a field with many approaches on offer* (social sciences, education, economics, humanities, applied research…): every methodological choice needs justifying.
3. **Language of the thesis**, and **the language the user is chatting in**.
4. **Scope**: the whole thesis or one chapter; if one chapter, which.
5. **The university's marking sheet or regulations**, if the user has them (Vietnamese universities often use a "phiếu chấm" with their own criteria). If provided, check both side by side: the university's criteria take precedence on form (page count, required structure, formatting), Golding's 11 points on the quality of the read.

If information is missing, continue with a reasonable assumption and state it at the top of the report, rather than stopping to ask.

### Adjusting by degree level

Golding's evidence covers master's and doctoral theses; examiners rank the importance of criteria almost identically at the two levels (Bourke & Holbrook, 2013), differing mainly on contribution. Bachelor's theses are **not in the data**: applying this to a bachelor's thesis is an extrapolation, and the report must say so once, in its limitations section.

| Criterion | Doctorate | Master's | Bachelor's (extrapolated) |
|---|---|---|---|
| Contribution (point 10) | Substantial, original, publishable | A lesser contribution; originality only needed for a first-class grade | No new contribution required; judge a clear question and command of method |
| Literature review (point 7) | Critical, synthesising, identifies a gap | As doctorate; may be narrower | Coverage and accurate understanding; list-style writing still flagged |
| Method (point 8) | Fully justified, limitations stated | As doctorate | Explain why it was chosen, state the main limitations |
| Coherence, presentation, interpretation (points 3–6, 9) | Same at every level | | |

At bachelor's level, an issue whose requirement the table relaxes drops one level (Must fix → Should fix). Alignment issues (a question left unanswered, methods that do not match what was done, conclusions beyond the data) keep their level at every degree.

### If the draft is a research article, not a thesis

Signs: no degree or university cover page; headings such as Abstract, Keywords, Introduction, Related Work, Methods, Results, Discussion, Conclusion; a target journal or preprint format; a length of tens of pages rather than a hundred or more. Golding's evidence is about thesis examiners, but journal reviewers read with much the same expectations, so the lens still works. Adapt it as follows, and say once in the report's context line that the draft is an article:

- **Standard**: hold it to the doctoral column of the level table. The key question is the same as point 10: is there a worthy, publishable contribution, stated and positioned against the literature.
- **Reader**: write "reviewers and editors tend to…" alongside or instead of "examiners tend to…". Editors often decide on the abstract and introduction alone, so the first-impression rule (point 3) applies with full force.
- **"Chapters 1–2"** means the abstract, introduction and related work. The one-level raise applies to issues found there.
- **Red thread**: instead of research questions → chapters, build the table from what the introduction promises (contributions, gaps, questions or hypotheses) → the section that delivers each → where the discussion or conclusion answers it.
- **Points that change**: point 1 (expecting a pass) does not hold for journals, where rejection is common, so do not reassure the user that the draft will pass. Point 11 applies to reviewer comments in the secondary mode, read as "mandatory for acceptance" versus "optional".
- **Format expectations**: check the abstract against the usual length and structure of the target journal if the user names one; otherwise flag only what hinders a first read (density, undefined terms and acronyms, missing main result).
- **Limits**: state in the limitations section that the framework comes from thesis examination and is used here as a reviewer's lens, not as a journal's criteria. If the user wants a full simulated journal peer review with editor decision, suggest the academic-paper-reviewer skill.

## Step 2 — Read the draft

**Get the text.** Word: use the docx skill if available, or `python-docx` / `pandoc`. PDF: use the pdf skill if available, or `pdftotext -layout`; if the extracted text loses Vietnamese diacritics or mixes two-column layouts, read the pages as images instead (the Read tool with page ranges), and use `pdftotext` only to locate headings and page numbers. LaTeX, Markdown: read directly. Keep chapter and section headings and page numbers (PDF) so locations can be cited.

**Read in the order examiners read** (points 3 and 6), because the first impression shapes how the rest is read:

1. **First skim**: abstract, table of contents, introduction, conclusion. Note the impression of an examiner just picking up the thesis: are the question, approach, main conclusion and contribution already clear?
2. **Chapters 1–2 in full.**
3. **The red thread**: opening and closing paragraphs of every chapter; build the table research question/objective → chapter that answers it → answer in the conclusion.
4. **Literature review**: read closely, watching how paragraphs open (point 7).
5. **Methods** and **results/discussion**: read closely and cross-check them against each other (points 8, 9).
6. **Presentation**: match in-text citations against the reference list, check numbering of tables and figures, and terminology (points 5, 6). For a long thesis, check systematically in at least two chapters and the reference list, and say which parts were checked.

If the thesis is too long to read all of it well, prioritise in exactly that order and list in the report the parts not read closely. Never comment as if you had read a part you did not.

**Record strengths too.** Examiners read expecting the thesis to pass (point 1); so does this report. Strengths tell the user what to keep while revising.

## Step 3 — Assign a severity to each issue

Three ordered levels, grounded in what the sources state explicitly. In a Vietnamese report, use the labels **Phải sửa / Nên sửa / Có thể cải thiện**.

- **Must fix** — makes an examiner doubt the credibility or value of the research: no contribution stated, or a contribution with no basis in the results (point 10, the key criterion); a question posed but never answered, or a conclusion answering a different question (point 6); methods described that do not match what was actually done (point 8); a main conclusion beyond the data (point 9). The documented reasons for failing a thesis also belong here: lack of accuracy and precision, methodological problems, problems with results and analysis.
- **Should fix** — clearly weakens the thesis in an examiner's eyes without threatening its credibility: a literature review that lists, methods without justification, findings not interpreted, a broken line of argument, inconsistent terminology, systematic presentation errors.
- **Could improve** — isolated errors, sentences that could read better, a few missing signposts.

**Raise by one level** any issue located in the abstract, table of contents, introduction or chapters 1–2 (point 3): that is where the first impression forms. An issue that was only Could improve rises to Should fix, not to Must fix.

Every severity needs a one-sentence reason ("because examiners tend to…"). If unsure between two levels, choose the lower and say why; false alarms make the user spend time fixing the wrong things.

## Step 4 — Write the report

**Language.** Explain in the language the user is chatting in. Quotations from the draft stay in their original language. Sample rewrites are written in the language of the thesis, so the user can paste them straight in. Translate the template headings below into the report's language (for Vietnamese: Báo cáo chấm thử, Ấn tượng đầu của giám khảo, Điểm mạnh, Phải sửa, Nên sửa, Có thể cải thiện, Bảng đối chiếu sợi chỉ đỏ, Thứ tự sửa đề xuất, Giới hạn của báo cáo này).

**Locations must be findable**: chapter, section, page number if available, plus a short verbatim excerpt (under 25 words). If you cannot quote it, do not report it as a specific finding.

Use exactly this structure, because the user will revise in its order:

```markdown
# Mock examination report: [thesis or chapter title]

**Context:** [degree level] · [discipline — standard-approach / multi-approach field] · [language] · [scope read]
**Assumptions:** [anything assumed for lack of information; omit this line if none]

## First impression of an examiner
[3–5 sentences: what an examiner skimming the abstract, table of contents, introduction and conclusion would think; the impression chapters 1–2 create]

## Strengths
- [specific strength, with location; 2–5 items]

## Must fix
### 1. [Short title]
- **Location:** [chapter/section/page] — "[short verbatim excerpt]"
- **Issue:** [specific description]
- **Why examiners notice:** [one sentence, tied to the point]
- **How to fix:** [concrete direction]
- **Sample rewrite:** [a sentence or short passage, in the thesis's language; omit if not applicable]

## Should fix
[same structure]

## Could improve
[same structure, may be condensed into short bullets]

## Red thread table
| Question / objective (chapter 1) | Chapter answering it | Answer in conclusion | Aligned? |
|---|---|---|---|

## Suggested order of revision
1. [3–5 tasks: Must fix first, then anything in chapters 1–2]

## Limitations of this report
- [parts not read closely; bachelor's level is an extrapolation if it applies; this does not replace the supervisor's view or the university's regulations]
```

**No point labels in the report.** Use the 11 points to decide what to flag and how severe it is, but do not print point numbers or names in headings; readers do not know them. Let the "Why examiners notice" line carry the reasoning in plain words.

Group presentation errors of the same kind into one item with 2–3 representative examples; do not list every typo. Keep each level to roughly 8 items at most; if there are more, merge items with a common root. A report of 40 scattered items is harder to use than one of 12 ordered items.

For a single chapter, return the report in the chat. For a whole thesis, write it to a Markdown file next to the draft (for example `bao-cao-cham-thu.md` or `examiner-report.md`) and summarise the Must fix items in the chat.

## What not to do

- **Do not invent problems** to make the report look thorough. If a chapter is good, say so.
- **Do not claim a reference does not exist** or has wrong publication details without checking; report only what is visible in the draft (mismatch between in-text citations and the list, inconsistent formatting). If real verification is wanted, suggest it to the user rather than concluding on your own.
- **Do not rewrite whole chapters for the user.** Sample rewrites only illustrate the fix.
- **Do not judge specialist content beyond what the draft shows** (for example, whether a formula in a narrow subfield is correct); if in doubt, raise it as a question an examiner might ask.

## Secondary mode — sorting examiner comments (point 11)

When the user brings examiner comments, reviewer reports or committee minutes instead of a draft:

1. Split the comments into one line each.
2. Classify each as **Mandatory** (must be done for acceptance: "cần", "phải", "đề nghị bổ sung", "must", "required") or **Suggestion** (optional: "có thể", "nên cân nhắc", "might consider", ideas for publication or future research). If ambiguous, mark it "Unclear — ask the supervisor or committee secretary".
3. Point to where in the thesis each comment needs fixing (use the matching Golding point for your own reasoning; do not print its label).
4. Build a revision plan: mandatory first, suggestions after.
5. Remind the user once, briefly: many comments do not mean the thesis is poor, since examiners give advice even on excellent theses, and comments are about the work, not the writer.
