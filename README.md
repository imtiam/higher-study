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
- [Professor outreach (Email & SOP)](instruction/professor_outreach/)

Give any web-enabled AI the workflow link and subject name. Each workflow is self-contained; see [instruction index](instruction/).

## Reusable Agent Skill

[**phd-research**](skills/phd-research/) is a portable, instruction-only skill following the [Agent Skills specification](https://agentskills.io/specification). It bundles all four research and outreach workflows, so users can install once and invoke whichever workflow they need. The original link-based instructions remain available.

### Install in a skills-compatible agent

Clone the repository and copy the entire `skills/phd-research/` folder (including `references/`) into your agent's skill directory. For example, in a Unix-like shell:

```bash
git clone https://github.com/imtiam/higher-study.git
# Claude Code: personal skill
mkdir -p ~/.claude/skills
cp -R higher-study/skills/phd-research ~/.claude/skills/
```

In a Codex project that supports project skills, copy the same folder into `.agents/skills/` at that project's root. Check the current product documentation before installing: [Claude Code skills](https://code.claude.com/docs/en/skills), [OpenAI skills](https://developers.openai.com/plugins/concepts/skills).

For other agents that support the open standard, import the complete folder using their documented skill installation method. For chat-only agents, use the direct [SKILL.md](skills/phd-research/SKILL.md) link and ask them to read the relevant bundled reference, or use the standalone prompts below. The public repository does not require GitHub write access to read.

### Invoke

Claude Code example:

```text
/phd-research university hunt: University of Texas at Dallas; Department: Computer Science
```

Natural-language examples for skills-enabled agents:

```text
Use phd-research to shortlist TinyML professors at Texas A&M University.
Use phd-research to investigate Jiayi Meng at UTA.
Use phd-research to prepare a tailored email and SOP for Jiayi Meng at UTA.
Use phd-research to evaluate UT Dallas; Department: Computer Science; Intake: Fall 2028.
```

Default intake and technical focus are configurable. Current source verification needs web access. Reports stay local or in chat unless the user explicitly authorizes repository publishing; never publish applicant personal details. The skill does not provide access to any external tools by itself.

**Maintenance:** The skill references are snapshots of the standalone instruction files. When editing a workflow, update its matching bundled reference in the same commit. Skill packaging does not establish an open-source license; review reuse terms before redistributing modified copies.

## How to use with ChatGPT or other AI agents

No need to copy the full instructions, provide a personal profile, or rely on previous chats. Start a new conversation in a web-enabled AI (ChatGPT, Claude, Gemini, or another agent) and copy one of the prompts below. Replace the example subject with the university or professor you want to investigate.

### 1. University hunt

Use for a full, mandatory 18-section university report in chat and portable Markdown: application fees/waivers, required documents, English/GRE and program-specific deadlines, degree requirements, research reputation, labs and faculty, recent papers, stipend, taxes, housing, dependent insurance, itemized individual/family budgets and funding gaps, schools/childcare, transit, mosques and halal amenities, career opportunities, alternatives and an actionable application checklist. The instructions require current evidence, explicit unknowns and a field-level completeness audit. Provide the university and optionally the department; the research topic defaults to TinyML/Edge AI unless overridden. Use the raw Markdown link if a directory page is inaccessible.

```text
Use the complete research instructions from:
https://github.com/imtiam/higher-study/tree/main/instruction/university_hunt

University: University of Texas at Dallas
Department: Computer Science (optional)
Research topic: TinyML and Edge AI
Intake: Fall 2027

Follow all 18 mandatory output sections. Show the full report in chat, include source links and a coverage audit, and do not omit unknown fields.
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

### 4. Professor outreach (Tailored Email & SOP)

Use to verify a professor's current research, prepare a professor-matched outreach email and Statement of Purpose (SOP) from your private CV and base SOP, and apply the 5-pass `humanizer-loop` workflow to both documents. Keep private CV/SOP inputs and tailored outputs outside this public repository.

```text
Use the complete outreach instructions from:
https://github.com/imtiam/higher-study/tree/main/instruction/professor_outreach

Professor: Jiayi Meng
University: University of Texas at Arlington

[Paste or attach your private CV/resume and base SOP here, or reference your private local workspace]
```

[Read instructions](instruction/professor_outreach/README.md) | [Raw Markdown](https://raw.githubusercontent.com/imtiam/higher-study/main/instruction/professor_outreach/README.md)

### Access and saving results

- The repository is public: no GitHub plugin or account is required merely to read the instructions, provided the agent has web access.
- If the agent cannot read a GitHub directory page, replace its URL with the corresponding Raw Markdown link above. If it cannot access URLs at all, provide the instruction file manually.
- The agent must read the full latest instructions, disclose any inaccessible sources, and flag deviations, uncertainties and worthwhile alternatives. Human review is the final decision.
- To publish findings, explicitly ask: "Save the completed public-safe Markdown report to this repository, preserving existing files, and provide the commit link." This requires authorized GitHub write access. Otherwise request a Markdown report for manual upload.
- Never upload applicant/owner personal or identifying information, private correspondence, confidential student feedback or personal financial data. The privacy rules are mandatory.

Suggested order: university hunt → university professor hunt → individual professor hunt for shortlisted candidates → professor outreach (tailored Email & SOP) kept strictly in private storage. Each workflow can also be used independently. Agent compatibility and instruction-following quality vary; review the sources and coverage checklist before relying on results.
