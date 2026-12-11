# Professor hunt — Jiayi Meng, University of Texas at Arlington

- Verified: 2026-12-05; target: Fall 2027 US PhD.
- Protocol: [Professor Hunt](https://github.com/imtiam/higher-study/blob/main/instruction/professor_hunt/README.md) (blob b376e04eff907f75c313a12ad5b8a3b7db975933).
- Existing [UTA shortlist](https://github.com/imtiam/higher-study/blob/main/UTA/UTA_Professor_Shortlist.md); repository path `UTA/professors/Jiayi_Meng.md`. This report contains only public professional information and generic preferences.
- **Priority B (adjacent fit / major unknowns); recruitment Unconfirmed; funding signal only; PhD mentoring confidence insufficient.** The earlier shortlist calls him A1 provisionally; this assessment applies the stricter individual-hunt rules. Neither is a probability of admission. Contact if mobile/edge AI systems are acceptable; do not assume a funded MCU-TinyML position.

## Identity and professional profile

Tenure-track Assistant Professor, UTA Computer Science and Engineering; director of Immersive Efficient Computing and Communication (IMEC²). Office ERB 550; jiayi.meng@uta.edu; +1 817-272-3729. Current doctoral advisees establish active supervision. Age not verified; no private beliefs investigated. Career stage: early-career faculty. B.E. USTC (2012–2016), MS Purdue (2016–2018), PhD Purdue (2018–Aug 2023), advisor Y. Charlie Hu; at UTA since 2023. Website updated Sep 2026. Official directory and self-authored CV agree on assistant professor; image-search label was inconsistent and not used as authority. Google Scholar and ORCID identifiers not independently disambiguated; do not use third-party citation counts (same-name records possible).

Sources: [faculty directory](https://www.uta.edu/academics/schools-colleges/engineering/academics/departments/cse/faculty-directory?byType=STI), [website](https://ranger.uta.edu/~jmeng/), [CV](https://ranger.uta.edu/~jmeng/cv/CV_Jiayi_Meng.pdf), [CAHSI](https://cahsi.utep.edu/expert/jiayi-meng/), [UNT invited talk, 2025-03-06](https://sites.google.com/view/data-science-talk-series/previous-semester-talk/spring-2025/dr-jiayi-meng), [doctoral advisor](https://engineering.purdue.edu/~ychu/), [LinkedIn](https://www.linkedin.com/in/jiayi-meng-uta-cse), [DBLP publication record](https://dblp.org/rec/conf/icc/LinRMS26.html).

## Research fit

Very strong: mobile systems, networking, edge computing, immersive XR. Strong: resource-efficient AI, task offloading, mobile energy management, latency-sensitive scheduling. Moderate: systems runtime, C/C++, embedded Linux, hardware/software co-design (potential project fit rather than confirmed current projects). Weak/unverified: MCU TinyML, FreeRTOS/Zephyr, Cortex-M/ESP32, TFLite Micro, quantization/pruning on MCUs. This work often sends DNN tasks to nearby servers; this differs from fully local inference with kilobyte-scale RAM and strict RTOS deadlines. The 2025 UNT talk confirms the emphasis on offloading vision workloads and shared wireless/server resources. Operating systems, distributed systems and cloud computing teaching supports the systems focus.

## Publications (2024–2026 plus relevant 2023 work)

Review depth is explicitly indicated. Unknown means not verified in the consulted sources, not necessarily absent from the paper. No MCU RAM, flash, energy-per-inference or worst-case timing claims verified. Publication years as recorded by venues/CV.

| Paper / date / venue | Problem, methods, platform | Dataset, results, limits, artifacts | Review depth / URL |
|---|---|---|---|
| Helix: A Flexible and Scalable NextGen Cellular Core; Nov 18–20 2026, ACM SoCC | Flexible cellular infrastructure on edge-cloud testbed | Purdue reports up to 11.6x faster request processing; best research paper; not MCU inference. Specific dataset, code, memory/energy unknown. | Institutional announcement and program, not full paper: [Purdue](https://engineering.purdue.edu/ECE/News/2026/purdue-researchers-win-best-paper-award-at-acm-socc-2026), [program](https://acmsocc.org/2026/socc26-program-papers.html) |
| Towards Persistent Dynamic Scene Understanding for Immersive Computing; 2026, ACM ImmerCom | XR scene understanding; precise method and platform unknown | Dataset, metrics, artifacts unknown | Bibliographic only: [CV](https://ranger.uta.edu/~jmeng/cv/CV_Jiayi_Meng.pdf) |
| Meta Lens: A Runtime Measurement Framework for Meta Quest Camera Security; 2026, ACM XR Security | Camera security/runtime measurements on Meta Quest headset; SoC-class platform | Dataset, numerical findings, code, latency/energy details unknown | Program/title only: [workshop](https://xrsecurity.github.io/2026/) |
| Sensor Data Transmission Optimization in Infrastructure-Assisted Cooperative Perception; 2026, IEEE ICC | Sensor communication optimization; infrastructure-assisted perception | Specific method, hardware, datasets/results/artifacts unknown | Bibliographic only: [DBLP](https://dblp.org/rec/conf/icc/LinRMS26.html) |
| Sky-Drive: A distributed multiagent simulation platform for human–AI collaborative and socially aware future transportation; 2026, JICV | Multi-terminal simulation, human-in-loop sensing, human–AI collaboration, digital twins | Uses transportation environment/behavior data; no numerical results verified; open code; simulation rather than MCU benchmark | Publisher abstract and code repository: [paper](https://www.sciopen.com/article/10.26599/JICV.2026.9210070), [code](https://github.com/BillWan-zzzyyy/Sky-Drive) |
| Towards Fine-Grained and Automated Control for Large-Scale Wireless Digital Twins; 2025, SIGCOMM demo | Extends AODT to support automated configuration without GUI | Network simulation rather than MCU; exact hardware, dataset, metrics/code not verified | Abstract and program: [UTA](https://mavmatrix.uta.edu/utalibraries_acmoapubs/130/), [program](https://conferences.sigcomm.org/sigcomm/2025/accepted-posters-demos/) |
| High-Fidelity Cellular Network Control-Plane Traffic Generation without Domain Knowledge; 2024, ACM IMC | CPT-GPT synthesizes cellular signaling traces using generative ML; network-side computation | Real phone/tablet/connected-car traces; one connected-state distribution distance 27.9% NetShare vs 6.4% CPT-GPT. Not inference latency; artifact availability not checked. | Technical text sections reviewed: [arXiv](https://arxiv.org/abs/2411.07345), [venue](https://conferences.sigcomm.org/imc/2024/toc/) |
| Do Privacy-Preserving Obfuscation Techniques Degrade the Accuracy of Odometry?; 2024, ACM MobiCom poster | Privacy–accuracy tradeoff for odometry | Dataset, device and metrics not verified | Student publication listing: [Ntokos](https://nntokos.github.io/) |
| AccuMO: Accuracy-Centric Multitask Offloading in Edge-Assisted Mobile Augmented Reality; 2023, ACM MobiCom | Schedules multiple DNN tasks from mobile device to edge server under frame deadlines | Depth estimation and visual odometry example dataset, pretrained models, implementation and scripts available; numerical performance/hardware models not verified; not MCU-local inference | Abstract and artifact (publisher full text unavailable): [DOI](https://doi.org/10.1145/3570361.3592531), [artifact, Oct 2 2023](https://zenodo.org/records/8266421) |

Research trajectory: mobile energy and AR offloading toward network-aware XR, digital twins, network infrastructure and VLM/LLM-assisted XR. CV lists 2026 CRA UR2PhD undergraduate research award for wireless-aware VLM/XR, 2025 college REU for LLM context offloading, and 2025 departmental REU for collaborative mixed reality synchronization. These are not confirmed PhD funding. Older relevant works: Coterie (ASPLOS 2020), energy-aware mobile video streaming (USENIX ATC 2021), EdgeSys 2022 best paper. See [website](https://ranger.uta.edu/~jmeng/).

## Lab and students

Four listed PhDs: Nikolaos Ntokos (2023), Wenjing Luo (2024), Afroze Rahman (2024), Danhua Zhao (2025, co-advised with Xiaojun Shang). Three undergraduate researchers. Master's alumni: Gayatri Sravya Siripurapu (thesis 2026), Sarath Chandra Viswanadh Nagadevara (thesis 2025), Dhushyanth Manjunath (website 2023 vs CV 2024; unresolved). No completed PhD or doctoral placement verified. No 2026 entrant listed; roster may be incomplete. Ntokos reports 2025 UTA graduate researcher award and 2023–24 student travel grants, and public research in XR, privacy and performance. Coauthorship with lab students and collaboration are public evidence; causal supervisor contribution, authorship fairness, internships, retention and time-to-degree unknown. [Student page](https://nntokos.github.io/), [faculty CV](https://ranger.uta.edu/~jmeng/cv/CV_Jiayi_Meng.pdf).

## Recruitment, funding and admission

- Fall 2027: Unconfirmed; no explicit target intake advertisement or open invitation verified on current website. Not evidence of closure. Ask directly.
- Funding: signal only. UT System Rising STARs 2023 and sub-award 2024 (amount/duration/topic unknown). REU awards 2025/2026 noted above (amount and duration unknown). [CV](https://ranger.uta.edu/~jmeng/cv/CV_Jiayi_Meng.pdf).
- Secondary grant listing reports NSF award 2622158, $15,000 for 2026 IEEE ICNP student travel, PI Jiayi Meng. [Listing](https://ops.opengrants.io/grants/travel-nsf-student-travel-grant-for-2026-ieee-international-conference-on-network-protocols-ieee-icnp); [NSF record](https://www.nsf.gov/awardsearch/show-award/?AWD_ID=2622158) could not be opened; amount/date/duration not independently verified. Travel funds are not doctoral salary. No confirmed multi-year PhD RA award found.
- UTA qualifying doctoral RA/TA appointments can receive 100% tuition and mandatory-fee support up to required credit hours. Specific stipend, summer coverage, health/dependent insurance, annual renewal and guarantee unknown. [Graduate school FAQs](https://www.uta.edu/academics/schools-colleges/gradschool/faqs), [funding](https://www.uta.edu/academics/schools-colleges/gradschool/funding/internal).
- GRE not required. General international graduate DET minimum 100; CSE PhD page lists TOEFL 90/speaking 23 or IELTS 7.5/speaking 7.0 under requirements, but permits DET submission in application steps. Confirm departmental DET admission threshold and RA eligibility in writing. DET cannot replace TOEFL/IELTS for TA English proficiency; separate teaching eligibility matters for funding. [CSE PhD](https://www.uta.edu/academics/schools-colleges/engineering/academics/departments/cse/phd), [international graduate](https://www.uta.edu/admissions/apply/international-graduate), [catalog](https://uta-public.courseleaf.com/academicregulations/admissions/graduate/).
- Standard fall dates: aid review as early as Jan 15, full consideration March 15, notifications early Feb–mid March, decision April 15; verify Fall 2027 cycle. International application fee $90 on CSE page. Contact CSEGradAdvising@uta.edu. Department makes admission decision.
- Texas has no state personal income tax; federal obligations and local costs remain. [Texas.gov](https://www.texas.gov/business-taxes/taxes). Affordability, schools/childcare and family insurance not evaluated in this individual report; require a separate university cost review and actual stipend offer.

## Social feedback and supervision evidence

[Rate My Professors](https://www.ratemyprofessors.com/professor/2922722): displayed overall 5/5, 100% would take again, difficulty 2.5/5, header says four ratings while five dated entries (Jan 2024–May 2026) are visible. All visible reviews are CSE 5306 coursework and positive overall; themes: patient explanations, kindness, accessibility and opportunities for extra credit. Caveats: variable attendance requirements, pop quizzes, occasional lecture boredom and perceived strict grading. Anonymous, small and inconsistent count; cannot establish PhD advising quality. Coursicle listing found but reviews not accessible; LinkedIn profile verified but no substantive supervision feedback; searches did not produce reliable professor-specific Reddit or graduate forum reports. No official mentoring testimonials or independent PhD experience verified. [Coursicle](https://www.coursicle.com/uta/?professor=Jiayi+Meng&type=reviews).

| Factor | Status | Evidence |
|---|---|---|
| Active doctoral supervision and student collaboration | Confirmed | CV, student website, paper coauthorship |
| Classroom patience and approachability | Reported | Anonymous course reviews, 2024–26 |
| Weekly research hours | Unknown | No public lab policy |
| Evening/weekend work | Unknown | No evidence |
| Remote/flexible hours; attendance | Unknown | Course rules do not establish lab rules |
| Vacation, leave, family emergencies, accommodations | Unknown | No lab policy or student evidence |
| Meetings, communication, feedback turnaround | Unknown | Classroom comments not PhD evidence |
| Autonomy, micromanagement, conflict resolution | Unknown | No verified accounts |
| Publication targets, authorship, graduation milestones | Unknown | Coauthorship does not establish policy |
| Funding pressure, renewal, summer funding | Unknown | No offer or RA budget |
| Internships, graduation time, placements, retention | Unknown | No confirmed doctoral alumni |

Green flags: active lab, public research artifacts, student coauthorship, research awards, positive classroom reviews. No substantiated adverse professional behavior found; this does not prove absence. Decision risks: unconfirmed opening, unclear funding duration, no verified graduate mentoring or completion record, mismatch with strict MCU TinyML. No inference from demographics, career stage or publication volume.

## Proposed thesis directions and skill gaps

1. Deadline-aware hybrid mobile/edge inference: schedule small local models and edge fallback with variable wireless latency. Evaluate p95/p99 latency, deadline miss rate, energy/frame, accuracy. Strongest fit with AccuMO.
2. Adaptive AI runtime for mobile XR: choose CPU/GPU/NPU execution, model variant and offloading; benchmark memory, thermal and battery costs. Strong mobile systems fit.
3. RTOS-aware TinyML sensing with mobile/edge fallback: local event detection on an MCU; escalate uncertain cases to a phone/edge server. Promising applicant-proposed extension, not a documented existing project. Ask whether he can supervise the RTOS/MCU component or co-advise.
4. Privacy-aware local inference for XR cameras: local feature extraction vs network offloading; latency, accuracy and privacy tradeoff.

Skills to develop: PyTorch or TensorFlow, model deployment and profiling, Android NN runtime / ONNX Runtime, networking and distributed systems experiments, experimental design and statistical reporting; for MCU work, TFLite Micro/CMSIS-NN, quantization, embedded profiling and RTOS scheduling. Read AccuMO and reproduce the artifact before outreach.

## Questions and outreach

Ask professor: Fall 2027 funded RA openings? Project scope and local-device execution? Co-advising possibilities? Stipend for 9 or 12 months, mandatory fees, insurance, summer and renewal guarantee? Normal weekly hours/meetings, flexibility, internships and milestones? DET-only RA eligibility and TA requirements?

Ask willing current/former students via public academic profiles: realistic hours and weekend norms, family leave/emergencies, availability of feedback, ownership and authorship, response to unsuccessful experiments, funding renewals, conference travel, internship freedom and graduation expectations. No contact made. Request permission and avoid pressuring them to disclose sensitive information.

Suggested first email (generic placeholders):

Subject: Fall 2027 PhD inquiry — real-time mobile and edge AI systems

Dear Dr. Meng,

I am interested in pursuing a PhD at UTA in Fall 2027. My background is in [relevant systems experience]. I am particularly interested in your AccuMO work on accuracy-aware DNN task offloading and your research on network-aware immersive computing. I would like to investigate deadline-aware hybrid local and edge inference for resource-constrained devices, including adaptive model selection and energy-aware scheduling.

Are you considering new PhD students for Fall 2027, and do you expect funded research assistantship opportunities? Would this direction be compatible with your lab's ongoing projects, including the possibility of embedded-device experimentation?

I would be happy to share my CV and a short research proposal. Thank you for your time.

Best regards,
[Applicant name]

## Alternatives and conclusion

- [Habeeb Olufowobi](https://dipupo.github.io/research.html): closer to RTOS/embedded constraints, security and trustworthy AI; pure TinyML optimization not established. [UTA NSF CAREER announcement, July 21 2025](https://www.uta.edu/news/news-releases/2025/07/21/nsf-career-award-for-av-security). Ask about secure MCU inference and funded openings.
- [Miao Yin](https://noodle-lab.github.io/miaoyin): model compression and hardware-aware efficient AI; MCU/RTOS target and mentoring/funding not established here. Ask whether projects target actual microcontrollers.
- [Yoon Chae](https://www.yoonchae.net/): low-power IoT, wearable sensing and edge computing; open invitation on website, target intake/funding not independently verified. Wireless-heavy work may be a mismatch for pure inference runtime. Ask about MCU deployment.

Weights per protocol: work-life 30%, fit 25%, funding 20%, mentoring 15%, outcomes 10%. Insufficient evidence for numerical weighted score; avoid invented scores. Priority B under strict TinyML scope; reassess toward A2 if mobile/edge scope accepted and concrete project fit verified. A1 requires credible recruitment and positive graduate supervision evidence. Unmet preference: confirmed Fall 2027 funded offer, direct MCU TinyML evidence. Unknown: lab culture, affordability, family compatibility, stipend, departmental DET threshold. GRE preference met; Texas income-tax preference met. Human decision final.

## Coverage checklist and limitations

| Area | Coverage |
|---|---|
| Identity and career profile | Complete except exact age and scholarly identifiers not verified |
| Recent publication investigation | Partial: nine records; selected abstracts/technical sections/artifacts, not nine full texts |
| Research trajectory, platform classification, suggested topics | Complete as qualitative analysis |
| Recruitment and funding | Partial: no intake offer, exact research grant budgets or stipend confirmed |
| Lab students and public outcomes | Partial: roster and selected evidence, no PhD placements |
| Social feedback | Partial: course reviews, limited independent grad feedback; Coursicle inaccessible |
| Work-life balance and mentoring | Partial: key dimensions remain unknown |
| University admission/funding policy | Partial: official DET ambiguity needs confirmation |
| Family cost, schooling, childcare | Not checked in this individual report |
| Private beliefs and age estimation | Not applicable; not investigated/inferred |
| Green flags, risks, questions, alternatives | Complete within public evidence |
| Public privacy and Markdown | Complete; generic applicant placeholders; no private data |
| GitHub publication | Published on the main branch with explicit authorization; existing shortlist unchanged |

All linked sources consulted or identified during 2026-12-05 research. Some full texts and grant records could not be opened; verify with primary sources before relying on quantitative details. No emails sent. Existing shortlist not changed. Recommended human verification: professor's target-intake availability, funding offer, CSE DET policy, and direct voluntary conversations with graduate students.

## December 11, 2026 research update

I rechecked the authors' [AccuMO artifact](https://github.com/JonnyKong/AccuMO) and [Sky-Drive artifact](https://github.com/BillWan-zzzyyy/Sky-Drive). UTA and the faculty site returned access errors from this environment. Earlier affiliation, advising, and admissions findings retain their December 5 verification date. The Sky-Drive author list identifies Meng's UTA affiliation at publication. Current Fall 2027 intake, funding, and lab culture remain unconfirmed.

- **AccuMO and deployment.** The artifact documents Android 12 on a Pixel 5, client-side TFLite models, and offloaded work on an NVIDIA 2080 Ti server. It includes scripts and example data for depth estimation and visual odometry. This is direct evidence of hybrid mobile and edge execution. Per-frame error examples in the README are sample output. Whole-system energy, tail latency, and user-study outcomes were not verified in this review. [MobiCom paper](https://doi.org/10.1145/3570361.3592531) · [Artifact](https://github.com/JonnyKong/AccuMO)
- **Sky-Drive and HCI.** The authors released the code in November 2025. The artifact describes multi-terminal simulation and human input in driving scenarios. Simulation and human-in-the-loop infrastructure are documented. Participant sample size, usability outcomes, and physical robot deployment were not established in this check. [Paper](https://www.sciopen.com/article/10.26599/JICV.2026.9210070) · [Artifact](https://github.com/BillWan-zzzyyy/Sky-Drive)
- **Fit and next question.** Strong technical and outreach fit for mobile/XR and hybrid inference. A proposed Android thesis could compare local fallback with hybrid execution under varying wireless delay, measuring frame deadline misses, energy, and accuracy. An HCI component could measure task success or perceived lag in a defined XR task. Android development and device profiling transfer directly. XR evaluation, networking experiments, and model deployment are useful areas to build. An MCU-first thesis remains an adjacent fit with no verified lab platform. Ask whether a funded Fall 2027 project can center on device-side inference.
- **Coverage.** Artifact and platform checks completed for these projects. Current directory, grant, recruitment, doctoral outcomes, and independent mentoring checks remain partial or unavailable. No deployment was reproduced.
