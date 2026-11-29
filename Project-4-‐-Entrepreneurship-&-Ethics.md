# **Ethical Business Plan**

### **Company Name:** TrueMatch

#### **Long-Term Vision Statement**

TrueMatch aims to provide high quality anti-cheat software to ensure all players experience fair competitive gameplay in cutting edge graphics, massive scale, and high production (AAA) first-person shooter (FPS) video games.

#### **Goals**

TrueMatch strives for quality and efficiency, with all efforts supporting the company’s foundational goals: becoming a top choice for anti-cheat software for gaming studios and establishing the industry gold standard. There are many studios that produce a level of anti-cheat software, however all fall short in some manner. Some notable companies are Easy Anti-Cheat and BattleEye, and both are strong competitors within the industry [1]. However, both companies struggle with one common factor, kernel-level monitoring [2]. Kernel-level monitoring leads to performance degradation due to the expensive CPU resource cost, which takes away from necessary resources to properly run a game [2]. Along with performance degradation comes security concerns, due to many anti-cheat software not being open-source [2]. This security concern is important because players are unaware of what exactly the client is scanning which makes data collection and safeguards unclear. TrueMatch aims to improve kernel-level monitoring by research and development to ensure little to no performance degradation which the company hopes will lead to an industry gold standard.

#### **Idea Origination**

TrueMatch originated from market shortcomings and personal frustrations with existing solutions. Present-day systems perform well, but still leave gaps where system performance suffers and false-positives rates rise. As members of the gaming community, our team built TrueMatch from the personal encounters with performance degradation during crucial moments of a competitive game, alongside the ongoing risk of innocent players facing false bans [3][4]. While we recognize the limitations of anti-cheat development, TrueMatch remains committed to researching and deploying the most efficient methodologies possible.

#### **Purpose/Values/Mission**

The company’s objective is to give competitive gamers peace of mind, ensuring their security and system performance remain top priorities. TrueMatch operates on Honesty, Integrity and Transparency (HIT) with players at the heart of the organization. Honesty ensures that player data is securely stored and the risk of a data leak is minimized. Integrity keeps TrueMatch aligned with strict ethical guidelines to optimize performance while maintaining the players trust. Finally, transparency entrusts users that TrueMatch avoids ‘over-monitoring’ their systems by establishing clear telemetry guidelines. Ultimately, TrueMatch maintains these standards to guarantee a secure, seamless gaming experience.

#### **Key Questions**

- How will TrueMatch ensure their system will not leak players data?
- What measures are in place in the event of a data leak?
- How can system performance be guaranteed to not be degraded?
- What is the appeal process for a false ban?
- How will the anti-cheat system be integrated to ensure game developers also follow ethical guidelines?

## **Strategy with Ethical Impacts & Ethical Safeguards**
<div align="center">

### **OKR1**

</div>

- **Objective:** TrueMatch will ship anti-cheat software to the market by successfully integrating with two major gaming studios.
- **Key Result (by the end of year one):**
  - The product will ship with complete API documentation and SDK packaging to allow for seamless integration across two partner studios.

This OKR establishes TrueMatch's foundational market entry and developer adoption strategy. By prioritizing clean integration tools from launch, TrueMatch ensures partner studios can deploy kernel-level protection without introducing instability. This directly addresses how the anti-cheat system will be integrated to ensure game developers also follow ethical guidelines.

**Key Stakeholders**
- **Players:** Competitive gamers who rely on stable game builds without crashes or false flags caused by poor studio integration.
- **Game Studios:** Paying partners who need a fast, reliable integration pipeline to protect game integrity and player retention.
- **Startup - TrueMatch:** Engineering and developer-relations teams responsible for delivering clear documentation, secure SDKs, and enforceable technical boundaries.

#### OKR1: Metric(s) with Experimentation

- **Total Time to First Build:** Measures the total number of hours or days required for a partner studio to import the TrueMatch SDK, utilize API features, and compile a functional build in their environment.
- **API Documentation Usability Score:** Partner developers rate the clarity, completeness, and ease of use of the SDK features and API reference on a 1–10 scale.
- **Error Frequency Rate:** Tracks the total number of build errors or compilation bottlenecks encountered during a partner’s initial SDK implementation.
- **Experiment Details & Evaluation:** TrueMatch will recruit two internal or beta-testing teams to evaluate the initial SDK package and API documentation:
  - **Group A:** Provided with the standard SDK libraries and API documentation to integrate independently.
  - **Group B:** Provided with the same standard SDK package and API documentation, supplemented with interactive code snippets, sample templates, and helper scripts.
  - Each team will be tracked on time to first build and specific documentation or SDK friction points. Comparing both groups will measure toolkit effectiveness and guide refinements prior to full release.

#### OKR1: Ethical Impact

The core ethical impact of developing anti-cheat software is maintaining the balance between competitive gameplay integrity and a player's data privacy and hardware control. Effective anti-cheat software must monitor system memory and background processes to flag malicious third-party software that alters an active game session, which introduces risks of over-monitoring and system vulnerabilities.

In *Van Buren v. United States*, a Georgia police sergeant used his valid credentials to access a department license plate database in exchange for money [5]. The Supreme Court ruled that Van Buren’s actions did not violate the Computer Fraud and Abuse Act (CFAA), framing access as a "gates-up-or-down" inquiry—meaning authorized credentials prevented CFAA liability even though his actions violated internal policy [5]. TrueMatch faces an analogous boundary risk: its "gate" is authorized access to a player's system during an active game session. If scope limits exist only in written policy rather than enforced code, the software could overreach and access unauthorized data. Specific risk scenarios include:
- **False-Positive Bans:** A player running legitimate, non-cheat software is wrongfully flagged and loses access to a purchased game if the studio fails to reverse the ban.
- **Data Breach:** An attacker exploits a client or cloud vulnerability to access stored player identifiers, third-party software lists, or behavioral telemetry.
- **Minor Players:** Minors may install protected games under privacy policies to which they cannot legally consent, creating heightened compliance risks under local data protection laws.

**Stakeholder Risk Assessment**
- **Players:**
  - *Financial (Mid):* No direct payment to TrueMatch, though wrongful bans risk losing access to purchased games and digital libraries.
  - *Privacy (High):* Client scans memory and background processes, transmitting account IDs and telemetry when flagged; risks increase when players are minors.
  - *Conflicting Interest (Mid):* Players want full control and privacy on their hardware while still benefiting from fair, cheat-free matches.
  - *Violation of Rights (Mid):* Mandatory monitoring reduces user control during active gameplay, though strict scope limits mitigate this risk.
- **Game Studios:**
  - *Financial (High):* Widespread false bans or game instability caused by SDK integration can damage revenue, player retention, and brand reputation.
  - *Privacy (Low):* Studios license the software rather than undergoing system monitoring themselves.
  - *Conflicting Interest (High):* Studios must balance player acquisition and retention against strict enforcement of competitive integrity.
  - *Violation of Rights (Low):* Studios retain control over integration and final ban enforcement.
- **Startup - TrueMatch:**
  - *Financial (High):* Revenue depends on studio adoption; security breaches or high false-positive rates could trigger liability claims and lost contracts.
  - *Privacy (Mid):* Mishandling transmitted telemetry could prompt regulatory compliance investigations.
  - *Conflicting Interest (Mid):* Internal tension between engineering teams prioritizing security safeguards and management teams pushing for rapid product release.
  - *Violation of Rights (Low):* TrueMatch’s mandate is to protect player rights, though an insecure release could introduce harm.

#### OKR1: Ethical Safeguards

To eliminate or reduce these ethical impacts, TrueMatch will enforce the following safeguards aligned with the ACM Code of Ethics:

- **Strict Execution Windows and Automatic Deletion:** The TrueMatch client activates only when a protected game session launches and terminates completely when the session ends. In accordance with ACM Principle 1.6 (*Respect privacy*), clear policies will specify what data is collected and how it is used [6]. Transmitted ban reports are automatically deleted from cloud servers after 30 days—or immediately following human review—and local system memory caches are cleared upon server receipt confirmation.
- **Hard-Coded Telemetry Boundaries:** The client is hard-coded to inspect only specific process identifiers and memory signatures linked to known cheat patterns, fulfilling ACM Principle 1.6’s requirement that only the minimum personal information necessary be collected [6]. Personal files, browsing history, and unrelated applications are never scanned.
- **Cross-Functional Team Accountability:**
  - *Core Engineering Team:* Builds the detection engine and minimizes false positives to preserve a fair, stable gaming experience.
  - *Security Engineering Team:* Hardens the client against kernel-level exploits and secures telemetry transmission pipelines.
  - *UI/UX and Technical Writers:* Drafts plain-language user notices and implements clear visual indicators showing when the anti-cheat client is active.
  - *Legal Team:* Verifies ongoing compliance with applicable data protection regulations.
- **Verification and Auditing:** TrueMatch will hire an independent third-party auditing firm annually to stress-test the client for unauthorized monitoring or backdoor vulnerabilities, alongside user privacy surveys and support-ticket tracking.

<div align="center">

### **OKR2**

</div>

- **Objective:** TrueMatch will stop cheaters quickly while ensuring every ban is accurate, clearly explained, and fair.
- **Key Results (by the end of year two):**
  - 95% of confirmed cheaters are banned within 24 hours of initial detection.
  - The wrongful-ban rate remains below 1%.
  - 100% of ban notices state the violation category and provide clear appeal instructions.
  - 90% of ban appeals are answered within 48 hours, and 100% are resolved within three days.

This OKR unites rapid cheat enforcement with procedural fairness and transparency. While fast bans protect honest players and fulfill studio expectations, hasty automated decisions risk wrongful bans that erode player and studio trust. This OKR directly answers TrueMatch's key question regarding how the appeal process works for a false ban.

**Key Stakeholders**
- **Players:** Primarily teens and young adults aged 13–35—often playing on older, budget, or accessibility-assisted PCs—who expect fair treatment and a reliable appeal path.
- **Game Studios:** Paying partners who rely on rapid cheater removal without losing legitimate customers to wrongful bans.
- **TrueMatch Reviewers:** Internal specialists balancing 24-hour enforcement targets against careful, accurate case verification.
- **Regulators:** Agencies enforcing privacy and consumer protection laws such as the California Consumer Privacy Act (CCPA) and COPPA.

#### OKR2: Metric(s) with Experimentation

TrueMatch will evaluate this OKR across four metrics during a three-month pilot with a partner studio from OKR1:

- **Ban Speed Rate:** Measures the percentage of confirmed cheaters banned within 24 hours of first detection using automated detection-to-ban timestamps (Target: ≥ 95%).
- **Wrongful-Ban Rate:** Calculated as `(Incorrect Bans ÷ Reviewed Bans) × 100`. Each month, an independent reviewer not involved in the original decision will audit 500 randomly selected bans, combined with all bans overturned on appeal (Target: < 1%).
- **Explanation and Appeal Coverage:** Monthly audits of 200 random ban notices verify that 100% state the violation category and appeal instructions, while automated timestamps track appeal resolution times (Targets: 100% coverage; 90% answered within 48 hours).
- **Player Fairness Score:** A quarterly survey of 300 players across diverse ages, regions, hardware tiers, and skill levels rates three areas on a 1–10 scale: perceived ban fairness, explanation clarity, and confidence in navigating the appeal process, plus a Yes/No question on whether they know how to appeal (Target: ≥ 85% average score).
- **Experiment Details & Evaluation:** To validate enforcement accuracy on borderline detections (cases below the model's high-confidence threshold), TrueMatch will split borderline cases into two pilot groups:
  - **Group A:** Accounts receive an immediate automated ban identical to high-confidence detections.
  - **Group B:** Accounts receive a temporary match suspension while a human reviewer completes final verification within 24 hours.
  - TrueMatch will compare wrongful-ban rates, appeal reversal rates, and ban turnaround times between both groups. If Group B reduces wrongful bans while meeting the 24-hour window, the tiered review workflow will become the company standard.

#### OKR2: Ethical Impact

The primary ethical tension in OKR2 is that a strict 24-hour enforcement target creates pressure to act on incomplete evidence, risking wrongful bans against innocent players. Real-world incidents demonstrate this hazard: in 2023, Valve warned *Counter-Strike 2* players that enabling AMD’s legitimate Anti-Lag+ driver feature could trigger bans [7], and in 2021, BattlEye and Easy Anti-Cheat wrongfully banned players running standard RGB lighting control software, locking them out of purchased games [4].

A wrongful ban inflicts lasting harm beyond a single match—players can lose paid accounts, cosmetic items, and game libraries, while streamers and esports competitors risk lost income and reputational damage. Algorithmic bias poses an additional risk: players using older hardware, accessibility controllers, or unconventional input configurations may exhibit telemetry patterns that deviate from typical training data, resulting in disproportionate false flags.

Internal reviewers face separate ethical risks. Pressured to meet turnaround targets while inspecting sensitive player records, reviewers could misuse their authorized database access. As illustrated in *Van Buren v. United States*, legal authorization to access a system does not prevent unethical misuse—meaning a reviewer could look up a streamer's account records outside an active case without violating the CFAA unless technical restrictions block it [5]. Finally, ban explanations must balance transparency against security: overly detailed technical disclosures help cheat developers bypass detection, whereas overly vague notices leave innocent players unable to defend themselves.

**Stakeholder Risk Assessment**
- **Players:**
  - *Financial (High):* Wrongful bans forfeit purchased games, in-game skins, and potential streaming or tournament income.
  - *Privacy (Mid):* Human review requires inspecting case-specific telemetry and account logs.
  - *Conflicting Interest (High):* Players demand instant removal of cheaters alongside zero tolerance for false positives.
  - *Violation of Rights (High):* Permanent account termination without clear reasoning or an independent appeal denies fair due process.
- **Game Studios:**
  - *Financial (High):* High wrongful-ban rates drive refund demands, community backlash, and player churn.
  - *Privacy (Low):* Studios receive aggregate enforcement metrics rather than raw player telemetry.
  - *Conflicting Interest (High):* Balancing aggressive anti-cheat enforcement against customer retention.
  - *Violation of Rights (Low):* Studios maintain final authority over account bans and appeals.
- **Startup - TrueMatch:**
  - *Financial (High):* Failing to keep wrongful bans below 1% threatens partner renewals and studio trust.
  - *Privacy (Mid):* Unauthorized internal lookups by reviewers could trigger privacy violations and reputational harm.
  - *Conflicting Interest (Mid):* Tension between meeting 24-hour speed benchmarks and conducting thorough human reviews.
  - *Violation of Rights (Mid):* Unchecked reviewer permissions risk abusing authorized data access.

#### OKR2: Ethical Safeguards

TrueMatch will implement four safeguards aligned with ACM Principles 1.2 (*Avoid harm*), 1.4 (*Be fair and take action not to discriminate*), 1.6 (*Respect privacy*), and 1.7 (*Honor confidentiality*) [6]:

- **Tiered Ban and Temporary Suspension Workflow:** High-confidence detections are processed within 24 hours, whereas borderline cases trigger a temporary suspension pending confirmation by a trained human reviewer within 24 hours. Designed jointly by a machine learning engineer, a privacy lawyer, and a 20-volunteer player advisory panel across diverse ages, regions, and PC tiers, this workflow protects servers immediately without permanently revoking an innocent player's account over a model uncertainty. Effectiveness is tracked via the wrongful-ban rate and 48-hour appeal response rate.
- **Clear Ban Notices and Independent Appeals:** Every ban notice identifies the specific violation category and provides step-by-step appeal instructions without exposing proprietary detection signatures that cheaters could exploit. Every appeal is evaluated by an independent reviewer who had no involvement in the original decision.
- **Pre-Release Fairness and Hardware Compatibility Testing:** Prior to every update, engineers test detection models against accessibility peripherals, older budget PCs, and common background utilities (such as RGB controllers, GPU driver overlays, and mouse/keyboard software) to prevent incidents like those documented in [4] and [7]. TrueMatch maintains a regularly updated allowlist of verified safe software with partner studios and conducts monthly audits of wrongful bans segmented by hardware type and region to retrain models if disparities emerge.
- **Role-Based Reviewer Access and External Audit Logs:** Reviewers can view only anonymized IDs and telemetry strictly tied to their assigned ticket, with every database query automatically logged. An external ethics auditor from a university computer science department or professional body such as the ACM audits a random monthly sample of access logs (Target: zero unresolved violations). Reviewers are evaluated primarily on decision accuracy rather than ticket speed, closing the internal access loophole highlighted by *Van Buren* [5].

<div align="center">

### **OKR3**

</div>

- **Objective:** Players understand and trust what TrueMatch does on their computers.
- **Key Results (by the end of year three):**
  - 85% of surveyed players rate their understanding of what TrueMatch scans and why at 7 or higher out of 10.
  - 100% of data types collected by the client appear on a public, approved data list.
  - The TrueMatch client adds less than 2% CPU overhead during active matches across budget, mid-range, and high-end PCs, verified by independent benchmarks.

This OKR operationalizes informed player consent, transparent telemetry boundaries, and low-overhead performance. Directly supporting TrueMatch's long-term vision of overcoming the two primary drawbacks of kernel-level anti-cheat—system performance degradation and opaque data collection [2]—it answers TrueMatch's key questions on preventing data leaks and preserving system performance while putting the Transparency pillar of HIT into practice.

**Key Stakeholders**
- **Players:** Gamers—including students using budget PCs or shared family computers containing household files—who deserve informed consent and smooth gameplay.
- **Game Studios:** Partner studios whose brand reputation and player retention depend on players trusting the bundled anti-cheat software.
- **Regulators:** Authorities enforcing youth and consumer data privacy frameworks such as COPPA in the United States and GDPR in Europe.

#### OKR3: Metric(s) with Experimentation

TrueMatch will measure this OKR across three metrics and a controlled onboarding experiment:

- **Player Understanding Score:** Quarterly surveys administered within one week of installation measure the percentage of players rating their understanding of TrueMatch’s scanning behavior at 7 or higher on a 1–10 scale (Target: ≥ 85%; any age bracket scoring below 75% triggers a mandatory UX review). Each quarterly sample includes approximately 300 players aged 13–17 (with parental consent), 305 players aged 18–24, and 350 players aged 25+, asking:
  1. *On a scale of 1 to 10, how well do you understand what this anti-cheat software scans on your computer?*
  2. *Do you know that the anti-cheat software only runs while the game is open? (Yes / No)*
  3. *On a scale of 1 to 10, how comfortable are you having this software installed?*
  4. *Have you considered uninstalling the game because of our anti-cheat software? (Yes / No)*
- **Data Scope Compliance Rate:** Prior to every client release, an independent cybersecurity firm inspects all network traffic from the updated build and compares every transmitted data type against TrueMatch’s public approved data list (Target: 100%; any release transmitting unlisted data is blocked until resolved).
- **Performance Overhead Benchmark:** Before each release, an independent testing lab measures CPU utilization and frame rates with and without the TrueMatch client active across standardized budget, mid-range, and high-end test PCs, publishing the results publicly (Target: < 2% added CPU usage).
- **Experiment Details & Evaluation:** TrueMatch will run a three-month A/B onboarding experiment inside one partner game:
  - **Group A:** Sees a standard software installation prompt.
  - **Group B:** Sees a concise, plain-language permission screen detailing what is scanned, when the client runs, and what data is transmitted to TrueMatch servers.
  - Both groups complete an identical comprehension quiz after installation. If Group B achieves significantly higher comprehension (Target: ≥ 85% correct responses), the plain-language screen will be deployed across all supported titles.

#### OKR3: Ethical Impact

The central ethical issue in OKR3 is that effective anti-cheat detection requires deep kernel-level privileges, creating the capability to access far more than cheat signatures—including personal documents, full lists of installed programs, or browsing activity. Because kernel-level anti-cheat clients are closed-source, players cannot independently inspect the code, and any security flaw at the kernel level exposes players to severe compromise.

Uninformed consent compounds this risk. Most players click "Accept" on dense legal agreements without reading them. This vulnerability is especially acute for minors: for example, if a 15-year-old installs a game on a shared family PC and clicks through a standard EULA, an overly broad client could access parents' financial or personal files without valid parental consent. If TrueMatch servers were subsequently breached, exposing unnecessary personal data would harm thousands of households and damage both TrueMatch and its partner studios.

*Van Buren v. United States* underscores why legal authorization alone does not protect users: because the player technically authorized installation, collecting excessive telemetry might not violate the CFAA, yet it remains deeply unethical [5]. Finally, system performance carries an ethical fairness dimension. Kernel-level monitoring that consumes heavy CPU cycles causes frame drops and input stutter [2][3], disproportionately penalizing younger and lower-income players on budget hardware and placing them at an unfair competitive disadvantage.

**Stakeholder Risk Assessment**
- **Players:**
  - *Financial (Low):* No direct cost, though severe performance overhead can degrade hardware usability.
  - *Privacy (High):* Kernel-level access on shared or personal PCs creates high exposure if telemetry is over-collected or breached, particularly for minors.
  - *Conflicting Interest (High):* Players want cheat-free matches without sacrificing system speed or household data privacy.
  - *Violation of Rights (High):* Dense legal agreements obscure true system access, undermining meaningful informed consent.
- **Game Studios:**
  - *Financial (High):* Player boycotts over invasive anti-cheat permissions or frame-rate drops directly reduce game sales and active player counts.
  - *Privacy (Low):* Studios do not directly store raw player kernel telemetry.
  - *Conflicting Interest (Mid):* Studios want strong cheat prevention without triggering community pushback over kernel access.
  - *Violation of Rights (Low):* Studios rely on TrueMatch’s compliance certifications to meet platform and regulatory rules.
- **Startup - TrueMatch:**
  - *Financial (High):* Non-compliance with GDPR/COPPA or high CPU overhead would disqualify TrueMatch from major AAA studio contracts.
  - *Privacy (High):* Collecting unlisted data or suffering a telemetry breach carries severe regulatory fines and loss of trust.
  - *Conflicting Interest (Mid):* Balancing deeper detection visibility against strict data minimization and a < 2% CPU budget.
  - *Violation of Rights (Low):* Enforcing code-level boundaries prevents unauthorized overreach.

#### OKR3: Ethical Safeguards

TrueMatch will enforce four safeguards grounded in ACM Principles 1.6 (*Respect privacy*—collecting only the minimum necessary personal data) and 2.8 (*Access computing and communication resources only when authorized*—recognizing that technical capability does not equal ethical authorization) [6]:

- **Plain-Language Pre-Installation Permission Screen:** Before installation, players see a concise, plain-language summary explaining what the client scans, when it runs, and what data leaves their device, alongside a simplified youth notice and a direct parental-information link for players under 18. Co-designed by a UI designer, a privacy lawyer, and a 15-player advisory group across age brackets, its effectiveness is measured via the post-install comprehension quiz (Target: ≥ 85% correct).
- **Public Approved Data List and Annual Transparency Reports:** The client is restricted strictly to data types published on TrueMatch’s public approved list. An independent cybersecurity firm verifies compliance before every update, and TrueMatch publishes annual transparency reports detailing collected data categories, retention timelines, audit findings, and benchmark results. Effectiveness is measured via the 100% Data Scope Compliance rate and a year-over-year reduction in audit findings.
- **Code-Enforced Execution and Scope Boundaries:** Rather than relying solely on policy promises, the client is hard-coded to launch only when a protected game opens, terminate completely when the game closes, and inspect only memory and processes tied to known cheat signatures—never personal files or browsing history. Lightweight checks run locally on the player's PC, and flagged cloud reports are deleted within 30 days unless frozen for an active appeal, enforcing *Van Buren’s* "gate" directly in software architecture [5].
- **Independent Penetration Testing, Bug Bounty, and CPU Gating:** TrueMatch will fund annual third-party penetration tests and maintain a public bug bounty program to catch kernel or transmission vulnerabilities before attackers can exploit them. Additionally, any build exceeding the 2% CPU overhead ceiling on budget test hardware is blocked from release so players on older PCs are never competitively disadvantaged.

## **Cultural Policy**

#### **Core Values**
TrueMatch's goal is to be viewed by its customers and the public as a company that prioritizes its players first and makes decisions that can be trusted by its community.TrueMatch's values are built on Honesty, Integrity, and Transparency(HIT). Among the values that guide TrueMatch, Honesty is part of the core foundation that supports our company. It allows TrueMatch to be transparent about the functionality of its software and the data it collects from its users. In addition, our employees are expected to prioritize the players' information, report mistakes quickly, and to never hide a security problem to protect the reputation of the company. Another core foundation of Truematch is Integrity, which prevents this company from straying off course. It allows Truematch to follow strict ethical guidelines even when no one is watching. If a decision were to be made where it would improve performance or speed at the cost of the players' trust, for instance, scanning more of a player’s system than is necessary. We expect our employees to prioritize the trust of the players over the decision. The final core that builds the foundation that TrueMatch is built upon is Transparency, where we demonstrate what our software monitors and why. It also gives the employees the chance to explain telemetry guidelines in layman’s terms to players and studios. In addition, coworkers share the reasoning behind their decisions amongst each other. The core foundation that TrueMatch is built on shapes a community where people feel responsible for the player who relies on our company.


#### **Motivation**
Truematch strives to work in an environment where people are curious, speak up, and take pride in solving hard technical problems, for instance, making kernel-level monitoring run with little to no performance loss. We want to encourage open discussion of false bans and mistakes, careful testing before releasing updates, and reasonable deadlines so engineers can do careful work. We also love hearing from gamers themselves, because many of us have felt the frustration of lag in a competitive match or of an unfair ban.

Truematch fears a company culture that rushes, hides problems, or treats players as data instead of people. We are cautious about over-monitoring and unclear data collection that can make players distrust other anti-cheat tools, as well as the data leaks that can follow. This company tries to avoid being a blame-focused workplace where employees hide mistakes and face pressure to hit targets, which leads to careless decisions about bans. To avoid these outcomes, we will use clear telemetry rules, limit access to player data, and reward employees who report problems early. These concerns and passions drive us to work carefully, openly, and with the players at the center.

#### **Summary**

### **Ethics Policy**
- Core Items
- Board

### **YouTube Link**
- [Link_Empty_Right_Now]()

### **References**
- [1] [Anti-Cheat Software Market Size, Growth, Share, & Analysis Report - 2033](https://datahorizzonresearch.com/anti-cheat-software-market-47917)
- [2] [Kernel-Level Anti-Cheat: Performance Trade-offs and Security Risks Most Players Ignore | by Vinit K | Medium](https://medium.com/@becojok747/kernel-level-anti-cheat-performance-trade-offs-and-security-risks-most-players-ignore-1ad6dfab326c)
- [3] Joltfly. 2025. Reduce Anti-Cheat Input Lag & Stutter: Ultimate FPS Guide. (December 2025). Retrieved November 7, 2026 from https://joltfly.com/reduce-anti-cheat-input-lag-stutter-ultimate-fps-guide/
- [4] Igor Wallossek. 2021. Battleye and Easy Anti-Cheat: RGB control software causes bans and account suspensions again, bought games worthless. (April 2021). Retrieved November 7, 2026 from [https://www.igorslab.de/en/battleye-and-easy-anti-cheat-rgb-control-software-causes-anew-bans-and-accounts-blocks-that-make-games-worthless/](https://www.igorslab.de/en/battleye-and-easy-anti-cheat-rgb-control-software-causes-anew-bans-and-accounts-blocks-that-make-games-worthless/)
- [5] Van Buren v. United States. 2021. 593 U.S. 374. Supreme Court of the United States. Retrieved November 12, 2026 from https://www.law.cornell.edu/supremecourt/text/19-783
- [6] Association for Computing Machinery. 2018. ACM Code of Ethics and Professional Conduct. Retrieved November 12, 2026 from https://www.acm.org/code-of-ethics
- [7] Jay Peters. 2023. Valve warns Counter-Strike 2 players that AMD's Anti-Lag+ feature could get them banned. The Verge (October 2023). Retrieved November 12, 2026 from https://www.theverge.com/2023/10/13/23916091/valve-counter-strike-2-amd-anti-lag-plus-vac-ban