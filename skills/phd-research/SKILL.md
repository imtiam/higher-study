---
name: phd-research
description: Research and compare PhD universities, identify potential supervisors, investigate individual professors, or prepare humanized professor-tailored outreach emails and Statements of Purpose (SOPs) with evidence-based checks on admissions, funding, departmental reputation, stipends, taxes, individual and family living costs, nearby community amenities, TinyML and Edge AI research, recruitment, mentoring, workload and family-compatible lab culture. Use for university hunts, professor shortlists, supervisor due diligence, and tailored email/SOP preparation.
compatibility: Requires current web research for verified findings. Repository write access is optional and only needed for authorized publishing.
metadata:
  version: "1.3.0"
---

# PhD research

Use this skill for public-safe, sourced doctoral program and supervisor research. It is independent of any applicant's identity or chat history.

## Select a workflow

| User request | Reference to read in full |
| --- | --- |
| Evaluate a university or doctoral program | [University hunt](references/university-hunt.md) |
| Discover or shortlist professors at a university | [University professor hunt](references/university-professor-hunt.md) |
| Investigate a named professor in depth | [Professor hunt](references/professor-hunt.md) |
| Prepare a tailored outreach Email & SOP with humanizer-loop | [Professor outreach](references/professor-outreach.md) |

Read the selected reference before researching. For a combined request, read all applicable references. If the reference cannot be accessed, disclose the limitation and do not claim full compliance.

## Execute

1. Identify the subject, target intake and, for university hunts, the requested department/program and research topic. If no department is given, identify relevant departments and disclose the assumption. Defaults in the references are US PhD, Fall 2027, TinyML/Edge AI and embedded systems. These are configurable research filters, not personal facts. Users can specify another intake, country, discipline or priorities; adapt technical and admissions checks accordingly.
2. Verify identity, campus, department and relevant official sources. Use current web research, dated primary evidence and cross-checks. If current web access is unavailable, provide only clearly labeled preliminary information and a verification plan.
3. Follow every applicable research check and output section in the chosen reference. Preserve the distinction between research fit, eligibility, recruiting, funding and supervision evidence. For university hunts, include topic-specific department reputation, average/typical stipend, federal/state/local income tax, itemized near-campus individual and family budgets, after-tax affordability and 3–4 verified nearby mosques as optional community amenities.
4. Consider worthwhile alternatives outside preferences. Explicitly state which preference is unmet, consequences, evidence, reasons to consider and next actions. Missing evidence is not a mismatch. The user makes the final decision.
5. For university hunts, enforce all 18 mandatory numbered sections and minimum fields in the university-hunt reference; output the full report in chat and portable Markdown (not just a summary or link). Run the field-level quality gate and targeted second research pass for gaps. For other workflows, produce a readable report. Include source URLs and dates. Use the [coverage checklist](references/coverage-checklist.md) to review applicable checks. Report checks as Complete, Partial, Not checked or Not applicable; disclose assumptions, omissions, conflicting evidence and human verification needed.
6. Keep applicant/owner identifying details, private records, confidential student feedback and personal financial data out of shared outputs and public repository history. Do not infer sensitive personal traits or use them as proxies for supervision quality. Distinguish classroom reviews from graduate mentoring; never infer work hours from academic output.
7. Publishing is optional: only write to a repository explicitly authorized by the user. Check visibility, inspect existing files, preserve prior findings and review proposed changes for privacy. Return the actual commit or PR link only after success. For other users, do not default to writing to the upstream repository. Never send outreach or applications without authorization.

## Example requests

- Use phd-research: university hunt for University of Texas at Dallas; Department: Computer Science.
- Use phd-research: university professor hunt for Texas A&M University.
- Use phd-research: professor hunt for Jiayi Meng at University of Texas at Arlington.
- Use phd-research: professor outreach for Jiayi Meng at University of Texas at Arlington (with private CV and base SOP).
- Use phd-research: compare two universities for Fall 2028 in computer architecture, prioritizing funded offers.

The full workflow references are bundled with this skill; no external instruction download is required after installation. Current research still requires web access.
