# Grant List Agent

**An AI research agent that takes a company name and returns a scored Excel workbook of every grant, rebate, tax benefit, prize and accelerator the company could realistically qualify for, searched worldwide.**

It has been used on more than five real companies, and several have taken the top-ranked programs from their lists and started applying.

Demo video (2 minutes): [link]

## The problem

Finding non-dilutive funding is slow and easy to get wrong. Programs are scattered across federal, provincial, utility, foundation and international sources. They get renamed, merged and replaced. A generic search returns results that look complete and are not. The usual outcome is a short list that misses the best programs, or a long list nobody trusts.

## What this agent does

You give it a request like:

```
make me a grant list for [Company]
```

It then:

1. Reads any internal material on the company, then researches it on the web: what it does, its stage, its entity type and where it can operate.
2. Maps the company's full footprint of jurisdictions, not just its headquarters.
3. Runs 20 to 30 or more targeted searches across every required category: federal, provincial, utility and industry-association funds, private foundations, pitch competitions and accelerators, sector-specific programs, demographic-specific funds, and international funders.
4. Tries to prove its own list incomplete before delivering it (see "How it works").
5. Scores every opportunity and delivers one Excel workbook, with one row per program.
6. Finishes with a coverage log: what was searched, what was found, what was ruled out and why, and what came back empty.

## What it has been used for

Used on more than five real Canadian companies, across sectors including cleantech, critical minerals recovery, AI wildfire detection, Indigenous-led infrastructure, packaging, building products and real estate. Workbooks range from about 55 to more than 150 rows depending on how much funding exists for that company's profile.

In practice, a team opens the workbook, sorts by Chance of Success and priority, and starts on the top two or three programs. Several of these companies have done exactly that.

The same process surfaced a recurring finding worth acting on: companies that are pre-incorporation or at concept stage are blocked from most federal and provincial programs, so incorporating first unlocks the most funding. The agent flagged this in the notes for each affected company.

The instructions were also packaged as a portable spec so a colleague on a different AI platform could run the same process.

## What the output looks like

One Excel sheet with 31 columns, including:

- program name, compensation type (grant, rebate, loan, tax benefit, prize and others)
- fit score, priority, completion priority, and **Chance of Success**
- open date and deadline, colour-coded for upcoming and missed
- funding range and **estimated funding** (funding range multiplied by Chance of Success, calculated by formula)
- fund source, lead applicant, program stage fit, geographic region and country
- clickable link and notes

![Sample workbook](sample_workbook.webp) [Sample_Grants_Workbook.xlsx](Sample_Grants_Workbook.xlsx)

Please see `sample_workbook.webp` above for the layout, and `Sample_Grants_Workbook.xlsx` for the full 150-row example. It is an anonymized output from a real past run, with the company name and identifying details removed.

### Excel is the output, not the point

The workbook format exists because the people I built this for work in Excel. The real value is the deep search underneath it: the agent decides where to look, searches exhaustively, checks its own coverage and scores what it finds. The output is a thin layer on top of that. The same research could feed a dashboard, a database, a Slack or email digest, or an app, and changing the output format does not require changing the search.

## How it works

Most grant tools stop when the results look plausible. This agent is built to try to prove its own list incomplete before it ships.

- **Jurisdiction side-by-side.** It writes out every jurisdiction that should be searched next to every one actually searched. Any gap counts as unfinished work.
- **Funder family completeness.** Finding one program from a funder triggers a search for that funder's other programs.
- **Rename and successor checks.** A search on an old program name returns convincing but outdated results. Every funder is checked for a current version.
- **A closed program closes one program, not the category.** Siblings and successors are searched separately.
- **Partner-mediated eligibility.** A program is not dropped because the company alone does not qualify if a partner could be the lead applicant.
- **No invented numbers.** Amounts and deadlines come from sources. Any estimate is labelled as an estimate.
- **Honest scoring.** Chance of Success is scored against seven factors (technology fit, sector fit, stage fit, competitiveness, preferential criteria, existing funder relationship and eligibility cleanliness), and a final pass checks that every row's numbers agree with each other.

### Narrowing a search

The default scope is worldwide. A pipe-delimited request narrows it without lowering the rigor:

```
make me a grant list for X | Europe | Canada
```

The second segment takes regions or countries and expands them to the full region. The third takes individual countries only. A narrowed search gets the same full checklist, confined to that place.

## It works best with internal company information

The agent can read a company's own material before it searches the web: its pitch deck, one-pager, technical documents, key metrics, partnerships and past grant work. It connects to Google Drive for this. With that material, it knows what the company does, what stage it is at, who it works with and where it can operate, so it searches for programs that fit the real company, not just the version of it that appears online.

Public information alone is thinner and less exact, especially for smaller or newer companies. Without internal documents the matching is less precise and the scoring is less well supported, and the same search with a company's full documents behind it is stronger.

## How to run it

The agent is a set of instructions for Claude, not a standalone program.

1. Create a new Claude project.
2. Add `IDENTITY.md` and `SOUL.md` to the project as instructions.
3. Add a workbook named `Template_Grants_Master_Workbook.xlsx` that has the column layout and formatting described in `IDENTITY.md`.
4. Turn on web search. Connecting Google Drive is optional and lets the agent read a company's existing documents first.
5. Ask: `make me a grant list for [Company]`.

## Files

| File | Purpose |
|---|---|
| `IDENTITY.md` | The agent's role, workflow, search checklist, column definitions and formatting rules |
| `SOUL.md` | The agent's principles: how it decides what to include, cut and score |
| `Sample_Grants_Workbook.xlsx` | Anonymized example output (150 programs) |
| `sample_workbook.webp` | Screenshot of the sample workbook |

## Reliability

No search process can guarantee it found every program that exists. The coverage log shows what was checked so a reader can judge the result, and links, deadlines and eligibility should be confirmed with the funder before anyone applies. The agent is instructed never to invent figures and to flag estimates.

## What comes next

Today the agent finds and scores opportunities. It does not write or submit applications.

The next step is to extend it so that it finds a grant, drafts the full application package from the company's own documents and metrics, and notifies a person to approve before anything is submitted. I tried an early version of this about six months ago. The drafts were usable but not accurate enough to trust, because application answers have to match a company's real numbers and a funder's exact requirements. What I would try next:

- ground every drafted claim in a source document and flag anything unsupported
- parse each program's scoring rubric before drafting
- run the agent on a schedule so new programs surface without anyone asking
- keep a human approval step before submission

## Author

Jakub Brzezinski, UBC Sauder School of Business.
