# Professor outreach (Tailored Email & SOP)

Input: professor name (university, department, intake, and applicant materials if provided). Goal: verify the professor's current research, prepare a tailored outreach email and tailored Statement of Purpose (SOP) matched to the professor's lab and papers, and apply the 5-pass `humanizer-loop` protocol to both documents.

## Standalone operating instructions

Input is the professor named in the user's request. No prior chat is required. Default target: US PhD, Fall 2027, TinyML/Edge AI and embedded systems unless the user specifies another program, discipline, intake, or country. Confirm the professor's identity, institution, department, and campus first; if multiple faculty share the name or affiliation is ambiguous, ask or clarify rather than guessing.

**Evidence and accuracy:** verify current faculty affiliation, lab name, official professional email, supervision eligibility, recruitment status for the target intake, and relevant recent publications/projects (prioritizing the last three years) using current web research or verified existing repository notes. Prefer official university/lab pages, publisher/DOI records, and author profiles. Include direct source URLs, publication dates, and actual verification date. Never fabricate papers, venues, metrics, grants, or email addresses. Distinguish verified facts from unknowns.

**Mandatory public privacy:** keep public repositories strictly free of applicant personal data. Never write, commit, or publish applicant/owner names, personal emails, phone numbers, addresses, employment or education history, test scores, CVs, transcripts, tailored emails, tailored SOPs, private correspondence, or indirect identifiers to `higher-study` or any public repository. Store tailored emails, tailored SOPs, and base applicant documents only in chat, local private files, or an explicitly designated private repository. Never send emails or submit applications without explicit user approval.

**Deliverables:** provide in chat (and save only to a private destination if authorized):
1. Verified professor and research-alignment brief (with sources and verification date).
2. `humanizer-loop` audit and final humanized **Tailored Email**.
3. `humanizer-loop` audit and final humanized **Tailored SOP**.
4. Pre-send verification checklist and flagged unknowns.

---

## Step 1: Verify the professor and research evidence

1. **Check existing verified notes first (if available in workspace):** inspect existing university folders (`<University_Abbreviation>/professors/<Professor_Name>.md`, `<University_Abbreviation>_Professor_Shortlist.md`, `University_Overview.md`) for prior verified facts, then re-verify time-sensitive items (affiliation, email, recruitment status, recent papers).
2. **Verify current profile and recruitment:**
   - Official faculty directory page and lab website.
   - Exact rank/title, department(s), PhD advising eligibility, and official professional email.
   - Explicit recruitment notices for the target intake (`Confirmed`, `Open invitation`, `Promising`, `Unconfirmed`, or `Not recruiting`) and funding signals (note that grants alone do not confirm RA openings).
   - If the professor is explicitly `Not recruiting` for the target intake or lacks PhD supervision eligibility, disclose this upfront before drafting outreach and note whether a department-level application or co-advisor route still makes sense.
3. **Select 2–4 anchor papers/projects (last 3 years prioritized):**
   - Record exact title, year, venue, direct link/DOI, problem, methods, target hardware/platform (MCU, wearable/SoC, mobile, edge server), datasets, and measured constraints (latency, memory, energy, accuracy) as actually reported.
   - Distinguish full-text reading from abstract-only reading.

---

## Step 2: Gather private applicant inputs and voice anchor

Collect the applicant's private materials from the user's prompt, uploaded attachments, or an authorized private local workspace (never from or committed to a public repo):
- **Base CV / resume** (degrees, coursework, publications/patents, engineering projects, measurable metrics, technical stack).
- **Base SOP** (and, if available, a **human-written SOP or writing sample** to anchor natural tone, sentence length, vocabulary, and style).
- **Target overrides** (optional): target department/program, intake, preferred research angle, or specific constraints.

Rules for handling applicant facts:
- **Preserve facts strictly:** never invent metrics, publications, patents, awards, coursework, roles, or tools not present in the applicant's materials.
- **Voice anchoring:** identify which paragraphs in the base SOP are already human-written and note the applicant's natural cadence (e.g., direct plain English, concrete problem-first openings, candid acknowledgment of research gaps).
- **Missing inputs:** if the user provides only a professor name without a CV or base SOP, ask for those materials (or produce a clearly bracketed structural template with `[Placeholder]` markers rather than fabricating applicant background).

---

## Step 3: Build concrete research alignment (Tailor-matching)

Before drafting, map 1–3 genuine technical connections between the applicant's verified background and the professor's verified work:

| Alignment element | Requirement | Avoid |
| --- | --- | --- |
| **Shared bottleneck / problem** | Link a concrete constraint the applicant has worked on (e.g., memory, battery, sensor noise, real-time deadlines) to a specific problem in the professor's lab | Generic praise ("your groundbreaking/pioneering research") |
| **Specific paper/project hook** | Reference 1–2 verified recent papers/projects by accurate name/venue/year and specific method or finding | Name-dropping a list of 5+ papers with no technical link |
| **Proposed PhD exploration** | Formulate 1 focused, testable research question or experiment realistic for the lab and the applicant's skills | Broad buzzword soup ("leverage cutting-edge AI to transform edge systems") |
| **Honest skill bridge** | Connect transferable engineering strengths while candidly noting theoretical/research gaps the applicant aims to learn in the PhD (especially in the SOP) | Claiming mastery of the professor's specialized theory if the applicant has not done it |

---

## Step 4: Draft the tailored Email and tailored SOP

### A. Tailored outreach email structure

Target **150–230 words** (concise, scannable in under 45 seconds):
1. **Header:**
   - `To:` verified official professional email (or `[Verify official email]` if unconfirmed).
   - `Subject:` `Prospective PhD Student – <Intake> | <Specific 3–6 word research focus>`
2. **Salutation:** `Dear Prof. <Last Name>,` (verify preferred title/surname).
3. **Opening (2 sentences):** Applicant's name, current role/degree, target program/department/university, and target intake.
4. **Background snapshot (2–4 sentences):** 1–2 concrete engineering/research achievements with real metrics and platforms relevant to the professor's domain (avoid dumping the entire CV).
5. **Tailored lab & paper fit (2–4 sentences):** Reference 1–2 specific verified papers/projects by the professor and state 1 concrete research question or direction the applicant wants to explore in their lab.
6. **Direct ask & attachments (1–2 sentences):** Ask whether the professor plans to recruit new PhD students for `<Intake>` and anticipates funded RA opportunities; note attached CV and tailored SOP.
7. **Sign-off:** Polite closing, full name, current title/affiliation (if applicable).

### B. Tailored SOP structure

Preserve the applicant's core story, structure, and untouched human-written background paragraphs; tailor only the sections that need university, department, and professor alignment (unless the user requests a full rewrite):
1. **Opening & motivation:** Concrete problem/motivation leading to PhD interest, ending with the exact target program, department, and university.
2. **Academic & coursework preparation:** Preserve verified academic record, relevant courses, and problem-solving foundations.
3. **Research & engineering experience paragraphs:** Preserve verified projects, publications, patents, and systems work, highlighting aspects most relevant to the professor's constraints without altering any facts or metrics.
4. **PhD research direction & gap acknowledgment:** State the specific technical problem area for the PhD, why the applicant's practical background helps, and what theoretical/methodological gaps they need the PhD to build.
5. **Tailored professor & lab fit paragraph:** Name the exact university, professor, and lab; reference 1–2 verified recent papers/projects accurately; explain how the applicant's background connects to a concrete direction in that lab.
6. **Career goal & closing:** Align post-PhD goal naturally with the research trajectory and target university/lab.

---

## Step 5: Apply `humanizer-loop` to BOTH the Email and the SOP

Run the full **5-Pass Iterative Rewriter (`humanizer-loop`)** independently on **both** the tailored Email and the tailored SOP. If a `humanizer-loop` (or `humanizer`) agent skill is loaded in the environment, follow it alongside this protocol.

**Targets:** every rewritten or tailored paragraph/section must reach **>= 85% human-sounding**, and the full document must reach **>= 90% overall**, with **zero factual drift** and **preserved author voice** (leaving untouched human-written SOP paragraphs intact unless register smoothing or typo fixing is needed).

Before Loop 1, score the **Baseline** draft (per paragraph/section and overall human %, identifying which parts are AI-written or AI-tailored). Then execute Loops 1–5 in order on both documents:

### Loop 1 — Strip Explicit AI Tells
- Remove all `not-X-but-Y` contrasts (e.g., `"not simply X, but Y"`, `"not just X, rather Y"`).
- Break forced 3-item rhetorical triads (`A, B, and C`) into 2-item pairs or separate concrete points (keep factual lists like coursework or measured metrics only when natural).
- Remove em-dashes (`—`), colon-staged setups (`"faced a practical problem: ..."`), bold inline labels inside prose, and filler.
- Remove stock AI/SOP clichés: `delve`, `testament`, `tapestry`, `leverage`, `pivotal`, `foster`, `underscore`, `awakened my interest`, `most formative`, `closely aligns with`, `rigorous research environment`, `meaningfully`, `uniquely positioned`, `bridge the gap`, `groundbreaking`, `cutting-edge`, `synergy`, `holistic`, `spearhead`, `trajectory`, `solidify`.
- **Re-evaluate:** record updated human % per paragraph/section and remaining tells.

### Loop 2 — Sentence Rhythm & Vocabulary
- Vary sentence length by mixing short, direct sentences (8–14 words) with medium ones, matching the applicant's natural cadence. Break up uniform 20+ word sentences.
- Downgrade inflated academic buzzwords into plain, direct English without losing technical precision (e.g., replace `"utilize"` with `"use"`, `"endeavor"` with `"work"`, `"paramount"` with `"key"`).
- Remove stiff hedge phrases (e.g., `"At the same time, I recognize..."`, `"In doing so..."`, `"doctoral study"` where plain wording fits better).
- **Re-evaluate:** record updated human % and remaining formal/hedge phrases.

### Loop 3 — Catch Disguised AI Patterns
- Find and remove hidden two-sentence `not-X-but-Y` pairs (`"I don't want X. I want Y."`) and `"rather than"` contrasts.
- Remove disguised triads (`"from A and B to C"`, `"spanning X, Y, and Z"`).
- Replace template openers and closers (e.g., `"I am applying to [X] because of its research on..."`, `"With my [A] and [B], I am ready/prepared to..."`, `"I am excited to contribute to..."`).
- **Re-evaluate:** record updated human % and remaining disguised tells.

### Loop 4 — Concrete Grounding & Transitions
- Replace leftover vague claims or stiff transitions (`However,`, `In particular,`, `Furthermore,`, `Moreover,`, `Additionally,`, `I was especially drawn to`, `from the ground up`, `saw firsthand`) with concrete links between tools, hardware constraints, measured metrics, and specific paper ideas.
- Verify every tailored/rewritten paragraph (and the entire Email) scores **>= 85% human**. If any paragraph is still below 85%, run targeted refinement until it passes >= 85%.

### Loop 5 — Full-Document Voice Consistency Audit
- Read the complete Email and complete SOP start-to-finish (including untouched human SOP paragraphs).
- Smooth any remaining tone or register jumps between untouched paragraphs and tailored paragraphs.
- Verify **zero factual drift** (every metric, paper title, venue, year, lab name, degree, company, and patent matches verified sources and applicant records).
- Produce for **each** document (Email and SOP):
  1. **Comparison table:** Baseline vs. Loop 5 human % (per paragraph/section and overall).
  2. **AI-tell checklist:** confirm zero `not-X-but-Y` contrasts, zero forced triads, zero em-dashes, and zero stock AI clichés.
  3. **Final humanized text** (and private file path if saved locally).

---

## Step 6: Output format & private storage routing

Present results clearly in chat in this order:
1. **Professor Verification & Alignment Summary:** institution, department, rank, verified email, recruitment/funding status, anchor papers with URLs, and 1–3 concrete alignment points + verification date.
2. **Tailored Email (`humanizer-loop` Verified):** Baseline vs. Loop 5 table, AI-tell checklist, and final ready-to-review Email.
3. **Tailored SOP (`humanizer-loop` Verified):** Baseline vs. Loop 5 paragraph-by-paragraph table, AI-tell checklist, and final ready-to-review SOP.
4. **Pre-send Verification Checklist:** email verified, paper titles/venues verified, recruitment status noted, applicant facts preserved without drift, attachments prepared, and user approval reminder before sending.

### Storage and privacy rules
- **Public repository (`higher-study` or any public repo):** NEVER write or commit tailored Emails, tailored SOPs, CVs, applicant names, or private correspondence here.
- **Private documents repository (if available and authorized):** save to `<University_Abbreviation>/<Professor_Name>/` using that repository's existing file naming conventions (e.g., `Email.md` and the private repo's standard SOP filename, plus PDF export if requested). Inspect existing files first and do not overwrite prior drafts without confirming or preserving originals as required.
- **Chat-only / no private repo:** output full Markdown in chat for the user to copy locally.
