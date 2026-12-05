# higher-study

PhD research and application planning workspace.

## Research index

| Resource | Description |
| --- | --- |
| [Research guidelines](AGENTS.md) | Consistent research and verification methodology |
| [University shortlist](phd_universities.md) | Existing university comparison |
| [UTA professor shortlist](UTA/UTA_Professor_Shortlist.md) | Existing supervisor research |
| [UTA detailed report](UTA/deep-research-report.md) | Existing in-depth research |
| [Application tracker](tracking/application_tracker.md) | Application and funding milestones |
| [Professor contact tracker](tracking/professor_contact_tracker.md) | Outreach workflow |
| [Deadline tracker](tracking/deadlines.md) | Verified deadlines |

## Templates

- [Professor evaluation](templates/professor_evaluation.md)
- [Professor outreach](templates/professor_outreach.md)
- [Student feedback](templates/student_feedback.md)

## Workflow

1. Review AGENTS.md before researching a university.
2. Create a university-specific folder and Markdown shortlist.
3. Record sources, verification dates, unknowns and recruitment evidence.
4. Update tracking documents when milestones are confirmed.
5. Review diffs before committing updates.

## Privacy

This repository may be publicly visible. Do not commit personal records, private correspondence, identifying application details, confidential student feedback, or sensitive financial information. Keep those in private storage. Verify visibility before adding sensitive information.

## Standalone AI research instructions

- [University hunt](instruction/university_hunt/)
- [University professor hunt](instruction/university_professor_hunt/)
- [Individual professor hunt](instruction/professor_hunt/)

Give any web-enabled AI the workflow link and subject name. Each workflow is self-contained; see [instruction index](instruction/).

## How to use with ChatGPT or other AI agents

No need to copy the full instructions, provide a personal profile, or rely on previous chats. Start a new conversation in a web-enabled AI (ChatGPT, Claude, Gemini, or another agent) and copy one of the prompts below. Replace the example subject with the university or professor you want to investigate.

### 1. University hunt

Use for university-level research: admissions, DET/GRE, funding, research areas, living costs, tax, family resources and deadlines.

```text
Use the complete research instructions from:
https://github.com/imtiam/higher-study/tree/main/instruction/university_hunt

University: University of Texas at Dallas
```

[Read instructions](instruction/university_hunt/README.md) | [Raw Markdown](https://raw.githubusercontent.com/imtiam/higher-study/main/instruction/university_hunt/README.md)

### 2. University professor hunt

Use to discover and shortlist professors by TinyML/Edge AI research fit, recruitment, funding, mentoring and work-life balance.

```text
Use the complete research instructions from:
https://github.com/imtiam/higher-study/tree/main/instruction/university_professor_hunt

University: Texas A&M University
```

[Read instructions](instruction/university_professor_hunt/README.md) | [Raw Markdown](https://raw.githubusercontent.com/imtiam/higher-study/main/instruction/university_professor_hunt/README.md)

### 3. Individual professor hunt

Use for in-depth research on a specific professor: professional biography, recent papers, lab culture, student feedback, workload, flexibility, recruitment and funding.

```text
Use the complete research instructions from:
https://github.com/imtiam/higher-study/tree/main/instruction/professor_hunt

Professor: Jiayi Meng
University: University of Texas at Arlington
```

[Read instructions](instruction/professor_hunt/README.md) | [Raw Markdown](https://raw.githubusercontent.com/imtiam/higher-study/main/instruction/professor_hunt/README.md)

The university is optional for individual professor research, but helps distinguish professors with similar names.

### Access and saving results

- The repository is public: no GitHub plugin or account is required merely to read the instructions, provided the agent has web access.
- If the agent cannot read a GitHub directory page, replace its URL with the corresponding Raw Markdown link above. If it cannot access URLs at all, provide the instruction file manually.
- The agent must read the full latest instructions, disclose any inaccessible sources, and flag deviations, uncertainties and worthwhile alternatives. Human review is the final decision.
- To publish findings, explicitly ask: "Save the completed public-safe Markdown report to this repository, preserving existing files, and provide the commit link." This requires authorized GitHub write access. Otherwise request a Markdown report for manual upload.
- Never upload applicant/owner personal or identifying information, private correspondence, confidential student feedback or personal financial data. The privacy rules are mandatory.

Suggested order: university hunt → university professor hunt → individual professor hunt for shortlisted candidates. Each workflow can also be used independently. Agent compatibility and instruction-following quality vary; review the sources and coverage checklist before relying on results.
