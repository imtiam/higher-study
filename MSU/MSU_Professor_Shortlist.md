# Mississippi State University — TinyML, Edge AI and robotics professor shortlist

- **Intake:** Fall 2027
- **Research checked:** December 13, 2026
- **Campus:** Starkville
- **Degree routes:** Computer Science PhD through CSE for robot perception and autonomy. ECE is the route to investigate for embedded sensing and on-device inference. Confirm graduate-faculty eligibility for research-center collaborators. [CSE graduate admissions](https://www.cse.msstate.edu/grad/admission/) · [ECE](https://www.ece.msstate.edu/) · [University overview](University_Overview.md)

## Outreach order

| Order | Researcher | Documented research fit | Fall 2027 recruitment and funding | Mentoring and work-life evidence |
| --- | --- | --- | --- | --- |
| **1 · A2** | **Jingdao Chen**, CSE associate professor | Strong field-robotics and perception fit. A robot-mounted edge pipeline is a plausible dissertation direction. | Recruitment unconfirmed. Faculty site reports an NSF CAREER award in July 2025. Student slot and summer support unknown. | Unknown |
| **2 · B** | **John E. Ball**, identified as an MSU ECE professor in a 2025 student artifact | Strongest concrete Edge AI platform lead in this check. Advised a Jetson Nano sensor-fusion capstone. Current graduate research and primary-advisor eligibility need confirmation. | Recruitment and funding unconfirmed. | Capstone advising documented. PhD mentoring and workload unknown. |
| **3 · B** | **Christopher Goodin**, self-listed CAVS associate research professor | Field autonomy, off-road sensing and simulation. Potential CSE/ECE collaborator. | Recruitment and funding unconfirmed. Historic project support documented. | Unknown |
| **4 · B** | **Daniel Carruth**, MSU-affiliated author on field robotics | Physical robot validation and simulation comparison. Current rank and primary-advisor eligibility unknown. | Recruitment and funding unconfirmed. | Unknown |

**Direct MCU TinyML matches verified: zero.** The accessible evidence establishes robotics and a Jetson-class capstone. A doctoral advisor with recent MCU or RTOS inference results, including flash, SRAM, latency or power measurements, remains unidentified.

## 1. Jingdao Chen — robotics and perception

**Public professional email:** chenjingdao@cse.msstate.edu. Chen's site records an August 2026 promotion to associate professor and lists CSE research on construction robotics, scene understanding and real-time perception. His 2026 IROS paper *FLYNN* uses a simulated two-camera robot. *ZIVIL* (2026) addresses incremental vision–language mapping at construction sites. *CottonSim* (2025) documents perception with RGB-D and YOLOv8n-seg in Gazebo. These papers support the robotics fit. Measured resource use on a deployed embedded board remains unverified. [Faculty site](https://jingdao.github.io/) · [FLYNN](https://doi.org/10.1109/IROS61738.2026.11777315) · [ZIVIL](https://doi.org/10.1061/JCCEE5.CPENG-7640) · [CottonSim](https://doi.org/10.1016/j.compag.2025.110963)

**Pitch:** Ask about a camera–IMU pipeline on a field robot. An MCU can run low-power event detection while a companion SoC handles vision. Measure flash, peak SRAM and energy per inference on the MCU, and p95 latency and deadline misses under concurrent sensing on the robot. This is a proposed project. Confirm platform access, direct-advisor availability and a funded Fall 2027 slot. The July 2025 CAREER announcement signals project funding. Award duration and RA assignment remain unverified. [Faculty site](https://jingdao.github.io/) · [NSF award 2440583](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2440583)

## 2. John E. Ball — embedded sensing and Jetson Edge AI

A **2025 MSU ECE capstone repository** identifies Ball as its advisor. *Awake-Pilot* describes a Jetson Nano running driver-monitoring inference with IR and RGB cameras, radar-based motion sensing and vibration or audio feedback. This is useful evidence of undergraduate project supervision on an embedded SoC. Graduate lab continuity, measured resource budgets, current official rank, graduate advising eligibility and professional email remain unverified. [Capstone artifact](https://github.com/rico1smith/awake-pilot) · [ECE directory entry point](https://www.ece.msstate.edu/)

**Pitch:** Ask ECE whether Ball is accepting graduate students for embedded perception. A candidate project could compare a quantized C/C++ sensor classifier on a Cortex-M target with a Jetson-class perception pipeline, measuring accuracy, peak memory, power and response time on both. Confirm a funded Fall 2027 opening and ask for a current lab paper or student project before ranking him as a primary advisor.

## 3. Christopher Goodin — off-road autonomous systems

Goodin's public profile lists an associate research professorship at CAVS. The MSU open-source MAVS artifact and his ROS 2 adapter support sensor and vehicle simulation. He coauthored the 2024 physical-versus-simulation off-road study and the 2025 *CottonSim* paper. NATURE documents historic CAVS and Automotive Research Center support. Current funding, professional email and graduate-faculty eligibility remain unverified. [Profile](https://github.com/CGoodin) · [MAVS](https://github.com/Mississippi-State-University-OTM/MAVS) · [ROS 2 adapter](https://github.com/CGoodin/mavs-ros2) · [2024 field study](https://doi.org/10.1002/rob.22289)

**Pitch:** Evaluate embedded terrain sensing in synchronized simulation and field replay. Ask which CSE or ECE faculty member could serve as dissertation chair and whether a graduate research appointment would cover physical testing.

## 4. Daniel Carruth — field validation collaboration

Carruth coauthored the 2024 *Journal of Field Robotics* comparison of real and simulated obstacle avoidance and appears in MSU's MAVS citations. The work supports a field-validation discussion. Current title, professional email, graduate-faculty appointment and open funded positions remain unverified. [Field study](https://doi.org/10.1002/rob.22289) · [MSU artifact and citations](https://github.com/Mississippi-State-University-OTM/MAVS)

**Pitch:** Ask about how sensor degradation and compute delays change navigation reliability on the physical platform. Confirm active role and primary advisor before including the collaboration in an application.

## Recruitment and admissions

| Recruitment class | Count |
| --- | ---: |
| Confirmed Fall 2027 opening | 0 |
| Open invitation or promising recruitment signal | 0 |
| Unconfirmed | 4 |
| Explicitly not recruiting | 0 |

Starkville application opening, final deadlines and funding-priority dates are unknown for these routes. Confirm campus-specific DET, GRE and degree-entry rules before relying on general or online materials. Start with Chen for robotics and ECE for Ball's current graduate role. Ask interested faculty for a written funding package and request a voluntary talk with a graduate student about expected hours, meeting cadence, publication milestones, flexibility, student outcomes and equipment access. [Graduate application](https://www.grad.msstate.edu/apply) · [Admissions and funding evidence](University_Overview.md#3-admissions)

## Coverage

| Status | Coverage |
| --- | --- |
| Complete | Contact order, public research artifacts, proposed projects and platform distinctions for this shortlist |
| Partial | Current appointments, professional contacts, advising eligibility, Fall 2027 recruiting, funding and admissions dates. Live MSU CSE, ECE and CAVS pages returned proxy errors during the check. |
| Not checked | Public PhD student reviews and lab culture across all four leads |
| Not applicable | Faculty outreach or application submission |
