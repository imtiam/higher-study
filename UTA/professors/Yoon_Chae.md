# Yoon Chae — University of Texas at Arlington

**Verified:** 2026-12-05 | **Target intake:** Fall 2027 | **Program:** CSE PhD (CS/CpE)  
**Contact priority:** B (adjacent fit; important funding and supervision gaps) | **Recruitment:** Open invitation, intake unspecified | **Funding:** Unknown

[University shortlist](../UTA_Professor_Shortlist.md) · [Research protocol](../../instruction/professor_hunt/README.md)

## 1. Executive assessment

Chae is a promising low-power IoT, wireless sensing and edge-systems supervisor, but the available research is primarily communications-centric. A recent collaborative healthcare preprint is concrete evidence of local AI inference, on a Raspberry Pi/NPU rather than an MCU. Neither an established microcontroller TinyML/RTOS research program nor a funded Fall 2027 vacancy was verified. Contact early because the public invitation is active, while prioritizing candidates with more direct MCU/RTOS or model-efficiency research if those topics are non-negotiable.

The earlier shortlist uses A4 as an ordinal list position; this report uses the professor-hunt protocol's A1/A2/B/C categories. The B rating does not imply poor supervision. It reflects adjacent research and unresolved funding and lab culture. No numerical supervisor score is defensible.

## 2. Identity and professional profile

| Field | Verified information |
|---|---|
| Name | Yoon Chae (채윤) |
| Institution | The University of Texas at Arlington, Arlington, Texas, USA |
| Position | Assistant Professor, Department of Computer Science and Engineering |
| Lab | [IoTelligence Lab](https://www.yoonchae.net/about-1) |
| Office / professional email | ERB 426; yoon.chae@uta.edu |
| Supervision | Department student directory explicitly identifies him as a PhD supervisor; committee eligibility for a specific track should be confirmed |
| Appointment | January 2025, per faculty news |
| Education | PhD, George Mason University (2024 per secondary profile); advisor Parth Pathak. MS, University of Minnesota–Twin Cities (2012 per secondary profile); BS, Yonsei University (2009 per secondary profile). Secondary profile additionally reports GMU MS in 2022; confirm against current CV. |
| Academic collaboration | Parth Pathak (GMU), Song Min Kim (KAIST), and Young-Tae Kim (UTA) among documented coauthors/collaborators |
| Career stage | Early-career faculty, based on appointment date; no assumption about working style |
| Publications | [Author bibliography](https://www.yoonchae.net/publication), [DBLP](https://dblp.org/pid/228/5907.html), [Google Scholar](https://scholar.google.com/citations?hl=en&user=9YY6CokAAAAJ), [ORCID](https://orcid.org/0009-0000-7140-1889) (ORCID linked by DBLP) |
| Professional profile | [LinkedIn](https://www.linkedin.com/in/yoon-chae-9191a169) |
| Age / private beliefs | Not investigated; irrelevant to supervisor suitability |

Sources: [UTA faculty directory](https://www.uta.edu/academics/schools-colleges/engineering/academics/departments/cse/faculty-directory), [faculty home](https://www.yoonchae.net/), [PhD student directory](https://cse.uta.edu/phd_student_directory/), [secondary education timeline](https://yuhak.phd/professors/yoon-chae-ut-arlington). Google Scholar was linked by the faculty website but blocked from retrieval; no citation metrics are asserted. Full pre-UTA employment timeline not established.

## 3. Research fit

| Topic | Assessment | Evidence / limits |
|---|---|---|
| Low-power IoT and backscatter | Strong | Hardware prototypes, measured communication performance, ambient Wi-Fi/5G |
| Embedded sensing / wearables | Strong adjacent | Research interests and sensor systems, not necessarily embedded inference |
| Edge AI / on-device inference | Good adjacent | 2026 pose-estimation collaboration uses a local SBC/NPU |
| ML for communications | Strong | WiNB dual-task decoder; tag-side AI not established |
| MCU TinyML | Limited demonstrated evidence | No verified Cortex-M/ESP32-class neural inference deployment |
| RTOS / deterministic scheduling | Limited demonstrated evidence | No verified deadline-aware scheduling, WCET or RTOS-inference paper |
| C/C++ inference runtimes | Unknown | Public WiNB demo is Python; no verified C++ embedded inference runtime |
| Quantization / pruning | Unknown | Model-cost tradeoffs exist; no verified low-bit MCU benchmark |
| Mobile / Android AI | Adjacent | Mobile networking and wearable sensing; Android inference not established |
| Hardware/software co-design | Strong adjacent | RF, passive beamforming, tag logic and signal processing |
| Edge server/cloud | Possible | ML receiver/infrastructure execution differs from batteryless tag inference |

**Trajectory:** Wireless protocol and RF hardware work (2018–2024) → advanced backscatter hardware and ML decoding (2026) → collaborative local pose inference (November 2026). This is not sufficient to infer a pivot of the entire lab toward TinyML. The central distinction is where computation executes: a low-power tag is not necessarily a low-power neural network.

## 4. Recent and foundational paper review

Three-year window: December 2023–December 2026. Four clearly relevant works in that period were identified on the faculty home page; two older foundational works are included for context. Review depth is stated explicitly. No unverified numerical results are invented.

| Paper / date / venue | Problem and approach | Platform / data | Reported results and limits | Code/data and reading depth |
|---|---|---|---|---|
| [An Edge-AI Pose-Estimation Platform for Real-Time Posture and Posture-Transition Monitoring: A Feasibility Study for Pre-Emptive Fall-Risk Alerting in Elderly and Dementia Care](https://doi.org/10.64898/2026.11.04.26362534), Nov 4, 2026, medRxiv (preprint) | Pose estimation with 17 body keypoints and posture-transition alert logic for local monitoring | Raspberry Pi 5, Hailo-8L NPU, YOLOv8-Pose; feasibility testing, no independently verified participant count | 30 FPS reported; cited power ranges are 2–8 W for NPU and 3–7 W for Pi, not independently verified whole-system measurements. No saved video; larger independent clinical studies needed. Not MCU TinyML; no clinical efficacy established. | [Indexed full-text excerpts](https://www.medrxiv.org/content/10.64898/2026.11.04.26362534v1.full) and abstract snippets; direct page access blocked, not full-text review. Code/data availability, RAM and end-to-end latency distribution unverified. |
| [Wideband Low-complexity High-speed 5G NR Backscatter (WiNB)](https://doi.org/10.1145/3745756.3809221), June 2026, ACM MobiSys | Backscatter using cellular signals, low-complexity tag plus learning-assisted joint channel/bit decoding | 5G NR backscatter RF hardware, synthetic training samples and measured IQ examples; model execution at receiver/demo host, not tag MCU | Conference abstract reports 71 Mbps and BER approximately 10^-4. No verified MCU RAM, neural energy/inference or latency. Public demo is not necessarily the exact paper architecture. | [Official program](https://www.sigmobile.org/mobisys/2026/program/), [artifact](https://github.com/Wireless-IoT-Sensing-Lab/Wideband-5G-NR-Backscatter). Abstract and repository README reviewed; demo offers CPU/CUDA/MPS training, residual shared backbone retaining earlier transformer class name. Not a full paper reading or independent reproduction. |
| [B³: Bistatic Backscatter Beamforming for mmWave IoTs](https://github.com/Wireless-IoT-Sensing-Lab/B3-Bistatic-Beamforming-mmWave-Backscatter), May 2026, ACM SenSys | Separate transmit/receive beamforming and passive reflection for robust mmWave connectivity | Custom RF front end, tag design, antenna simulation and beamforming tests; no ML dataset established | Artifact reports up to 40 MHz beam switching, a hardware switching rate not ML inference latency; paper-level range/energy results unverified | [Conference program](https://sensys.acm.org/2026/main_program.html), [artifact](https://github.com/Wireless-IoT-Sensing-Lab/B3-Bistatic-Beamforming-mmWave-Backscatter). Program and design README reviewed, full paper not verified. Hardware documentation, manufacturing files and BOM available. |
| [mmComb: High-speed mmWave Commodity WiFi Backscatter](https://www.usenix.org/conference/nsdi24/presentation/chae), Apr 2024, USENIX NSDI | Use existing Wi-Fi beamforming frames and suppress self-interference using receiver beamforming | 60 GHz commodity Wi-Fi (802.11ad/ay), physical tag and indoor wireless tests | Abstract reports up to 55 Mbps, 87.3 µW tag consumption and BER below 10^-3 at ranges up to 5.5 m. Communication-power metric, not neural inference energy. | Publisher abstract and bibliographic record reviewed. Open full paper linked there but not comprehensively reviewed. Code availability unverified. |
| [mmSV: mmWave Vehicular Networking using Street View Imagery in Urban Environments](https://kamari.github.io/projects/1_project/), Oct 2023, ACM MobiCom (outside window) | Extract materials from street images, reconstruct reflectivity, predict useful beams through ray tracing | Public street imagery and vehicle-link/road environments; exact compute location and model footprint not verified | Author project describes real-time beam selection; precise accuracy, RAM, energy and latency numbers not independently verified. | [Conference listing](https://www.sigmobile.org/mobicom/2023/accepted.html) and author project reviewed; full paper and artifact not checked. |
| [OmniScatter: Extreme Sensitivity mmWave Backscattering Using Commodity FMCW Radar](https://pure.kaist.ac.kr/en/publications/omniscatter-extreme-sensitivity-mmwave-backscattering-using-commo/), June 2022, ACM MobiSys (outside window) | Detect very weak reflected signals with commodity FMCW radar | Radar and physical backscatter devices; not a demonstrated MCU ML deployment | Faculty and collaborator list MobiSys best-paper recognition; numeric RF results not independently verified. | [Collaborator bibliography](https://sites.google.com/view/smilelab/publications), bibliographic/abstract-level review; full paper and code not checked. |

Interpretation: NSDI/MobiSys/MobiCom/SenSys are relevant systems venues. WiNB and B³ have reproducibility materials, but code was not executed and hardware not independently reproduced. A GetMobile OmniScatter derivative is listed by collaborators; year discrepancies between public pages were not resolved, so it is not counted as a distinct validated research contribution.

## 5. Lab, students and mentoring

The lab page and UTA directory jointly establish active doctoral supervision. Public lab roster (not necessarily exhaustive):
- Naeeb Ridwan (Naeeb Muhammed Ridwan in the department directory), PhD student since Fall 2025.
- Undergraduate interns include Ivan Ko (Fall 2025), Tahmid Hossain (Spring 2026), Samiya Akter Noor and Aashreeya Karmacharya (Fall 2026); lab news also documents Angelina Abuhilal's Fall 2025 start.
- Lab reports Ivan and Angelina selected for UR2PhD (September 2025) and CSE REU (February 2026); April 2026 poster/demo participation and a scholarship for Ivan. These are encouraging undergraduate-development signals, not proof of graduate work-life balance.
- Coauthorship with established GMU and KAIST researchers and the 2026 UTA healthcare team is public evidence of collaboration. Exact student ownership and individual contribution are not inferred from author order.
- No verified completed UTA PhD under this supervisor, alumni placement record, time-to-degree, internship sponsorship, graduate retention, attrition or student authorship policy. New lab age may explain a limited alumni record; no negative inference.

Sources: [Lab roster](https://www.yoonchae.net/about-1), [lab news](https://www.yoonchae.net/news), [department student directory](https://cse.uta.edu/phd_student_directory/). Student contact details omitted; willing students may be approached through public professional channels. No messages sent.

## 6. Recruitment, funding and admission

| Item | Status | Evidence |
|---|---|---|
| General PhD recruitment | Open invitation | Faculty site requests CV and transcripts, checked Dec 5, 2026 |
| Fall 2027 openings | Unconfirmed | No explicit intake-specific public notice identified |
| Earlier recruitment | Historical | [Fall 2025 forum announcement](https://www.1point3acres.com/bbs/forum.php?mod=viewthread&tid=1094819) is not a current vacancy |
| Funded position | Unknown | No explicit Fall 2027 funded RA/TA offer |
| Active grants | Unknown | Name-specific web/NSF searches did not establish a grant; [secondary index](https://yuhak.phd/professors/yoon-chae-ut-arlington) reports no matched active NSF/NIH PI award as of Nov 24, 2026. Internal/startup/co-PI funding may not be indexed. |
| Grant title, sponsor, amount, period | Unknown | No verified award attributable to Chae |
| Stipend / annual amount | Unknown | No verified CSE/Chae-specific amount; do not substitute another department's stipend |
| Tuition | General institutional policy only | [Graduate School FAQ](https://www.uta.edu/academics/schools-colleges/gradschool/faqs) describes 100% tuition and mandatory-fee support up to qualifying credit limits for eligible doctoral GTA/GRA appointments |
| Summer support, insurance, renewal, guarantee | Unknown | Request written offer covering 12 months, funding duration, renewal criteria, health premiums and fees |
| GRE | Not required | [CSE PhD page](https://www.uta.edu/academics/schools-colleges/engineering/academics/departments/cse/phd) and [CS PhD catalog](https://catalog.uta.edu/engineering/computer/graduate/computer-science-phd/) |
| DET | Accepted in graduate application process; confirm CSE-specific threshold | [Graduate admissions](https://www.uta.edu/admissions/apply/international-graduate) states university minimum 100. CSE page application steps list DET but requirements section only names TOEFL 90/speaking 23 or IELTS 7.5/speaking 7.0. Confirm written departmental interpretation before applying. |
| GTA English eligibility | DET alone does not satisfy GTA English requirement | [Graduate admissions catalog](https://uta-public.courseleaf.com/academicregulations/admissions/graduate/); confirm alternative approved pathway, if any |
| Application timing | Department's recurring dates; verify Fall 2027 cycle | Financial-aid review may start Jan 15; full consideration Mar 15; response by Apr 15. Apply early, not merely by March deadline. |
| Degree duration | Department says typically 4–5 years | Not supervisor-specific evidence |

Sources: [CSE admissions](https://www.uta.edu/academics/schools-colleges/engineering/academics/departments/cse/phd), [UTA funding](https://www.uta.edu/academics/schools-colleges/gradschool/funding/internal), [financial aid catalog](https://catalog.uta.edu/academicregulations/financialaid/). For written clarification: CSEGradAdvising@uta.edu.

Generic living-cost preference: Texas has no individual state income tax; federal tax and other costs still apply. Arlington housing, food, transportation, childcare, schools and insurance must be evaluated against an actual net funding offer. No detailed current budget or childcare availability verified in this professor-specific report. Do not claim affordability from state tax alone.

## 7. Supervision, work-life balance and social feedback

| Dimension | Status | Evidence / action |
|---|---|---|
| Active doctoral supervision | Confirmed | UTA student directory and public lab roster |
| Research mentoring/undergraduate opportunities | Reported | Lab announcements about UR2PhD, REU, scholarship and posters |
| Teaching recognition | Reported | Faculty news reports May 2026 Student Affairs recognition and November 2026 pre-tenure teaching award; independent award announcement not located |
| Typical weekly hours / attendance | Unknown | Ask students about ordinary weeks and submission weeks separately |
| Evenings, weekends and deadline peaks | Unknown | Ask whether availability is mandatory |
| Meetings, feedback frequency, communication | Unknown | Ask about recurring one-to-ones and feedback turnaround |
| Remote/flexible schedule | Unknown | Ask what requires RF lab presence |
| Vacation, leave and family emergencies | Unknown | Ask for actual practice and written policy |
| Respectful treatment and accommodations | Unknown | No reliable graduate-specific testimony; ask about fair and consistent accommodation |
| Micromanagement or autonomy | Unknown | Ask who chooses projects and how disagreements are resolved |
| Funding pressure and continuity | Unknown | Obtain written funding contingencies |
| Authorship and publication expectations | Unknown | Ask about contribution policy, submission targets and graduation requirements |
| Time-to-degree, retention and career support | Unknown | No verified doctoral alumni outcomes |

### Public feedback (checked Dec 5, 2026)

- [Rate My Professors](https://www.ratemyprofessors.com/professor/3083820): displayed 1.7/5 overall, 4.3/5 difficulty and 0% would take again, based on stated three ratings. Distribution on retrieved page appeared inconsistent with displayed count; sample is very small and mutable. At least one review dated July 1, 2026 (CSE 4344). Comments express dissatisfaction with assessment clarity and course difficulty. Anonymous classroom opinions, not corroborated allegations or PhD supervision evidence.
- [Coursicle](https://www.coursicle.com/uta/professors/Yoon+Chae/): retrieved older profile displayed three reviews (two excerpts with relative ages 7 and 8 months); a newer search result says four. CSE 4344 comments concern grading transparency and access to course explanations. Counts differ by crawl date; overlap with RMP cannot be ruled out. Classroom opinions only.
- Positive counter-evidence: faculty-reported 2026 teaching recognition and public undergraduate research opportunities. These concern different contexts and do not invalidate student perceptions or establish a favorable doctoral lab culture.
- Reddit / independent graduate forums: name-specific search did not surface attributable independent doctoral-supervision testimony. Historical 2025 recruitment forum notice is not student feedback.
- LinkedIn: public professional profile located; no independently verified student supervision testimonial. No private content or messages accessed.

## 8. Green flags, caution flags and evidence gaps

**Green flags:** explicit prospective-student invitation (first-party); active supervision independently listed by department; real hardware prototypes and public artifacts (author/publisher); cross-institution research collaborations; reported undergraduate development opportunities.

**Caution flags:** classroom assessment concerns from a tiny, potentially overlapping anonymous sample (weak evidence for supervision); unknown long-term funding (not evidence of unfunded status); limited graduate alumni record (new faculty appointment is a plausible explanation); mismatch between desired MCU/RTOS research and demonstrated wireless focus. No substantiated misconduct or graduate workload red flag established. Do not classify the professor as toxic, workaholic or family-friendly from these data.

## 9. Potential thesis directions and preparation

These are proposed extensions, not advertised projects:
1. **MCU-based adaptive sensing and TinyML:** run compact classifiers on a Cortex-M-class device, transmit only relevant events over low-power IoT links. Measure flash/SRAM, energy per decision, worst-case latency and reliability.
2. **Energy-aware wireless inference partitioning:** compare local sensor inference, gateway inference and backscatter-based data transmission; optimize energy, accuracy, throughput and deadline compliance.
3. **RTOS-aware wearable sensing:** schedule inference and radio tasks under FreeRTOS/Zephyr with quantified deadline misses, jitter, energy and buffering overhead.
4. **Embedded ML for backscatter decoding:** compress WiNB receiver model, test CPU/MCU/DSP deployment if bandwidth permits; compare to analytical baselines under controlled SNR. Receiver deployment is distinct from passive-tag deployment.
5. **Efficient privacy-preserving pose monitoring:** extend the Pi/NPU collaboration to lighter sensing or compact inference; compare accuracy and false alarms against compute cost. No promise of clinical utility.

Skills to develop: RF fundamentals, SDR and IQ data, signal processing, OFDM/5G/mmWave, Python/PyTorch, quantized inference, embedded profiling, reproducible benchmarking and experimental design. For outreach, review WiNB artifact and the pose preprint first; propose a small embedded experiment with explicit metrics rather than a generic AI topic.

## 10. Questions and outreach

**Professor:** Are you taking new PhD students for Fall 2027? Is there a funded RA available, for how many years, at what gross stipend, with what tuition/fees/insurance coverage and summer support? Can thesis research center on MCU-level inference and RTOS constraints rather than exclusively RF communications? What is the funding backup if a project ends? What are your usual meeting, publication, lab presence, authorship and graduation expectations? Can students pursue internships and schedule flexibility around emergencies?

**Willing current/former doctoral students:** What is a normal week versus a deadline week? Is evening/weekend work expected? How predictable are meetings and feedback? Can students take leave or handle emergencies without penalties? How much independence is allowed? Is funding renewed reliably? How are disagreements and authorship handled? What would you want to know before joining? Ask privately and voluntarily; do not publish individual responses.

Generic draft (not sent):

> Subject: Prospective Fall 2027 PhD applicant — resource-constrained edge AI and IoT
>
> Dear Dr. Chae,
>
> I am interested in pursuing a PhD in CSE at UTA in Fall 2027. Your WiNB work and recent collaborative edge-AI pose-monitoring study particularly interest me because they connect sensing, efficient computation and wireless systems.
>
> I would like to explore resource-constrained on-device inference, including energy-aware sensing and RTOS-aware scheduling for embedded IoT devices. Would such a direction fit your lab's research plans? Are you considering new PhD students for Fall 2027, and do you anticipate funded research assistantships?
>
> I would be glad to share my CV and transcripts through your preferred application channel.
>
> Thank you for your time.
>
> Best regards,  
> [Applicant]

The professor explicitly requests CV and transcripts; send privately, never commit applicant documents to GitHub.

## 11. Alternatives and preference tradeoffs

See [existing UTA shortlist](../UTA_Professor_Shortlist.md) rather than duplicating it. These are comparison leads, not newly confirmed openings.

| Alternative | Why consider | Unmet preference / consequence | Next step |
|---|---|---|---|
| [Habeeb Olufowobi](https://dipupo.github.io/) | Embedded/real-time systems and CPS security may be better for RTOS-focused work | TinyML-centric thesis and funded Fall 2027 opening unconfirmed; may emphasize security instead | Confirm current projects and MCU inference fit |
| [Miao Yin](https://noodle-lab.github.io/) | Efficient models and compression align with inference optimization | MCU/RTOS deployment and funding unconfirmed; may work at larger compute scale | Request platform-level examples and available RA projects |
| [Jiayi Meng](https://ranger.uta.edu/~jmeng/) | Mobile and edge-assisted immersive systems; stronger mobile/network-system alternative | MCU focus not established; mobile/edge-server architecture differs from TinyML | Ask for local mobile inference and resource constraints |
| [Muhammad Rashed](https://mrhrashed.github.io/) | Hardware/software co-design and accelerators | Could prioritize architecture over RTOS/runtime; Fall 2027 funding unconfirmed | Ask about low-power embedded accelerator projects |
| Chae + possible co-supervision with Young-Tae Kim | Existing pose-estimation coauthorship motivates healthcare edge sensing | Joint supervision, program rules, funding and MCU scope unconfirmed | Ask whether collaboration is open to PhD students |

Technical shortlist comparisons are based on the existing shortlist and Meng's public profile; full alternative-professor audits are outside this report. No preference is silently waived.

## 12. Conclusion and scoring

Suggested decision weights from protocol: work-life balance 30%, technical fit 25%, funding stability 20%, mentoring 15%, outcomes 10%. Research fit is qualitatively adjacent-to-good; evidence is insufficient to score the other four factors. No composite is calculated.

**Contact priority B:** initiate an exploratory email now because of the explicit invitation and early financial review. Do not treat an invitation as an offer. Promote only after confirmation of a relevant thesis direction, stable funded package and independently corroborated graduate supervision practices. An RA is particularly important if relying on DET alone for admission. Human decision remains final.

## 13. Source register

All public source retrieval/checks on December 5, 2026. Publication/announcement dates are identified above where visible; dynamic pages are undated unless noted.

- Faculty and lab: [home](https://www.yoonchae.net/), [research](https://www.yoonchae.net/research-1), [publications](https://www.yoonchae.net/publication), [lab](https://www.yoonchae.net/about-1), [news](https://www.yoonchae.net/news), [UTA directory](https://www.uta.edu/academics/schools-colleges/engineering/academics/departments/cse/faculty-directory), [student directory](https://cse.uta.edu/phd_student_directory/).
- Bibliography: [DBLP](https://dblp.org/pid/228/5907.html), [Google Scholar](https://scholar.google.com/citations?hl=en&user=9YY6CokAAAAJ) (blocked), [ORCID-linked record](https://dblp1.uni-trier.de/rec/conf/sensys/LinCJP26.html), [secondary profile](https://yuhak.phd/professors/yoon-chae-ut-arlington).
- Publications and artifacts: direct links in Section 4.
- Admissions and funding: direct links in Section 6.
- Reviews and professional profile: direct links in Sections 2 and 7.
- Grant lookup starting point: [NSF award search](https://www.nsf.gov/awardsearch/) (name-specific indexed web searches returned no attributable award; exhaustive agency database audit not performed).
- Existing repository guidance and shortlist: links at top.

## 14. Coverage checklist / limitations

| Requirement | Coverage |
|---|---|
| Identity, affiliation, email, lab, current supervision | Complete |
| Academic timeline / professional identifiers | Partial — exact career history and direct Scholar access missing |
| Recent papers and research direction | Partial — six works, four within window; abstracts, excerpts and artifacts reviewed, not full texts; some metrics and datasets unavailable |
| Recruitment classification and target intake | Complete — invitation verified; intake remains unknown |
| Grants, stipend, benefits, funding | Partial — institutional tuition policy verified, lab-level details not established |
| Lab students, mentoring, alumni, retention | Partial — roster and activities found; doctoral outcomes unknown |
| Social feedback | Partial — classroom sources checked; no independent graduate feedback found |
| Work-life balance and flexibility | Partial — individual dimensions explicitly marked unknown |
| Green/caution flags, outreach and thesis suggestions | Complete |
| Alternatives and admissions constraints | Partial — leads identified, not fully audited; DET departmental ambiguity flagged |
| Detailed housing, tax, schools and childcare | Partial — state tax context only; local costs and availability not checked |
| Private religion and age | Not applicable |
| Private interviews / outreach | Not checked — not authorized or performed |
| Artifact execution / reproduction | Not checked |

Assumptions: Fall 2027, CS/CpE route, generic preference for fully funded embedded/edge research, family-compatible working conditions and low cost. No individualized applicant assessment or private information included. Deviations: full-paper audit and exhaustive grant/cost verification remain incomplete; direct access to medRxiv and Scholar was limited, and some live conference pages blocked retrieval. Absence of a source is not evidence of absence. Verify intake, full funding, GTA eligibility, lab culture and thesis fit directly before accepting an offer.

## December 11, 2026 research update

I rechecked two author-published 2026 artifacts. The faculty homepage, UTA directory, and publisher routes were blocked from this environment. The standing invitation documented on December 5 remains an earlier observation. Fall 2027 recruitment, RA support, and current doctoral advising availability remain unconfirmed.

- **WiNB and execution placement.** The MobiSys 2026 implementation documents a low-complexity backscatter tag and a learning-assisted receiver pipeline for joint channel estimation and tag-bit detection. The public demo includes a synthetic experiment and three measured USRP IQ captures. The README distinguishes these demo measurements from a calibrated detector model. It provides no verified tag-side neural inference, MCU memory figures, or wearable user evaluation. [Paper](https://doi.org/10.1145/3745756.3809221) · [Artifact](https://github.com/Wireless-IoT-Sensing-Lab/Wideband-5G-NR-Backscatter)
- **B³ and hardware evidence.** The SenSys 2026 artifact includes hardware design and experimental material for a passive mmWave tag. It reports switching rates up to 40 MHz. This describes RF switching. AI inference latency, wearable energy, and human evaluation remain open. The earlier profile separately documents a collaborative November 2026 pose-monitoring preprint on a Raspberry Pi and NPU, which could not be rechecked here. [B³ artifact](https://github.com/Wireless-IoT-Sensing-Lab/B3-Bistatic-Beamforming-mmWave-Backscatter) · [Pose-monitoring preprint](https://doi.org/10.64898/2026.11.04.26362534)
- **Fit and next question.** Strong fit for low-power sensing systems and adjacent fit for MCU TinyML. A proposed wearable project could compare local classification, feature transmission, and receiver-side inference on the same motion task, measuring energy per correct event, false detections, and tail latency. Wearable sensor integration and embedded profiling transfer directly. RF fundamentals, signal processing, and quantized model deployment are useful preparation. If the project becomes an interactive wearable, confirm the target users, interaction task, and evaluation plan. Ask whether a funded Fall 2027 project could support this device-side direction.
- **Coverage.** Artifact and deployment-location checks completed for these projects. Grant scope, intake, current lab roster, independent mentoring feedback, and program rules remain partial or unavailable. No hardware was reproduced.
