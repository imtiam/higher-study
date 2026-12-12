# University of North Texas — Fall 2027 university hunt

**December 12, 2026 · Denton / Discovery Park · TinyML, Edge AI and robotics.** This report follows the [18-section university hunt](https://github.com/imtiam/higher-study/blob/b1c7f5b/instruction/university_hunt/README.md). The default department is Computer Science and Engineering (CSE), with engineering alternatives where justified. UNT admissions, catalog, housing and stipend pages could not be opened from this environment. Research artifacts and regional cost datasets were accessible.

## 1. Executive summary

| Decision | Finding |
| --- | --- |
| Priority | **A conditional on an advisor and funded offer.** Direct microcontroller TinyML evidence and recent cooperative-perception research. |
| First faculty checks | Saraju P. Mohanty and Elias Kougianos for MCU TinyML. Qing Yang and Song Fu for low-latency cooperative perception and robotics-related systems. |
| DET / GRE | Prior shortlist marks DET 100 university-wide and GRE optional. Department adoption, score limits and TA rules unverified. |
| Application fee / dates | Domestic and international graduate fees, waivers, application dates and funding deadlines unverified. |
| Funding and tax | No verified Fall 2027 funded opening, current stipend average or guaranteed summer pay. Texas has no state individual income tax. |
| Family affordability | FY2027 two-bedroom gross-rent benchmark $1,807. Typical rent and groceries alone $2,811/month. |

## 2. University and department information

The University of North Texas is a public university in Denton, Texas. Computer Science and Engineering is in the College of Engineering at **Discovery Park, 3940 N. Elm Street, Denton, TX 76207**. Use Discovery Park as the commute origin and check the lab location. Main-campus services and engineering facilities may require different trips. [UNT](https://www.unt.edu/) · [College of Engineering](https://engineering.unt.edu/) · [CSE](https://engineering.unt.edu/cse) · [UNT maps](https://maps.unt.edu/)

| Route | Fit and checks |
| --- | --- |
| Computer Science PhD, CSE | Primary route for embedded ML, efficient perception and networks. Confirm credits, prerequisites, qualifying exam, dissertation milestones and advisor assignment. |
| Electrical Engineering PhD | Alternative for signal processing, communication and aerial systems. Confirm exact current degree and direct entry, credit and exam rules. |
| Computer Engineering and cross-department robotics | Confirm whether the target doctoral route is CS, EE or a different engineering degree. Check cross-department supervision, lab access and dissertation requirements. |

## 3. Admissions

| English requirement | Fall 2027 status |
| --- | --- |
| DET | Earlier [university shortlist](../phd_universities.md) records 100 overall as a university level threshold. Verify CS and EE acceptance, subscores, validity and program exceptions. |
| TOEFL and IELTS | Current accepted scales and program minimums unknown. |
| Other tests and exemptions | Current accepted alternatives and English-medium exemptions unknown. |
| TA spoken English | Separate policy needs verification. Confirm approved spoken-English certification. |

| Program | GRE and entry policy |
| --- | --- |
| CS | Earlier list reports optional GRE. Verify undergraduate GPA, prerequisites, possible bachelor's-only entry and whether a faculty sponsor is required. |
| EE or other hardware route | GRE, direct BS versus MS entry, GPA, prerequisites and advisor agreement unverified. |

| Application checklist | Verification needed |
| --- | --- |
| Portal and fee | Begin with UNT graduate admissions and follow the designated portal. Exact domestic and international program fees, credential processing charges and waiver criteria unknown. |
| Academic records | Check unofficial versus official transcripts, degree certificates, translations and credential evaluations. |
| Statement and references | Verify SOP, CV, recommendation count, research samples and any faculty approval. |
| Testing and other documents | Confirm presentation of English and GRE reports, program supplements and international document rules. |

| Deadline | Fall 2027 evidence |
| --- | --- |
| Portal opening | Unknown |
| International and domestic final deadlines | Unknown, confirm separately |
| CSE and EE funding priorities | Unknown |
| Separate fellowships | Unknown |

[Graduate admissions](https://www.unt.edu/admissions/graduate) · [International admissions](https://www.unt.edu/admissions/international) · [CS PhD](https://www.unt.edu/academics/programs/computer-science-phd.html)

## 4. Department and topic research reputation

Documented strengths include **MCU machine vision, cooperative vehicle perception and internet-connected systems**. Chroma-Sense reports inference on Cortex-M hardware. The M3CAD and dCAP artifacts demonstrate vehicle-perception methods and benchmarks. They do not establish MCU execution or a real-time control guarantee. The AHA project provides microcontroller teaching material and UNT participation. eCAT and Toyota cooperative-perception work appear on Qing Yang's CV. Current rankings, exact facilities access, doctoral placement rates and comparative topic rankings were not verified. [Chroma-Sense](https://github.com/kirankkethineni/ChromaSense) · [AHA](https://github.com/AHA-Projects/.github) · [Yang CV](https://github.com/neilyang2005/github.io)

## 5. Potential PhD supervisors

| Faculty and priority | Evidence-based fit and direction | Recruiting, advising and funding |
| --- | --- | --- |
| **Saraju P. Mohanty**, CSE lead, A2 | Chroma-Sense coauthor. Strong fit for quantized device-side sensing. Propose a compact C/C++ classifier with measured SRAM, flash, latency and energy under competing sensor tasks. [Artifact](https://github.com/kirankkethineni/ChromaSense) | Current title, professional email, mentoring and Fall 2027 RA availability unverified. |
| **Elias Kougianos**, engineering coauthor, A2 | Same demonstrated MCU project, with a potential hardware/software evaluation route. Ask about electrical engineering or CSE co-advising and available boards. [Artifact](https://github.com/kirankkethineni/ChromaSense) | Current title, appointment unit, email, doctoral advising and funded opening unverified. |
| **Qing Yang**, CSE associate professor per self-published CV, **Qing.Yang@unt.edu**, A2 | Cooperative perception and connected vehicles. Ask about embedded profiling of camera/IMU time synchronization, p95 latency, tracking errors and radio cost. [CV](https://github.com/neilyang2005/github.io) · [dCAP](https://github.com/zhumorui/dCAP) | Faculty source reports Toyota funding through April 2027, a funding signal with no Fall 2027 offer. Recruiting, doctoral workload and summer support unknown. |
| **Song Fu**, systems and perception coauthor, A2 | M3CAD and dCAP link perception and distributed edge computing. Ask about embedded systems ownership, hardware, scheduling and energy metrics in current projects. [M3CAD](https://github.com/zhumorui/M3CAD) · [dCAP](https://github.com/zhumorui/dCAP) | Faculty title, email, advising availability and funded recruitment unverified in this pass. |
| **Kamesh Namuduri**, aerial systems project lead, B | A team artifact names his autonomous-systems lab and civilian search drone work. The checked source gives no verified current robot testbed or control latency. Ask about current onboard sensing and control work on physical platforms. [Project](https://github.com/SaluteTheNoot/CivilianSearchSystem) | Current appointment, advising, hardware resources, email and funded recruitment unverified. |

A2 reflects research fit with open questions. No candidate met the evidence standard for A1. No funded Fall 2027 opening or explicit closure was verified. Current doctoral student experience, normal hours, flexibility and placement remain unknown.

## 6. Recent representative research

| Work | Platform, contribution and evidence |
| --- | --- |
| *Chroma-Sense*, Kethineni, Wu, Mohanty and Kougianos, IEEE CAI 2025 | Real MCU artifact. Authors report **8.4 FPS on OpenMV H7** and **7.2 FPS on Arduino Nicla Vision**, plus 25% lower peak RAM and 60% lower flash use against their selected MobileNetV3 comparison. Shared channel processing reduces peak memory. These are author-reported results. RTOS scheduling and whole-system energy need separate verification. [IEEE](https://ieeexplore.ieee.org/abstract/document/11050694) · [Code](https://github.com/kirankkethineni/ChromaSense) |
| *Mind the Hitch*, Zhu, Zhu, Fu and Yang, CVPR 2026 per authors | Dynamic camera calibration and articulated perception for tractor-trailers. Code and STT4AT assets are available. The checked README does not establish hard-real-time control or on-vehicle latency, memory or energy measurements. [Code and paper](https://github.com/zhumorui/dCAP) |
| *M3CAD*, Zhu et al., including Fu and Yang, ICRA 2026 per Yang's CV | Cooperative driving benchmark with simulation and released six-camera real-world dataset support. Detection, mapping and planning are documented. Sensor replay and benchmarks establish no MCU or physical robot control deployment. [Code](https://github.com/zhumorui/M3CAD) · [CV](https://github.com/neilyang2005/github.io) |
| *AHA Edge AI and Embedded Systems Curriculum*, multi-university NSF-supported project, project dates 2024–27 | Demonstrates embedded motion and proximity models and Edge Impulse tooling. Educational artifact and institutional collaboration. It does not establish a doctoral RA slot. [Project and award details](https://github.com/AHA-Projects/.github) |

## 7. Stipend and funding

| Route | Current program-specific amount | Terms to verify |
| --- | --- | --- |
| RA | Monthly and annual minimum/average/range unknown | FTE, appointment months, tuition, mandatory fees, student insurance, dependent coverage, summer, renewal and duration. |
| TA | Unknown | Same terms, plus English certification and expected hours. |
| Fellowship | Unknown | Eligibility, application deadline, guaranteed terms, fee and insurance coverage. |

Yang's CV lists a $450,000 Toyota award from April 2021 through April 2027 and a DOE/PACCAR project through November 2026. The funding source, timing and award number should be checked before assuming graduate support. [Faculty CV](https://github.com/neilyang2005/github.io) · [UNT graduate admissions](https://www.unt.edu/admissions/graduate)

## 8. State, federal and local tax

| Tax | Treatment |
| --- | --- |
| Texas and Denton individual income tax | No state individual wage income tax. No local wage income tax identified. |
| Federal income | 2026 illustrative single resident standard deduction $16,100. 10% through $12,400 taxable income, then 12% at modeled earnings. |
| FICA | Modeled at 7.65%, including 6.2% Social Security and 1.45% Medicare. Eligible employees may qualify for exemptions. |
| Sales tax | Texas 6.25% before local additions. Confirm address-specific combined rate. |

Hypothetical $2,500 gross per paid month, single federal resident filer, ordinary FICA, no credits. No claim about individual tax treatment. Fees and insurance excluded.

| Paid months | Annual gross | Federal | FICA | State/local income | Annual net / monthly annualized |
| --- | ---: | ---: | ---: | ---: | ---: |
| 12 | $30,000 | $1,420 | $2,295 | $0 | $26,285 / $2,190 |
| 9 | $22,500 | $640 | $1,721 | $0 | $20,139 / $1,678 |

[IRS 2026 brackets](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) · [Federal student FICA](https://www.irs.gov/charities-non-profits/student-exception-to-fica-tax) · [Texas Comptroller](https://comptroller.texas.gov/taxes/)

## 9. Housing and surrounding neighborhoods

FY2027 Dallas HUD metro gross-rent figures in the Denton County record are **$1,491 studio, $1,536 one-bedroom, $1,807 two-bedroom and $2,275 three-bedroom**. Gross rent includes most tenant-paid utilities. The 2020–24 ACS county gross-rent median is $1,728, margin of error $18, across unit sizes. The dataset gives regional benchmarks and no current lease listing near Discovery Park. [RentLimit compilation from HUD and Census data, FIPS 48121](https://github.com/rentlimit/us-fair-market-rents/blob/f0ac72c1e6866106a5298c2c1b53be73327b1bfc/us-fair-market-rents-fy2027-by-county.csv)

Compare the North Elm/Loop 288 area and central Denton around the main campus within approximately five miles or a 30-minute trip to the lab. Verify actual route, frequency, last bus, parking and whether the rent is per bed or for a full apartment. Campus housing rates, family eligibility, utility terms and waitlists are unverified. [UNT housing](https://housing.unt.edu/) · [DCTA](https://www.dcta.net/)

## 10. Health insurance and healthcare

| Tier | Premium and support |
| --- | --- |
| Student | Annual and monthly costs unknown. Ask whether RA/TA contributes and check summer continuation, deductible, copays and out-of-pocket maximum. |
| Spouse | Annual/monthly premium, eligibility and alternative plan options unverified. |
| Child/dependent | Annual/monthly premium, per-child versus all-children tier and combined household premium unverified. |

[UNT Student Health and Wellness Center](https://studentaffairs.unt.edu/student-health-and-wellness-center/)

## 11. Monthly living costs and affordability

Priced subtotals only. Individual low splits a metro two-bedroom equally. Typical and high use the one-bedroom benchmark. A studio at $1,491 provides another private-housing reference. Family assumes two adults, one child aged 4–5, two bedrooms and one stipend. USDA September 2026 U.S. food-at-home amounts use household adjustments for thrifty, moderate and liberal scenarios. [USDA tables](https://github.com/wmar-dev/usda-food-plan/tree/36fd340f534d60ed09af296031dc99a2acf77a0b/data/sources/2026-09)

| Individual monthly USD | Low | Typical | High |
| --- | ---: | ---: | ---: |
| Housing with most utilities | $904 shared | $1,536 private | $1,536 private |
| Groceries | $383 | $478 | $584 |
| Unbundled utilities, phone, internet and dining | Unpriced | Unpriced | Unpriced |
| Transport, medical, household/personal and emergency | Unpriced | Unpriced | Unpriced |
| School and childcare | N/A | N/A | N/A |
| **Priced subtotal** | **$1,287** | **$2,014** | **$2,120** |

| Family monthly USD | Low | Typical | High |
| --- | ---: | ---: | ---: |
| Two-bedroom housing with most utilities | $1,807 | $1,807 | $1,807 |
| Groceries | $799 | $1,004 | $1,244 |
| Unbundled utilities, phone, internet and dining | Unpriced | Unpriced | Unpriced |
| Transport, insurance, school, household/personal and emergency | Unpriced | Unpriced | Unpriced |
| **Priced subtotal without paid care** | **$2,606** | **$2,811** | **$3,051** |
| **Priced subtotal with historical center-care cost** | **$3,271** | **$3,476** | **$3,716** |

Denton County's 2018 center preschool median was $153.40/week, about **$665/month**, and family-based care $141.35/week, about **$613/month**. These are historical figures. Current provider prices and waitlists were not verified. Request deposit, application, furniture, move, utility-setup and vehicle costs separately. [Historical DOL data mirror](https://github.com/ceradrake/Capstone-Project/blob/e50be625698f613454030523c6c971a186aad82c/nationaldatabaseofchildcareprices.csv)

| Typical scenario | Annual subtotal | Balance with 12 hypothetical paid months | Balance with 9 hypothetical paid months |
| --- | ---: | ---: | ---: |
| Individual housing and groceries | $24,168 | +$2,117 | −$4,029 |
| Family without paid care | $33,732 | −$7,447 | −$13,593 |
| Family with historical center-care cost | $41,712 | −$15,427 | −$21,573 |

At twelve paid months the typical family runs roughly $621/month short before insurance, transport or childcare. Three unpaid summer months of typical family rent and groceries alone cost $8,433. No actual stipend or full family cost is implied.

## 12. Schooling, childcare, transportation and family support

Check **Denton ISD** assignment by lease address, especially before choosing housing farther from campus. Confirm kindergarten age cutoff, pre-K eligibility, residency documentation, after-school care and enrollment dates. Check the Discovery Park route, DCTA service span, student passes, dependent fares and parking. Childcare, university family resources and waitlists were not reverified. [Denton ISD](https://www.dentonisd.org/) · [Texas Education Agency](https://tea.texas.gov/educators/early-childhood-education/early-childhood-education-faqs) · [DCTA](https://www.dcta.net/)

## 13. Mosques and local amenities

| Public listing | Address | Current verification |
| --- | --- | --- |
| Islamic Society of Denton | **1105 Greenlee St, Denton** in the community application's source | Current operating status, Friday schedule and travel distance from 3940 N. Elm Street were not verified. [App source](https://github.com/suhaib-spec/ISD-ionic-main/blob/master/src/app/tabs_folder/tab1/tab1.page.html) |

No other near-campus locations were verified, so no nearest-site ordering or distance is claimed. Campus prayer space, Muslim student association and nearby halal groceries remain open. [UNT student organizations](https://unt.campuslabs.com/engage/)

## 14. Career and industry opportunities

Yang's public CV lists **Toyota**, historical **PACCAR/DOE** cooperative perception work and **eCAT**. These are documented professional ties in the faculty source. Current internship, commercial lab access, hiring and alumni placements remain unverified. DFW has automotive, embedded-device and semiconductor employers, with no specific openings inferred. [Yang CV](https://github.com/neilyang2005/github.io) · [UNT Career Center](https://careercenter.unt.edu/) · [UNT International](https://international.unt.edu/)

## 15. Alternatives and peer comparison

| University | Trade-off |
| --- | --- |
| Texas Tech | Stronger current funding lead for robotics and real-time systems. Confirm exact stipend and hardware. [Report](../TTU/University_Overview.md) |
| UT San Antonio | Batteryless or intermittent TinyML may fit wearable power constraints better. Recheck current boards and recruiting. [Report](../UTSA/University_Overview.md) |
| UT Dallas | Mobile/SoC performance and embedded scheduling options. Similar metro rent pressure and funded openings unverified. [Report](../UTD/University_Overview.md) |

## 16. Final evaluation

High conditional research priority, especially for **measured MCU deployment**. Ask Mohanty and Kougianos whether the project can move from vision to wearable sensor streams and include RTOS timing. Yang and Fu are stronger for cooperative robot perception on larger systems. A funded offer, current English/entry policies and household affordability remain decisive.

## 17. Application action plan

1. Verify CS and ECE program deadlines, fee, DET/GRE and TA English rules before filing.
2. Contact Mohanty and Kougianos for the on-device route, or Yang and Fu for cooperative perception. Ask for the current project, board, stipend and months paid. Follow the [individual professor hunt](../instruction/professor_hunt/README.md) next.
3. Request the annual appointment, tuition, fees, health coverage and summer terms in writing. Quote two-bedroom Discovery Park-area housing, childcare, insurance and transit against that package.

## 18. Sources and coverage audit

Source dates are shown alongside the claims. On December 12, 2026 the study checked author artifacts for MCU vision and cooperative perception, the FY2027 market-rent compilation, September 2026 USDA reports, and historical DOL childcare data. Primary institutional sites returned access denials.

| Area | Status and verification action |
| --- | --- |
| Campus, topic and program assumptions | Complete for scope. Confirm actual program and lab location. |
| DET/GRE, deadlines, fee and entry | Partial. Ranked-list leads only. Ask department and use official portal. |
| Research, funding and advising | Partial. Deployment evidence verified at artifact level. Current funded recruitment, supervision and lab breadth unknown. |
| Taxes and modeled net | Complete for arithmetic. Actual stipend, filing status and local sales rate unknown. |
| Family and individual affordability | Partial. Rent, food and historical childcare subtotals checked. Actual leases, insurance, transport, schools and care costs unverified. |
| Community amenities | Partial. One historical public address checked. No current operations, distance or nearest ranking verified. |
| Applicant privacy and deliverables | Complete. Generic household assumptions and professional information only. |
