# Texas Tech University — Fall 2027 professor shortlist

**Evidence checked December 12, 2026.** Primary route: Computer Science, with Mechanical Engineering and ECE follow-up. Applied the [HCI-inclusive university professor hunt](https://github.com/imtiam/higher-study/blob/354e545678a1b211db939673f938df0d54a1637d/instruction/university_professor_hunt/README.md). See the [university and Lubbock overview](University_Overview.md) for admissions, costs and Texas tax.

## Contact first

**Liangkai Liu — Assistant Professor, Computer Science, Safe and Efficient Autonomy Laboratory (SEAL Lab).** The author-maintained profile identifies the affiliation, lab and public address **liangkai.liu@ttu.edu**. A 2026 graduate project independently names Liu as its advisor, and the lab roster lists two Texas Tech PhD students. The evidence supports an active graduate research group. Formal committee eligibility and graduate supervision practices still require confirmation. [Faculty profile](https://github.com/Torreskai0722/Torreskai0722.github.io/blob/b2392fd3a89e6bfa8b90e04a575e3d89cabe4b0b/_pages/about.md) · [Lab roster](https://github.com/Torreskai0722/Torreskai0722.github.io/blob/b2392fd3a89e6bfa8b90e04a575e3d89cabe4b0b/_data/people.yml) · [Student project](https://github.com/adhikariganesh9813/cooperative-perception-edge-profiling)

**Recruitment confirmed in the faculty source for Fall 2027.** The December 9, 2026 source revision says Liu is actively recruiting for Spring and Fall 2027 and advertises fully funded RA positions with a stipend and tuition waiver. Follow the postings page for the research statement, form and requested CV, transcript and research materials. Check whether slots are still available and what the stipend, fees, health coverage, summer and renewal terms are. The advertisement establishes an opportunity to apply. The appointment itself depends on a written offer. **A2 contact priority pending mentoring and funding terms.** [Opening](https://github.com/Torreskai0722/Torreskai0722.github.io/blob/b2392fd3a89e6bfa8b90e04a575e3d89cabe4b0b/_pages/openings.md)

| Research evidence | What transfers |
| --- | --- |
| *RT-BEV* (IEEE RTSS 2024) uses ROS and PyTorch to coordinate multicamera bird's-eye-view perception with compute and timing constraints. The artifact describes nuScenes evaluation. | Sensor synchronization, profiling, and tail-latency analysis. The system is a perception stack. MCU and RTOS verification remain open. [Artifact](https://github.com/Torreskai0722/RT-BEV) |
| *AyE-Edge* (ICCAD 2024) explores mobile object detection by selecting keyframes and tuning pruning and CPU/GPU configuration. | Mobile performance optimization and energy profiling. Check the original benchmark before quoting its power advantage. [Research statement](https://github.com/Torreskai0722/Torreskai0722.github.io/blob/b2392fd3a89e6bfa8b90e04a575e3d89cabe4b0b/assets/pdf/research.pdf) |
| Fall 2026 cooperative-perception project profiles T4 and Jetson AGX Xavier with simulated V2X-Sim inputs. The student reports timing and energy improvements and labels radio and smaller-board estimates. | Real device profiling and scheduling under a frame budget. Simulated input and physical compute are documented. Physical robot task success and human evaluation were not established in this project. [Student artifact](https://github.com/adhikariganesh9813/cooperative-perception-edge-profiling) |
| Earlier HydraOne and Donkey work describes physical mobile-robot testbeds, with energy management across perception, compute and motion. | Relevant prior physical-system experience. Verify which testbed currently exists at TTU. [Research statement](https://github.com/Torreskai0722/Torreskai0722.github.io/blob/b2392fd3a89e6bfa8b90e04a575e3d89cabe4b0b/assets/pdf/research.pdf) |

**Thesis direction:** On a physical mobile robot with a Jetson-class computer, compare fixed-rate perception with deadline-aware sensor and inference scheduling. Use timestamped camera/IMU streams and measure tail latency, deadline misses, energy per frame, and task performance. Embedded C/C++, real-time optimization, and motion-sensor integration map to this work. Build ROS 2, computer vision and experimental profiling skills. An extension could use an MCU for a small local sensing model, subject to lab interest. If HCI is central, ask whether a human-in-the-loop study with an operator feedback task and measures such as recovery time or workload is feasible. A current wearable user study, pure MCU lab and HRI project were not verified.

## Alternatives and evidence gaps

| Candidate | Fit and evidence | Recruitment and status |
| --- | --- | --- |
| **Burak Aksak**, mechanical robotics lead | The IROS 2023 program mirror lists Aksak at TTU on *How the Fingerprint Effect Applies to Digitized Fingerprint-Like Structures*. This points to tactile/physical interaction. Treat it as a historical lead and ask about current work on tactile sensing, gripping and feedback control. The entry provides no MCU inference, control timing or user-study evidence. [IROS listing mirror](https://github.com/ryanbgriffiths/IROS2023PaperList) | Current appointment, doctoral advising, contact, project and funding unverified. |
| **Yong Chen**, CS systems lead | A TTU graduate architecture course artifact names Chen as coauthor of a November 2022 GPU programming lecture. Related architecture work is a useful route for systems profiling and accelerators if a current edge project is available. It provides no recent wearable or robot deployment evidence. [TTU GPU lecture materials](https://github.com/mertside/CS5375_GPU_Lecture) · [xBGAS architecture artifact](https://github.com/tactcomplabs/xbgas-archspec) | Current advising, recent project alignment, specific roles and funding unverified. |

**Recruitment counts:** one verified Fall 2027 recruiting advertisement with funded RA positions, two alternatives with insufficient current evidence, and no verified closures. Official faculty directories and feedback sites were blocked. HCI, ECE and Mechanical Engineering directory coverage is incomplete. Public graduate roster evidence supports Liu's supervision activity. Weekly hours, meeting and publication expectations, schedule flexibility, student placements and independent feedback remain unknown. Ask willing doctoral students about workload, leave and mentorship once a project is under discussion. Fall 2027 admissions and funding deadlines remain unresolved. [University overview](University_Overview.md)

## Coverage checklist

| Check | Status |
| --- | --- |
| Workflow, campus and intake | Complete |
| Current faculty, project platforms and match | Partial. Strong current evidence for Liu. Broader departmental discovery limited. |
| Recruitment and funding | Partial. Explicit Fall 2027 RA advert. Individual offer, award period and rates unknown. |
| HCI, wearable outcomes and MCU resources | Partial. Technical bridge identified. Current studies and deployments unverified. |
| Mentoring, feedback and work-life balance | Partial. Lab roster checked. Independent experiences and outcomes unknown. |
| Application and program policies | Partial. Official recheck blocked. |
| Generic research criteria and applicant privacy | Complete |
