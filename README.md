# Thesis Examiner Lens

**English** | [Tiếng Việt](README.vi.md)

**A Claude skill that mock-examines a thesis, dissertation or research article the way examiners actually read one.**

The skill is built on two works by Clinton Golding, University of Otago (New Zealand):

- Golding, C., Sharmini, S., & Lazarovitch, A. (2014). What examiners do: What thesis students should know. *Assessment & Evaluation in Higher Education, 39*(5), 563–576. https://doi.org/10.1080/02602938.2013.859230. A review of 30 studies covering about 3,500 examiner reports and 1,300 master's and doctoral theses.
- Golding, C. (2017). Advice for writing a thesis (based on what examiners do). *Open Review of Educational Research, 4*(1), 46–60. https://doi.org/10.1080/23265507.2017.1300862. Turns those findings into advice for writers; licensed CC BY 4.0.

---

## What the skill does

Give it a draft (Word, PDF, LaTeX, Markdown or pasted text), either the whole thesis or a single chapter. The skill reads it in the order examiners tend to read and returns a **mock examination report** with:

- **An examiner's first impression:** what someone skimming the abstract, table of contents, introduction and conclusion would think.
- **Strengths:** what to keep while revising.
- **Issues to fix** at three levels: **Must fix / Should fix / Could improve**. Each item gives a precise location (chapter, section, page), a verbatim excerpt, why examiners notice it, how to fix it and a sample rewrite.
- **A red thread table:** research question or objective → chapter that answers it → answer in the conclusion. It shows which questions are left unanswered.
- **A suggested order of revision** and **the limitations of the report**.

It also has a **secondary mode**. Give it examiner or reviewer comments, and it splits them into single points, sorts them into **mandatory** and **optional**, and builds a revision plan.

**Scope:**
- Master's theses and doctoral dissertations: matches Golding's evidence.
- Bachelor's theses: extrapolated from that evidence; the report says so.
- Research articles: read through a peer reviewer's lens.
- Vietnamese and English. The report is written in the language you chat in; sample rewrites are written in the language of the draft.

### Reading order

```mermaid
flowchart LR
    A[Context<br/>level · field · scope] --> B[First skim<br/>abstract · contents<br/>introduction · conclusion]
    B --> C[Close read<br/>chapters 1–2]
    C --> D[Red thread<br/>start and end of each chapter]
    D --> E[Literature review]
    E --> F[Methods ↔<br/>results]
    F --> G[Presentation<br/>citations · tables · terms]
    G --> H[Report<br/>Must fix · Should fix<br/>Could improve]
```

---

## Golding's 11 things examiners do

| # | Examiners… | What the skill checks |
|---|---|---|
| 1 | **Expect a thesis to pass.** They read in good faith and only consider failing it for serious errors that threaten the credibility of the research. | Records strengths too. Only issues that truly threaten credibility go under "Must fix". |
| 2 | **Are consistent, unless the thesis is unusual.** Examiners across institutions, fields and countries look for the same core qualities; they tend to disagree when a thesis takes an unusual path. | For an unusual structure or approach, checks that the writer explains why. |
| 3 | **Judge a thesis by the end of chapter 1 or 2.** First impressions have inertia. | Issues in the abstract, contents, introduction and chapters 1–2 are raised one level. |
| 4 | **Read as academics and as ordinary readers.** They want a tight argument and also clear text that is easy to follow. | Flags hard-to-follow sentences, undefined terms and overly dense passages. |
| 5 | **Are irritated by presentation errors.** A few are forgiven; repeated ones make them doubt the data as well. | Matches citations against the reference list, checks table and figure numbering, groups errors of the same kind. |
| 6 | **Favour a coherent thesis.** They read in chunks over many days and need a "red thread" through it. | Builds the question → chapter → conclusion table; checks signposting, chapter summaries and consistent terms. |
| 7 | **Favour engagement with the literature.** They want it analysed and synthesised, not listed. | Flags list-style reviews ("Author A (year) argues…") and checks that a research gap is identified. |
| 8 | **Favour a convincing approach.** They accept many methods, provided the choice is justified. | Checks the rationale for the method, the match between the described and the actual method, and stated limitations. In fields with a standard approach, only deviations need justifying. |
| 9 | **Favour engagement with the findings.** Findings must be interpreted and tied to the question, not just listed or overstated. | Flags conclusions beyond the data (for example causal claims from correlations) and results sections that only restate tables. |
| 10 | **Require a publishable contribution.** This is the key criterion; original does not mean ground-breaking. | Checks that the contribution is stated and grounded in the results; the bar is adjusted by degree level. |
| 11 | **Give both summative and formative feedback.** Even excellent theses receive plenty of advice. | Secondary mode: sorts comments into mandatory and optional. |

The full criteria are in [`references/golding-criteria.md`](references/golding-criteria.md).

### Limitations

- This describes **how examiners tend to read**, not any university's marking rules. Following it has not been shown to raise grades.
- **There are no numeric weights for each part.** Golding did not measure relative importance, and the most recent scoping review (Laflamme et al., 2026) concludes the question is still largely unanswered. So the skill gives no score, only a severity for each issue.
- The report does not replace your supervisor's view or your university's regulations. If you have the university's marking sheet, give it to the skill: its criteria take precedence on form, while Golding's 11 points cover the quality of the content.

---

## Installation

### Claude Code (CLI, or the Code tab of the Claude app)

Clone the repository into your personal skills folder:

**Windows (PowerShell):**
```powershell
git clone https://github.com/Wis-olle/thesis-examiner-lens.git "$env:USERPROFILE\.claude\skills\thesis-examiner-lens"
```

**macOS / Linux:**
```bash
git clone https://github.com/Wis-olle/thesis-examiner-lens.git ~/.claude/skills/thesis-examiner-lens
```

Open a new session and type `/thesis-examiner-lens`, or just ask something like "mock-examine this thesis", "review chapter 2" or "review this paper like a referee".

To update: `git -C ~/.claude/skills/thesis-examiner-lens pull`

### Claude.ai / the chat in the Claude app

1. Download `thesis-examiner-lens.skill` from [Releases](https://github.com/Wis-olle/thesis-examiner-lens/releases), or zip the repository folder yourself (containing `SKILL.md` and `references/`).
2. Go to **Settings → Capabilities → Skills** and upload the file.

---

## Examples

```
/thesis-examiner-lens mock-examine chapters 1 and 2 of D:\thesis\thesis_v3.docx
```
```
Review the abstract and introduction of this paper: D:\paper\draft.pdf
```
```
Here are the comments from two reviewers; which ones are mandatory? [paste comments]
```

---

## Structure

```
thesis-examiner-lens/
├── SKILL.md                      # Workflow: context → read → severity → report
└── references/
    └── golding-criteria.md       # The 11 points: what examiners do, advice, checks, warning signs
```

## Citing the sources

If you use this skill in academic work, cite Golding's original papers (see the top of this page). This skill is an interpretation and application of those works, not a product of their authors.
