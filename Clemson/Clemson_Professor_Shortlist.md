# Clemson University — TinyML, Edge AI, robotics and HCI professor shortlist

- **Target intake:** Fall 2027
- **Evidence checked:** December 14, 2026
- **Scope:** Clemson main campus and CU-ICAR in Greenville. Ask where a funded student would work day to day before comparing locations.
- **Degree routes:** Computer Science for embedded systems and HCI, ECE for efficient inference and hardware, Mechanical Engineering for robot control, and Automotive Engineering for assistive and vehicle autonomy. Confirm the admitting program and cross-department advising rules for each project. [CS PhD](https://www.clemson.edu/cecas/departments/computing/academics/graduates/degrees/phd-cs.html) · [ECE PhD](https://www.clemson.edu/cecas/departments/ece/academics/grad/phd_degrees.html) · [CU-ICAR](https://cuicar.com/) · [University overview](University_Overview.md)

## Outreach shortlist

| Priority | Researcher and route | Best fit and strongest evidence | Recruitment and funding | Public mentoring and work-life evidence |
| --- | --- | --- | --- | --- |
| **A2 · physical robotics** | **Umesh Vaidya**, Mechanical Engineering, DyCo-AI faculty lead | Unitree Go2 EDU with onboard Jetson and ROS 2, plus Go1 and G1 platforms. Strong platform evidence for real-time robot software. | Unconfirmed. Fall 2027 funds unknown. | Lab handbook documents reproducibility, senior-student support and equipment procedures. Advising schedule and flexibility unknown. |
| **A2 · wearable firmware, conditional** | **Jacob Sorber**, Clemson Computing affiliation in project and public profile | Amulet wearable firmware and runtime, batteryless sensors and intermittent computing. Hardware artifacts are historical. | Unconfirmed. Current supervision, project availability and funds unknown. | Historic project leadership documented. Current mentoring and work-life unknown. |
| **A2 · assistive robotics and HCI** | **Bing Li**, Automotive Engineering, AutoAI Lab at CU-ICAR | Physical ROS wheelchair, RGB-D perception, Isaac Sim and accessible navigation. | Unconfirmed. Fall 2027 funds unknown. | Public 2023 master's thesis and student coauthorship. Current mentoring and flexibility unknown. |
| **B · model compression** | **Xiaolong Ma**, Clemson ECE faculty lead from prior review | Dynamic sparsity and compression. Public artifacts target GPUs or compact model architectures, with MCU deployment unverified. | Unconfirmed. Fall 2027 funds unknown. | Unknown. |
| **B · hardware acceleration** | **Umamaheswara Rao Tida**, ECE associate professor, ACE² Lab | Compute-in-memory and custom ICs for efficient inference. Strong if circuit design is a dissertation goal. | **Open invitation**, intake unspecified. Lab reports NSF funding, with no confirmed RA slot. | Lab publishes mentoring philosophy and graduate outcomes. Evidence is self-reported. Hours and flexibility unknown. |
| **B · wearable HCI collaboration** | **Kelly Caine**, Clemson Human-Centered Computing collaborator in Amulet | Wearable device interaction and privacy as a co-advising direction. Project affiliation is historical. | Unconfirmed. Current Clemson appointment, graduate areas and funding need verification. | Historic project co-leadership documented. Current PhD supervision and flexibility unknown. |

**MCU TinyML result.** The search found a close embedded-systems match in Sorber's historical work, plus current lab evidence of robot-side computing on a Jetson. A recent faculty-backed MCU deployment reporting SRAM, flash, inference latency and energy remains unverified. A Clemson Fall 2026 course project did run part of ResNet-18 on a Raspberry Pi 5 and finish inference on a laptop. It is evidence of split inference on a Linux SoC in teaching, with no faculty PhD opening established by the artifact. [Course artifact](https://github.com/copedrew9/split-inference)

## 1. Umesh Vaidya — best lead for physical robotics and real-time systems

**Contact:** uvaidya@clemson.edu. The November 2026 DyCo-AI handbook names Vaidya as faculty lead. It documents real Unitree Go1, Go2 EDU and G1 robots. The Go2 lab demo executes ROS 2 and control software on the onboard Jetson with the built-in locomotion controller. The handbook and demo establish physical hardware access for lab work. They do not provide measured neural-inference performance or establish that specific hardware will be available to an incoming PhD student. His course materials connect data-driven modeling, learning and robust control. [Faculty directory entry](https://www.clemson.edu/cecas/departments/me/people/faculty/Vaidya.html) · [November 2026 lab handbook](https://github.com/DyCo-AI/lab-robots/tree/dae203d6) · [Go2 ROS demo](https://github.com/DyCo-AI/go2-ros/tree/91993583) · [Course](https://github.com/DyCo-AI/data_driven_learning_course)

**Suggested project:** Fuse IMU and camera data for robot state estimation. Profile on-robot p95 latency, control deadline misses and energy. Ask whether part of the pipeline could run on a separate Cortex-M sensing node and whether a Fall 2027 appointment and robot access are available.

## 2. Jacob Sorber — closest wearable firmware and low-power systems lead

**Contact:** Use Clemson Computing's directory or faculty site. A current professional email was not independently verified. Sorber's public profile lists Clemson, and the 2016 Dartmouth–Clemson **Amulet** artifact names him as Clemson PI. It documents wearable hardware, firmware toolchain, runtime and energy prediction. **Flicker** (ACM SenSys 2017) documents an older batteryless sensing board and firmware, while **Ekho** (ACM SenSys 2014) addresses repeatable energy-harvesting experiments. This is directly relevant to resource-constrained wearable software. The accessible artifacts are several years old. Current graduate affiliation, supervision, recent TinyML work and Fall 2027 recruitment remain open. [Public profile](https://github.com/sorber) · [Clemson faculty-page lead](https://people.cs.clemson.edu/~jsorber/) · [Amulet](https://github.com/AmuletGroup/amulet-project) · [Flicker](https://github.com/PERSISTLab/FlickerPlatform) · [Ekho](https://github.com/PERSISTLab/ekho)

**Suggested project:** Run an integer-quantized activity classifier on a wearable MCU under strict battery and memory budgets. Compare sampling policies and scheduling interference, report flash/SRAM/latency/energy, and evaluate haptic feedback with an HCI collaborator. First ask whether Sorber is taking students and running current embedded projects.

## 3. Bing Li — best intersection of embedded perception, robotics and HCI

**Contact:** bli4@clemson.edu, listed by the AutoAI lab project. Its **robotic wheelchair** artifact documents both Isaac Sim and a physical ROS platform with a ZED2i camera. The project links a 2023 Clemson master's thesis. The **SeeWay** project provides a human-facing assistive-navigation research lead. Both are relevant to sensing and interaction. Compute-board choice, onboard power, resource metrics, current rank and funded recruitment remain unverified. CU-ICAR is in Greenville. Confirm the actual campus and degree home for an opening. [AutoAI Lab](https://github.com/AutoAILab) · [Wheelchair artifact](https://github.com/AutoAILab/wheelchair-navi) · [Thesis](https://tigerprints.clemson.edu/all_theses/4146) · [SeeWay](https://github.com/AutoAILab/SeeWay-navi)

**Suggested project:** Profile local RGB-D perception for assistive navigation under a power budget. Study how the system communicates uncertain detections to users, along with response time and accessibility.

## 4. Xiaolong Ma — compression and efficient inference methods

**Contact:** Use the Clemson ECE faculty page. A current institutional email was not independently verified. The Clemson-linked author appears on **Chase** (NeurIPS 2023), which targets GPU-friendly channel-level sparsity, and **CD-MoE**, whose public implementation identifies the work as TMLR and condenses sparsely routed MoE layers into smaller dense structures. These are viable starting points for profiling a compressed model on an embedded SoC. No recent MCU result or workshop-to-device path was verified. The older overview linked a different researcher named Xiaolong Ma, an Argonne postdoc, whose HPC work is excluded from this assessment. [Clemson ECE faculty page](https://www.clemson.edu/cecas/departments/ece/faculty_staff/faculty/xma.html) · [Author site linked by both artifacts](https://xiaolongma2016.com/) · [Chase](https://github.com/luuyin/chase) · [CD-MoE](https://github.com/duterscmy/CD-MoE)

**Suggested project:** Benchmark structured pruning and quantization with an embedded C/C++ runtime. Ask whether current projects include device-side latency and power measurements on ARM or MCU hardware and whether there is Fall 2027 RA funding.

## 5. Umamaheswara Rao Tida — actionable recruiting lead for custom accelerators

**Contact:** umamaheswara.tida@ieee.org, published by the ACE² Lab. The lab lists Tida as a Clemson ECE associate professor who joined in 2026. Its current homepage invites PhD and MS inquiries in IC design, EDA and hardware for ML, and lists **GRE Quantitative >165** in its lab inquiry checklist. Confirm how that applies to prospective students and check the department's own admission rule separately. The lab lists a 2025–2030 NSF CAREER project in monolithic 3D integration. The topic and dates signal an active line of research, while award transfer, Fall 2027 eligibility and RA coverage need confirmation. The lab lists **CQ-CiM** (DAC 2026) for compute-in-memory-based retrieval. The research page describes SRAM-based inference architectures. Independent silicon or MCU benchmark verification remains open. [Lab, contact and recruiting](https://umamahesh-tida.github.io/) · [Research and grants](https://umamahesh-tida.github.io/research.html) · [Publications](https://umamahesh-tida.github.io/publications.html) · [Mentoring](https://umamahesh-tida.github.io/mentoring.html)

**Suggested project:** If hardware co-design is appealing, ask about comparing quantized embedded baselines with compute-in-memory acceleration on an agreed memory, power and latency budget. Ask which hardware projects could support a funded Fall 2027 student and whether GRE is expected for those positions.

## 6. Kelly Caine — wearable HCI and privacy collaboration lead

The Amulet repository names Caine as a Clemson Human-Centered Computing co-PI on a wearable platform designed for body-area sensing and discreet communication. It provides concrete project context for a wearable HCI angle, alongside Sorber's firmware work. The historical artifact cannot establish her current Clemson appointment, recent wearable projects, doctoral advising availability, professional email or funding. Verify her current role with Clemson Computing before outreach. [Amulet project and team](https://github.com/AmuletGroup/amulet-project) · [Clemson Computing research](https://www.clemson.edu/cecas/departments/computing/research/index.html)

**Suggested project:** Evaluate how on-device event classification and haptic feedback affect usability, privacy and perceived responsiveness in a wearable sensing system.

## Alternate leads from the earlier overview

- **Tao Wei:** Efficient systems and the NEXT Lab are leads from the earlier review. Current independent evidence of a measured device target, supervision and funding could not be refreshed. [ECE profile lead](https://www.clemson.edu/cecas/departments/ece/faculty_staff/faculty/twei.html)
- **Xiaoyong Yuan:** Collaborative inference is a lead from the earlier review. Check institutional affiliation, where inference executes and whether there is a graduate lab position. [Publication page lead](https://xiaoyon.people.clemson.edu/publications.html)

## Recruitment and application timing

| Recruitment class | Count among six profiled leads |
| --- | ---: |
| Confirmed Fall 2027 opening | 0 |
| Open invitation with unspecified intake | 1 |
| Promising indirect recruitment evidence | 0 |
| Unconfirmed | 5 |
| Explicitly not recruiting | 0 |

| Application item | Status |
| --- | --- |
| CS fall priority and final dates | Earlier university review records **January 1 priority** and **March 15 final** as recurring dates. Check exact Fall 2027 dates now. |
| International processing | Prior review lists **April 15** as a general processing date. Confirm the earlier department deadlines. |
| ECE, Mechanical and Automotive Engineering | Admissions and funding deadlines require program-specific confirmation. Confirm whether students are admitted for the main campus or Greenville. |
| Funding terms | Ask for stipend, annual guarantee, pay months, summer contract, tuition reduction, fees and dependent insurance. Request a voluntary conversation with a current student about meeting cadence, typical hours, mentoring and equipment access. |

[CS PhD and deadline source](https://www.clemson.edu/cecas/departments/computing/academics/graduates/degrees/phd-cs.html) · [Clemson graduate application](https://gradapply.clemson.edu/apply/) · [Earlier admissions and funding evidence](University_Overview.md)

## Coverage

| Status | Coverage |
| --- | --- |
| Complete | Public artifact evidence and technical distinctions for the listed leads. Explicit recruiting invitation identified for Tida. |
| Partial | Current ranks, admissions, advisor eligibility, contact and grant details, recruiting and mentoring. Live Clemson and publisher pages were blocked, so the recheck relied on lab repositories, author-hosted source files and the prior overview. |
| Not checked | Independent PhD supervision and lab culture reports. Hours and schedule flexibility remain unknown for all six. |
| Not applicable | Sending faculty outreach or submitting applications. |
