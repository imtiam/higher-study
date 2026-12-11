# Miao Yin — University of Texas at Arlington

**Verification date:** December 6, 2026 | **Target intake:** Fall 2027  
**Priority:** A2 conditional for mobile/edge AI; B for strict MCU/RTOS TinyML.  
**Recruitment:** Unconfirmed. **Funding:** Strong funding signals only, not a confirmed funded opening.  
[UTA professor shortlist](../UTA_Professor_Shortlist.md) | [Research protocol](../../instruction/professor_hunt/README.md)

## 1. Identity and professional profile

- Assistant Professor, Computer Science and Engineering, UT Arlington, since August 2023; PI of Noodle Lab. Current faculty directory and ORCID agree. Public student supervision is documented; formal eligibility for a particular degree track should be confirmed.
- Professional email: miao.yin@uta.edu; office ERB 556B. Lab: https://noodle-lab.github.io/
- PhD, Rutgers University (September 2019–June 2023, self-reported ORCID). Earlier degree details not independently verified. Research experience at Google/YouTube, AWS AI Labs and Samsung Research America is reported by professional profiles; exact dates and roles not verified.
- Early-career faculty member; exact age not verified and not estimated. No investigation of private beliefs.
- [Faculty directory](https://www.uta.edu/academics/schools-colleges/engineering/academics/departments/cse/faculty-directory?byType=STI), [PI profile](https://noodle-lab.github.io/miaoyin), [ORCID](https://orcid.org/0000-0002-5554-5417), [CAHSI profile](https://cahsi.utep.edu/expert/miao-yin/), [LinkedIn](https://www.linkedin.com/in/miao-yin-55ab64170). Google Scholar is linked from the [team page](https://noodle-lab.github.io/team/) and ORCID; citation metrics not independently checked.

## 2. Research fit

| Area | Evidence-based assessment |
|---|---|
| Mobile/SoC inference | Strong: FlashMem, SmartMem, ECP-ViT provide actual mobile execution evidence. |
| Model compression and memory efficiency | Strong: tensor factorization, pruning, adaptive memory and GPU memory optimization. |
| AI hardware/software co-design | Strong: mobile memory/layout work and scientific compression hardware research. |
| MCU TinyML | Unverified direct fit; mobile GPU evidence is not Cortex-M deployment. |
| RTOS/deadline-aware inference | Unverified; real-time throughput does not establish hard real-time guarantees. |
| Low-power inference | Plausible extension; MCU energy measurements not verified. |
| C/C++ runtime and Android | Technically adjacent to mobile execution and memory layout; actual language/Android support for specific projects not verified. |
| Edge server/cloud/HPC | Strong but distinct from embedded execution; current CAREER project primarily scientific HPC. |

The [research page](https://noodle-lab.github.io/research/) and publication history demonstrate a trajectory from structured neural compression to mobile GPU system optimization, then spatial AI, physical AI and scientific computing. Several mobile papers are collaborations, so confirm whether the PI has an independent mobile research opening. Lab reports dedicated servers and access to a departmental H100 cluster; this is infrastructure, not proof of MCU facilities.

## 3. Recent and relevant papers

Evidence level: publisher abstracts, preprint abstracts and lab bibliographic records; not a full-text audit. Numerical results are authors' reported comparisons, not independent replication. Exact hardware SKU, energy measurements, code licenses and datasets are marked unknown when not verified rather than inferred. All records checked December 6, 2026. No 2027 venue listing is treated as already published.

| Paper / venue | Problem and method | Platform / benchmark | Reported result and limitation |
|---|---|---|---|
| [FlashMem: Supporting Modern DNN Workloads on Mobile with GPU Memory Hierarchy Optimizations](https://doi.org/10.1145/3779212.3790164), ASPLOS 2026; [preprint Feb 2026](https://arxiv.org/abs/2602.15379) | DNN memory pressure; optimize GPU memory hierarchy | Mobile GPUs; 11 models, exact datasets/SKUs not verified | 2–8.4× memory reduction and 1.7–75× speedup across comparisons; not MCU or hard real-time evidence. Energy and code unknown. |
| [Real-time Core-Periphery Guided ViT with Smart Data Layout Selection on Mobile Devices](https://papers.nips.cc/paper/2024/hash/adb77ecc8ba1c2d3135c86a46b8f2496-Abstract-Conference.html), NeurIPS 2024 | Co-optimize ViT structure and layout | Mobile GPU; STL-10, CIFAR100, TinyImageNet, ImageNet | 4.6–26.9× speedup; worst-case latency, energy and code not verified. |
| [SmartMem: Layout Transformation Elimination and Adaptation for Efficient DNN Execution on Mobile](https://arxiv.org/abs/2404.13528), ASPLOS 2024, DOI 10.1145/3620666.3651384 | Reduce unnecessary layout conversions | Mobile devices; 18 CNN/transformer/LLM models | Outperforms five compared frameworks according to abstract; precise speedups, datasets, energy and code not checked. |
| [AdaRing: Towards Ultra-Light Vision-Language Adaptation via Cross-Layer Tensor Ring Decomposition](https://arxiv.org/abs/2508.11870), Aug 2025 preprint; lab lists WACV Jan 2027 | Factorized cross-layer adapters for VLM tuning | VLM benchmarks; hardware and dataset names not verified | Parameter-efficient adaptation claimed; no verified MCU deployment, numeric metrics or code. Future venue listing is lab-reported. |
| [AdaCM2: On Understanding Extremely Long-Term Video with Adaptive Cross-Modality Memory Reduction](https://doi.org/10.1109/CVPR52734.2025.00798), CVPR 2025 Highlight | Reduce memory in video-language processing using adaptive multimodal alignment | Long-video VLM; hardware and datasets not verified | Memory-reduction approach; numerical memory/latency, energy and code not verified. No MCU evidence. |
| [GaussianSpa: An Optimizing-Sparsifying Simplification Framework for Compact and High-Quality 3D Gaussian Splatting](https://huggingface.co/papers/2411.06019), CVPR 2025; preprint Nov 2024 | Alternate optimization and sparsification of scene representation | 3D novel-view synthesis; hardware/datasets unknown | Compact representation while preserving visual quality reported; exact resource metrics and code not verified. |
| [Turbo4DGen: Ultra-Fast Acceleration for 4D Generation](https://proceedings.mlr.press/v306/man26a.html), ICML July 2026 | Accelerate dynamic 3D generation | ObjaverseDy and Consistent4D; exact device not verified | Reported average 9.7× speedup without quality loss; not proof of on-device execution. Energy/code not checked. |
| [NeurLZ: An Online Neural Learning-based Method to Enhance Scientific Lossy Compression](https://scholars.uky.edu/en/publications/neurlz-an-online-neural-learning-based-method-to-enhance-scientif/), ICS 2025; [related preprint](https://arxiv.org/abs/2409.05785) | Neural correction of scientific lossy compression | HPC scientific data; precise hardware/datasets not verified | Neural enhancement of lossy compression; exact ratio, overhead, code and energy unknown. Not MCU TinyML. |

[Complete lab bibliography](https://noodle-lab.github.io/publications/) also lists LeSTD (ICLR 2026), EAServe (PACT 2026), MatrixSplat and CC-GS (NeurIPS 2026), and FLARE (ASP-DAC 2027 listing). These show an evolving focus on scalable AI systems; their full technical results were not audited. Reproduce FlashMem or SmartMem first, inspect hardware baselines and code availability before proposing extensions.

## 4. Recruitment and funding

No explicit Fall 2027 recruitment notice or funded opening was located in the reviewed public pages. Existing students and new awards make outreach worthwhile, but do not establish intake capacity.

| Date | Award/signal | Amount | Relevance / caveat |
|---|---|---:|---|
| May 22, 2026 | NSF CAREER, algorithm-hardware cross-layer scientific compression | $595,928 | UTA official announcement; exact award ID, start/end date and available RA allocation not independently verified. Scientific HPC rather than guaranteed embedded project. |
| Nov 2026 | Amazon Research Award | Unknown | Lab announcement; topic, duration and student allocations unknown. |
| Sep 2025 | NVIDIA Academic Research Award | Unknown | Lab announcement; cash vs equipment and conditions unknown. |
| Jun 2025 | UTA interdisciplinary chemical analysis research | $20,000 | Lab-reported; duration unknown. |
| Apr 2024 | College of Engineering support for mobile intelligence | $70,000 | Lab-reported; particularly relevant to mobile work; remaining funds unknown. |
| Sep 2023 | UT System Rising STARs | $100,000 | Lab-reported; not an individual RA commitment. |
| Dec 2023 / Jan 2024 | Azure credits / TACC allocation | $20,000 credits / 24,000 SUs | Computing resources, not salary. |

Sources: [UTA CAREER announcement](https://www.uta.edu/news/news-releases/2026/05/22/professor-wins-nsf-career-award-for-ai-research), [PI announcement](https://www.linkedin.com/posts/miao-yin-55ab64170_i-am-honored-and-excited-to-share-that-i-activity-7458638891063984128-mJo9), [lab news](https://noodle-lab.github.io/). A third-party aggregator failed to list an active grant; the official university announcement is stronger evidence of the award, while its current disbursement and duration remain unverified.

### Admissions and affordability

- [CSE doctoral admissions](https://www.uta.edu/academics/schools-colleges/engineering/academics/departments/cse/phd): GRE not required, Duolingo accepted. [International admissions](https://www.uta.edu/admissions/apply/international-graduate) lists DET 100 for programs using TOEFL iBT 79; confirm CSE-specific threshold and Fall 2027 rules.
- [Graduate admissions catalog](https://uta-public.courseleaf.com/academicregulations/admissions/graduate/): DET cannot substitute for the TA English requirement. Confirm TOEFL/IELTS speaking requirements or other authorized route. RA eligibility is distinct.
- [Graduate school FAQ](https://www.uta.edu/academics/schools-colleges/gradschool/faqs) describes tuition support for qualifying doctoral assistants; [financial aid catalog](https://catalog.uta.edu/academicregulations/financialaid/) describes resident tuition rates for qualifying 20-hour assistants. Neither establishes the individual offer.
- CSE/Noodle Lab stipend, full tuition and fee coverage, health insurance, summer support, appointment duration, renewal, funding interruption contingency and net monthly budget all unknown. Do not borrow stipend figures from unrelated departments.
- [Texas government](https://www.texas.gov/business-taxes/taxes) confirms no state personal income tax; federal tax may apply. Local living costs, schooling and childcare affordability need separate university-level verification.

## 5. Lab and students

[Official team roster](https://noodle-lab.github.io/team/) lists six UTA PhD students: Wenqi Jia (2023), Yangming Zhang (2024), Ying Huang (2024), Yuanbin Man (2024), Jian Xu (2024, co-advised with Yuede Ji), and Siyi Wu (2025, co-advised with Ming Li); also Zhewen Hu, listed as a TAMU PhD student. The roster is a snapshot, not an exhaustive enrollment or alumni record. [UTA PhD directory](https://cse.uta.edu/phd_student_directory/) corroborates supervision.

- May 2026 lab news reports internships for Yuanbin Man at Orbifold AI and Wenqi Jia at Argonne National Laboratory. This is positive evidence that at least two students undertook internships, not a guarantee of permission for everyone.
- May 2025 lab reports Wenqi's ICS travel grant; April 2025 lab reports AdaCM2 highlight. Student-led publications indicate opportunities for scholarly contribution, not proof of equitable authorship or mentoring quality.
- CAHSI profile reports REU mentoring and participation in broadening access to computing. Evidence of professional service, not direct proof of accommodation policies.
- No verified completed PhD cohort, former student outcomes, graduation time, attrition, placement rate or alumni list located. Lab began in 2023; lack of graduation data cannot establish poor outcomes.

## 6. Supervision and work-life evidence

| Factor | Status | Evidence / interpretation |
|---|---|---|
| Existing PhD supervision | Confirmed | Public lab roster and UTA directory |
| Collaboration / co-advising | Confirmed | Team roster |
| Student internships | Reported | Lab announcement May 2026; policy unknown |
| Conference travel | Reported | Student travel grant announcement May 2025 |
| Typical total weekly hours | Unknown | No reliable direct evidence; assistantship appointment hours do not measure total PhD workload |
| Evening/weekend expectations | Unknown | No evidence |
| Deadline crunch / attendance | Unknown | No evidence |
| Flexible or remote hours | Unknown | No evidence |
| Vacation, sick leave, family emergencies | Unknown | No lab-specific evidence |
| Accommodations and respectful communication | Unknown | Public outreach is not a substitute for firsthand feedback |
| Meeting frequency, feedback, micromanagement | Unknown | No direct evidence |
| Student ownership, authorship, publication targets | Unknown | Coauthorship visible; rules not established |
| Funding pressure, renewal, graduation milestones | Unknown | Ask about written expectations and support |
| Retention, time-to-degree, career placements | Unknown | No longitudinal evidence located |

## 7. Public social feedback

- [Coursicle](https://www.coursicle.com/uta/professors/Miao+Yin/): course listing accessible, including Spring 2027; no substantive graduate mentoring reviews visible (usable sample n=0).
- Rate My Professors and Reddit: targeted web searches did not surface reliable identity-matched student accounts (usable sample n=0; not proof none exist). Do not confuse another UTA professor named Miao with this subject.
- [LinkedIn](https://www.linkedin.com/in/miao-yin-55ab64170) and lab posts: positive professional reports about awards and student publications; self-selected publicity, not independent student testimony.
- Independent graduate forums, private conversations and former-student testimony: not verified. No negative claim is substantiated. Classroom feedback, even if later found, cannot establish PhD supervision quality.

## 8. Green flags, risks and unknowns

**Green flags:** recent competitive NSF award backed by university; demonstrable mobile AI systems papers; publicly documented student internships and co-advising; student research outputs; no GRE and DET admission route.

**Risks / open issues:** grant focus may steer new students toward HPC rather than embedded AI; no verified MCU/RTOS deployment record in reviewed papers; no confirmed Fall 2027 position or full funding package; unknown workload and mentoring expectations; limited observed graduation history; DET-only applicants face TA eligibility constraint. These are fit and evidence gaps, not accusations or proof of misconduct.

## 9. Suggested thesis topics and preparation

1. Mobile GPU inference under memory and latency budgets: build on FlashMem/SmartMem; profile end-to-end latency, peak memory, thermal behavior, energy and accuracy.
2. Compiler/runtime layout optimization for heterogeneous mobile SoCs: C/C++ operators, CPU/GPU/NPU scheduling and benchmark harness. Confirm supported hardware.
3. Transfer structured compression to Cortex-M-class MCUs: tensor factorization plus int8 quantization, static allocation, CMSIS-NN/TFLite Micro, measured flash/SRAM and energy. Proposed extension, not established lab topic.
4. RTOS-aware inference scheduling: measure jitter, worst-case latency, missed deadlines and coexistence with periodic tasks on real boards. Requires explicit PI interest and possibly co-advising.
5. Streaming sensor/video feature compression: bounded memory and computation, with smaller models rather than assuming large VLMs fit MCU hardware.

Preparation: PyTorch, tensor algebra, quantization, CUDA/OpenCL or relevant mobile GPU APIs, performance counters, C++ inference/runtime integration, experimental design and reproducibility. For MCU work add RTOS scheduling, hardware instrumentation and fixed-point operators. A small reproducible prototype with latency/memory/energy baselines is a stronger outreach artifact than a generic AI demo.

## 10. Outreach and human verification

Ask the professor through the public professional email:

- Are you recruiting funded PhD students for Fall 2027? Which projects and how many positions?
- Is an RA available specifically for mobile/on-device inference, and would MCU/RTOS research or co-advising be feasible?
- What are stipend, appointment months, summer funding, tuition/fees, insurance, duration and renewal criteria in writing?
- How frequently do you meet students, how are research topics chosen, what are publication/graduation expectations, and what flexibility exists for personal obligations?
- Can applicants talk to willing current and former students?

Ask willing students privately and without collecting identifying details for public publication: typical workload in normal weeks and near deadlines; after-hours messages; weekend attendance; ability to take leave; support during emergencies; feedback quality; authorship decisions; funding predictability; internship freedom; time to graduation and career support. Seek multiple perspectives and respect consent.

Suggested email (not sent):

**Subject:** Prospective PhD Student (Fall 2027) - Efficient On-Device AI Systems

Dear Dr. Yin,

I am interested in doctoral research on resource-efficient AI systems. Your work on mobile GPU memory optimization in FlashMem and data-layout optimization in SmartMem is closely related to my research interests. I would like to investigate runtime and model co-optimization under latency and memory constraints, potentially extending these methods to embedded platforms.

Are you considering funded PhD students for Fall 2027 in mobile or embedded AI systems? I would appreciate learning whether this direction aligns with your upcoming projects and whether research assistantships are available.

Best regards,  
[Applicant name]

## 11. Alternatives and decision

- **Mobile/SoC inference in Noodle Lab:** strong nearby technical match; unmet preference is direct MCU/RTOS work. Benefits are relevant publications and real mobile GPU experiments. Confirm project ownership and funded opening.
- **CAREER scientific compression project:** strong award signal and cross-layer systems research, but HPC rather than device-side inference. Consider only if willing to change target platform. Ask for specific thesis scope and RA allocation.
- **Co-advising or other UTA faculty:** explore [Jiayi Meng](Jiayi_Meng.md) and [Yoon Chae](Yoon_Chae.md) using separate reports; their current recruitment and funding must be verified independently. Co-advising with Yin is a proposal, not an established arrangement.

**Recommendation:** contact priority A2 for mobile/edge AI, with B for strict MCU/RTOS scope. Recruitment remains unconfirmed; funding signals are strong but award-to-student allocation unknown; mentoring confidence insufficient. The generic weighting framework (work-life 30%, fit 25%, funding 20%, mentoring 15%, outcomes 10%) cannot produce a defensible aggregate score because the highest-weighted factors lack evidence. No numerical score manufactured. Contact and obtain a written funding offer and firsthand student feedback before choosing.

## 12. Sources and coverage

Direct sources are embedded throughout; all accessed/checked December 6, 2026. Publication and award dates are separately identified. [Noodle Lab bibliography](https://noodle-lab.github.io/publications/), [research](https://noodle-lab.github.io/research/), [team](https://noodle-lab.github.io/team/), [news](https://noodle-lab.github.io/), [UTA CAREER announcement](https://www.uta.edu/news/news-releases/2026/05/22/professor-wins-nsf-career-award-for-ai-research) and official admissions pages are primary sources; professional social posts and bibliographic aggregators are supplementary.

| Protocol item | Coverage |
|---|---|
| Identity and professional contact | Complete |
| Biography / career timeline / profiles | Partial — early education, detailed industry dates and Scholar metrics not verified |
| Recent research, 5–10 papers | Partial — eight summarized; abstract/metadata review, not full-text experimental audit |
| Device classification and research trajectory | Complete at broad platform level; exact SKUs and energy/code details partial |
| Recruitment and funding | Partial — grants verified/reported, no specific funded opening, NSF award record/duration not independently located |
| Lab and student roster | Complete as public snapshot |
| Mentoring, student outcomes and culture | Partial — internships/co-advising documented, graduation and independent feedback unknown |
| Social feedback | Partial — Coursicle, RMP, Reddit and LinkedIn searches; no usable independent sample |
| Work-life balance | Partial — explicit unknowns, no firsthand evidence |
| Green flags, risks and outreach questions | Complete |
| Alternatives and recommendation | Complete at preliminary level |
| University-level affordability / schooling | Partial — separate budget and school research needed |
| Private beliefs / personal demographics | Not applicable |
| Public privacy | Complete — generic criteria and public professional information only; no individualized applicant data |
| Human verification | Required before application/supervisor commitment |

Assumptions: UTA means UT Arlington; Fall 2027 is default; mobile GPU work is a distinct platform from MCU TinyML. Limitations: public web evidence only, no direct contact; no full-text replication or independent student interviews; unknowns are not negative findings. No application or email sent. Human decision is final.
