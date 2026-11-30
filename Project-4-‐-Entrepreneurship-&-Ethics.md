# **Entrepreneurship & Ethics**
#### **By Hassan Akhar Abdul Qayyum, Julio Reyes, Shasang Lama, Alex Subuyuj**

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

* How will TrueMatch ensure their system will not leak players data?
* What measures are in place in the event of a data leak?
* How can system performance be guaranteed to not be degraded?
* What is the appeal process for a false ban?
* How will the anti-cheat system be integrated to ensure game developers also follow ethical guidelines?

## **Strategy with Ethical Impacts & Ethical Safeguards**

### **OKR1**

* **Objective:** TrueMatch will ship anti-cheat software to the market by successfully integrating with two major gaming studios.
* **Key Result (by the end of year one):**
  * The product will ship with complete API documentation and SDK packaging to allow for seamless integration across two partner studios.

This OKR sets up TrueMatch's launch and studio adoption plan. By giving studios clean tools from the start, TrueMatch makes sure they can add kernel-level protection without causing game crashes or instability. This directly answers our key question about how the anti-cheat system will be integrated so game developers also follow ethical guidelines.

**Key Stakeholders**

* **Players:** Competitive gamers who rely on stable game builds without crashes or false bans caused by poor studio integration.
* **Game Studios:** Paying partners who need a fast and reliable setup process to protect fair play and keep their players.
* **Startup - TrueMatch:** Engineering and support teams responsible for building clear documentation, secure SDKs, and strict technical limits.

#### OKR1: Metric(s) with Experimentation

* **Total Time to First Build:** Measures the total number of hours or days it takes a partner studio to import the TrueMatch SDK, use API features, and compile a working build in their environment.
* **API Documentation Usability Score:** Partner developers will rate the clarity, completeness, and ease of use of the SDK features and API reference on a 1 to 10 scale.
* **Error Frequency Rate:** Tracks the total number of build errors or compilation bottlenecks during a partner’s initial SDK setup.
* **Experiment Details and Evaluation:** TrueMatch will seek two internal or beta-testing companies to try the initial SDK package and API documentation:
  * **Team 1:** Provided with the standard SDK libraries and API documentation to integrate on their own.
  * **Team 2:** Provided with the same standard SDK package and API documentation, plus interactive code snippets, sample templates, and helper scripts.
  * Each team will be tracked on the time it takes to complete a first build and where the documentation or SDK caused errors. Comparing both teams will show how effective the toolkit is and help TrueMatch fix issues before full release.

#### OKR1: Ethical Impact

The core ethical impact of developing anti-cheat software is the delicate balance between gameplay integrity and data privacy and control of one’s own hardware. Effective anti-cheat software must monitor system memory and background processes in order to flag any malicious third-party software that may alter the current game session. This kind of monitoring raises the risk of surveillance and system vulnerabilities.

In *Van Buren v. United States*, a Georgia police sergeant used his valid credentials to access the police department license plate database and exchange information for money [5]. The Supreme Court ruled that Van Buren’s actions did not violate the Computer Fraud and Abuse Act (CFAA) and described it as a "gates-up-or-down" lookup [5]. Because Van Buren had valid credentials to the database, he technically did not violate the CFAA even though he violated internal policies. TrueMatch faces a similar risk. TrueMatch’s "gate" is its access to a personal computer to monitor specific patterns during an active game session. If access limits are only written in a policy and not enforced in code, the software could go past its main purpose and access unauthorized data. Specific risk scenarios include:

* **False-Positive Bans:** If a player uses legitimate, non-cheat software and gets banned, they lose access to a game they paid for if the studio does not reverse the ban.
* **Data Breach:** If an attacker finds a flaw in the client and accesses cloud servers that hold player information, lists of third-party software, and behavior telemetry.
* **Minor Players:** There is a risk that minor’s data is collected under privacy policies they cannot legally consent to, raising major concerns under local data protection laws.

**Stakeholder Risk Assessment**

* **Players:**
  * *Financial (Mid):* No direct payment to TrueMatch, but false bans could mean losing their purchased games if studios do not reverse wrongful bans.
  * *Privacy (High):* Software scans memory and background processes on players' computers, and if a report is made, it carries account IDs and telemetry. Risks are even higher for minor players.
  * *Conflicting Interest (Mid):* Players want privacy and control over their PC, while TrueMatch needs visibility to keep matches fair, which also benefits players.
  * *Violation of Rights (Mid):* TrueMatch requires monitoring to play, so players have less control over their systems during an active match. Limiting what and when the software scans lowers this risk.
* **Game Studios:**
  * *Financial (High):* A large number of false bans or game instability caused by integration can lead to lost revenue, player drop-off, and brand damage.
  * *Privacy (Low):* Studios buy the software and do not get monitored themselves, so data privacy is not a concern for them.
  * *Conflicting Interest (High):* Studios must balance keeping and attracting players while also enforcing strict monitoring for fair gameplay.
  * *Violation of Rights (Low):* Control over integration and final ban decisions stays with the studios, making violation risk low.
* **Startup - TrueMatch:**
  * *Financial (High):* Revenue depends on studio adoption. A security breach or high false-positive bans could result in liability claims and lost contracts.
  * *Privacy (Mid):* The company mainly processes data rather than monitoring players directly, though mishandling data could lead to compliance investigations.
  * *Conflicting Interest (Mid):* Internal tension between engineering teams building security safeguards and management teams pushing for a fast product release.
  * *Violation of Rights (Low):* The company’s role is to protect player rights, though a vulnerable product could cause harm.

#### OKR1: Ethical Safeguards

To remove or reduce these ethical impacts, TrueMatch will put the following safeguards in place:

* **Strict Monitoring Execution and Automatic Deletion:** The TrueMatch anti-cheat client will turn on only when a protected game session starts and will completely shut down all processes when the player closes the game. Following ACM Code 1.6 (*Respect privacy*), clear policies will explain what data is collected and how it is used [6]. Ban reports sent to cloud servers will automatically delete after 30 days or right after a human reviewer finishes checking them, and local system memory will be cleared once the server confirms receipt.
* **Strict Telemetry Monitoring:** TrueMatch software will be hard-coded to collect only specific process IDs and memory patterns tied to known cheats, matching ACM 1.6’s rule that only the minimum amount of personal information necessary should be collected [6]. Personal files, web history, and unrelated apps will never be monitored.
* **Team Responsibilities:**
  * *Main Engineering Team:* Builds the core anti-cheat product and keeps false positives low for a fair and smooth gaming experience.
  * *Security Engineering Team:* Strengthens the client against kernel-level attacks and builds secure data transmission pipelines.
  * *UI/UX and Technical Writers:* Creates clear user agreements and clear visual indicators showing players when the anti-cheat software is active.
  * *Legal Team:* Makes sure the product and company follow all data protection laws.
* **Verification and Audits:** TrueMatch will hire third-party audit companies every year to stress-test the product for unauthorized monitoring or backdoor flaws, alongside player surveys and privacy support-ticket tracking.

### **OKR2**

* **Objective:** TrueMatch will stop cheaters quickly while making sure every ban is accurate, explained, and fair.
* **Key Results (by the end of year two):**
  * 95% of confirmed cheaters are banned within 24 hours of being detected.
  * The wrongful-ban rate stays below 1%.
  * 100% of ban notices explain the violation category and how to appeal the ban.
  * 90% of appeals are answered within 48 hours, and 100% are resolved within three days.

This OKR brings together banning cheaters quickly and keeping the process transparent and fair. Speed and fairness have to be managed at the same time. Fast bans protect honest players and satisfy the studios paying us, but a fast wrongful ban can ruin trust between the gaming studio and TrueMatch. This OKR directly answers our key question: "What is the appeal process for a false ban?"

**Key Stakeholders**

* **Players:** Mainly teens and young adults between 13 and 35 who often use older, budget, or accessibility-assisted PCs and want fair treatment and a clear appeal process.
* **Game Studios:** Paying partners who want cheaters removed quickly without losing honest customers to false bans.
* **TrueMatch Reviewers:** Staff members who review cases and balance 24-hour speed goals against careful decisions.
* **Regulators:** Agencies that enforce privacy and consumer laws like the California Consumer Privacy Act (CCPA) and COPPA.

#### OKR2: Metric(s) with Experimentation

TrueMatch will measure this OKR with four metrics over three months with a partner studio from OKR1:

* **Ban Speed Rate:** Measures the percentage of actual cheaters banned within 24 hours of first detection. Every detection and ban timestamp is recorded automatically and checked each week (Target: 95% or higher).
* **Wrongful-Ban Rate:** Calculated as `(Incorrect Bans ÷ Reviewed Bans) × 100`. Each month, a reviewer who was not involved in the original decision will re-check 500 randomly selected bans, and any bans overturned on appeal are added to the count (Target: below 1%).
* **Explanation and Appeal Coverage:** Each month, TrueMatch will audit 200 random ban notices to verify that 100% state the violation reason and appeal instructions. Automatic timestamps will track how long each appeal takes to resolve (Targets: 100% coverage; 90% answered within 48 hours).
* **Player Fairness Score:** A quarterly survey of 300 players across different ages, regions, PC types, and skill levels will rate three items from 1 to 10: how fair TrueMatch’s bans are, how clearly bans are explained, and how confident they feel about using the appeal process. They will also answer Yes or No on whether they know how to appeal. The three ratings are averaged into a percentage (Target: 85% or higher), and the Yes/No answers are tracked separately.
* **Experiment Details and Evaluation:** To test our enforcement setup on borderline cases (where the detection model is not fully confident), TrueMatch will split borderline cases into two pilot groups:
  * **Group A:** Accounts are banned automatically in the same way as high-confidence cases.
  * **Group B:** Accounts get a temporary suspension while a human reviewer confirms the decision within 24 hours.
  * TrueMatch will compare the wrongful-ban rates, appeal reversal rates, and ban speeds of both groups. If Group B lowers wrongful bans while still meeting the 24-hour target, this tiered review process will become our standard.

#### OKR2: Ethical Impact

The main ethical issue with OKR2 is that a 24-hour ban target creates pressure to act on incomplete information. When a deadline is close, reviewers or automated systems might skip careful checks, and innocent players pay the price. This risk is real. In 2023, Valve warned *Counter-Strike 2* players that AMD’s Anti-Lag+ graphics feature could get them banned even though it was legitimate driver software [7]. In 2021, players were banned by BattlEye and Easy Anti-Cheat because of an RGB lighting control app, locking them out of games they paid for [4]. TrueMatch must avoid making these same mistakes.

A wrongful ban hurts more than a single match. Players can lose their accounts, skins, and anything else they paid for, while streamers or esports players can lose income and their reputation. Bias is another concern. Players with older PCs, accessibility controllers, or unusual playstyles can look suspicious to an anti-cheat trained on typical player behavior, causing some groups to be banned wrongfully more often than others.

Reviewers also face conflicts of interest. They are pressured to decide quickly while checking carefully, and they need access to player data to do their job. *Van Buren v. United States* shows why that access is risky [5]. A police sergeant used his official access to a license plate database to look up records for money, and the Supreme Court ruled this did not violate the CFAA because he had permission to access the database [5]. In the same way, TrueMatch reviewers could look up a streamer's personal info outside of an active case unless the system blocks them from doing so. Finally, transparency creates a difficult balance: explaining bans in too much detail could teach cheaters how to bypass detection, while vague explanations leave innocent players with no way to defend themselves.

**Stakeholder Risk Assessment**

* **Players:**
  * *Financial (High):* Wrongful bans can cost players purchased games, skins, and streaming or tournament income.
  * *Privacy (Mid):* Human review requires looking at case-specific telemetry and account logs.
  * *Conflicting Interest (High):* Players want cheaters removed immediately while also expecting zero false bans.
  * *Violation of Rights (High):* Permanent bans without a clear reason or fair appeal deny players due process.
* **Game Studios:**
  * *Financial (High):* High false-ban rates lead to refund requests, player backlash, and lost players.
  * *Privacy (Low):* Studios see overall ban reports rather than raw player system data.
  * *Conflicting Interest (High):* Balancing strict cheat enforcement against keeping paying players happy.
  * *Violation of Rights (Low):* Studios keep final control over account bans and appeals.
* **Startup - TrueMatch:**
  * *Financial (High):* Failing to keep wrongful bans below 1% risks losing studio contracts and trust.
  * *Privacy (Mid):* Unauthorized internal lookups by reviewers could lead to privacy violations and bad press.
  * *Conflicting Interest (Mid):* Pressure between hitting 24-hour ban targets and taking time for careful human review.
  * *Violation of Rights (Mid):* Giving reviewers unchecked data access risks misuse of internal tools.

#### OKR2: Ethical Safeguards

TrueMatch will put four safeguards in place following ACM Code of Ethics principles: avoid harm (1.2), be fair and take action not to discriminate (1.4), respect privacy (1.6), and honor confidentiality (1.7) [6]:

* **Tiered Ban and Temporary Suspension Process:** When the model has high confidence, the account is banned within 24 hours. When a case is borderline, the account gets a temporary suspension instead, and a trained human reviewer must make the final call within 24 hours. This process will be designed by a machine learning engineer, a privacy lawyer, and a player advisory panel of about 20 volunteers across different ages, regions, and PC types. It keeps cheaters out of matches without permanently taking away an innocent player's account over a model mistake, and its success is measured through the wrongful-ban rate and 48-hour appeal response rate.
* **Clear Explanations and Independent Appeals:** Every ban notice will state the violation category and explain how to appeal without revealing exact detection methods that cheaters could exploit. Every appeal will be reviewed by someone who was not involved in the original decision.
* **Fairness Testing Before Every Update:** Engineers will test detection updates against accessibility tools, older PCs, and common background software (such as RGB controllers, graphics drivers, and mouse or keyboard apps) to prevent mistakes like those in [4] and [7]. TrueMatch will maintain a regularly updated allowlist of safe software with partner studios and run monthly audits of wrongful bans by hardware type and region to retrain the model if any group is affected unfairly.
* **Limited Reviewer Access with Audit Logs:** Reviewers will only see data tied to their assigned case, player names will be replaced with anonymous IDs, and every lookup will be logged automatically. An outside ethics auditor from a university computer science department or a group like the ACM will review a random sample of logs each month (Target: zero unresolved violations). Reviewers will also be graded on accuracy rather than speed alone, closing the internal access gap seen in *Van Buren* [5].

### **OKR3**

* **Objective:** Players trust what TrueMatch does on their computers.
* **Key Result (by the end of year three):**
  * 85% of surveyed players rate their understanding of what TrueMatch scans and why at 7 or higher out of 10.
  * 100% of the data types the client collects appear on a public approved data list.
  * The TrueMatch client adds less than 2% CPU usage during matches on budget, mid-range, and high-end PCs, verified by independent benchmarks.

This OKR focuses on player consent, clear data limits, and low system impact. It directly supports our long-term vision of solving the two biggest problems with kernel-level anti-cheat: performance loss and unclear data collection [2]. TrueMatch needs deep access to catch advanced cheats, and players will only accept that access if they understand and trust it. This OKR answers our key questions about stopping data leaks and avoiding performance drops while putting the Transparency part of our HIT values into action.

**Key Stakeholders**

* **Players:** Gamers, including students using budget PCs or shared family computers that hold parents' files, who deserve clear consent and smooth gameplay.
* **Game Studios:** Partner studios whose reputation and player retention depend on players trusting the anti-cheat software included with their game.
* **Regulators:** Agencies enforcing privacy laws like COPPA in the U.S. and GDPR in Europe that limit what data can be collected, especially from minors.

#### OKR3: Metric(s) with Experimentation

TrueMatch will measure this OKR with three metrics and an onboarding experiment:

* **Player Understanding Score:** Measures the percentage of surveyed players who rate their understanding of the software at 7 or higher on a 10-point scale within one week of installation (Target: 85% or higher; any age group scoring below 75% triggers an investigation). Each quarterly sample includes about 300 players aged 13 to 17 (surveyed with parental consent), 305 players aged 18 to 24, and 350 players aged 25 and older so younger players are properly represented. The survey asks:
  1. *On a scale of 1 to 10, how much do you understand what this anti-cheat software scans on your computer?*
  2. *Do you know that the anti-cheat software only runs while the game is open? (Yes or No)*
  3. *On a scale of 1 to 10, how comfortable are you having this software installed?*
  4. *Have you considered uninstalling the game because of our anti-cheat software? (Yes or No)*
* **Data Scope Compliance:** Before every release, an independent cybersecurity firm will run the updated client, inspect all network traffic, and compare every collected data type against TrueMatch’s public approved data list (Target: 100%; any update collecting unlisted data will be held back until fixed).
* **Performance Overhead:** Before each release, an independent lab will measure CPU usage and frame rates with and without the TrueMatch client on three test PCs: budget, mid-range, and high-end. Results will be published publicly (Target: less than 2% added CPU usage).
* **Experiment Details and Evaluation:** To test how well players understand our software, TrueMatch will run a three-month experiment in one partner game:
  * **Group A:** Sees a standard installation agreement screen.
  * **Group B:** Sees a short, plain-language screen explaining what is scanned, when the software runs, and what data is sent to our servers.
  * Both groups will take the same quiz after installation. If Group B scores higher and reaches at least 85% correct answers, the plain-language screen will be rolled out to every game.

#### OKR3: Ethical Impact

The main ethical issue with OKR3 is that anti-cheat software needs deep kernel-level access to catch advanced cheats. Once installed, a client with this access could collect more than it needs, such as personal files, full lists of installed programs, or browsing activity. Because most anti-cheat software is closed-source, players cannot verify what it scans, and any security flaw at the kernel level makes players vulnerable to attackers.

Consent is another major problem. Players technically agree to install the software, but most click "Accept" without reading long legal terms, meaning their consent is not truly informed. This is especially serious for minors. For example, if a 15-year-old installs a new game on a shared family computer and clicks accept without reading, an overly broad client could scan parents' documents or banking software without their permission. If TrueMatch servers were ever breached, leaking personal data that never needed to be collected would harm thousands of players and damage both TrueMatch and the partner studio.

*Van Buren v. United States* shows why the law alone will not protect players [5]. Because players authorize installation, collecting more data than necessary may not violate the CFAA, yet it is still deeply unethical [5]. Finally, system performance is an ethical issue. Kernel-level anti-cheats that use heavy CPU resources cause lag and stutter [2][3], hitting younger and lower-income players on budget PCs the hardest and putting them at an unfair competitive disadvantage.

**Stakeholder Risk Assessment**

* **Players:**
  * *Financial (Low):* No direct purchase cost, though high CPU overhead can reduce hardware performance.
  * *Privacy (High):* Kernel-level access on personal or shared family PCs creates high risk if extra data is collected or breached, especially for minors.
  * *Conflicting Interest (High):* Players want cheat-free matches without losing frame rates or household privacy.
  * *Violation of Rights (High):* Long legal agreements hide what the software actually scans, undermining informed consent.
* **Game Studios:**
  * *Financial (High):* Player backlash over invasive permissions or game lag directly hurts game sales and player counts.
  * *Privacy (Low):* Studios do not directly store raw player system telemetry.
  * *Conflicting Interest (Mid):* Studios want strong cheat protection without upsetting their player base over kernel access.
  * *Violation of Rights (Low):* Studios rely on TrueMatch’s independent audits to meet platform and legal standards.
* **Startup - TrueMatch:**
  * *Financial (High):* Failing COPPA/GDPR rules or missing the 2% CPU limit would prevent AAA studios from adopting TrueMatch.
  * *Privacy (High):* Collecting unlisted data or suffering a data breach carries heavy fines and loss of trust.
  * *Conflicting Interest (Mid):* Balancing deep cheat detection against strict data limits and a 2% CPU cap.
  * *Violation of Rights (Low):* Enforcing limits directly in code stops unauthorized overreach.

#### OKR3: Ethical Safeguards

These safeguards follow ACM Principle 1.6 (only the minimum personal information necessary should be collected) and Principle 2.8 (having technical access to a system does not mean someone is authorized to use it) [6]:

* **Plain-Language Permission Screen Before Installation:** Instead of a long legal agreement, players see a short screen explaining what the software scans, when it runs, and what data is sent to TrueMatch servers. Players under 18 see a simpler version with a link for parents to view the same details. Designed by a UI designer, a privacy lawyer, and an advisory group of at least 15 players across different ages, its success is measured by the post-install quiz (Target: 85% correct answers).
* **Public Approved Data List with Independent Audits:** The client can only collect data types listed on TrueMatch’s public approved list. An independent security firm checks every update, and TrueMatch publishes yearly transparency reports covering collected data, retention periods, audit issues found, and performance benchmarks. Effectiveness is tracked through the 100% Data Scope Compliance metric and seeing audit issues decrease each year.
* **Enforcing Limits in Code, Not Just Policy:** The client starts only when a protected game opens and shuts down completely when the game closes. It is hard-coded to inspect only processes and memory linked to known cheat patterns, never personal files or browsing history. Basic detection runs locally on the player's PC, and flagged reports are deleted after 30 days unless an appeal is open. Building these limits into the software ensures the "gate" from *Van Buren* is enforced by code rather than a promise [5].
* **Penetration Testing, Bug Bounty, and CPU Benchmark Gate:** TrueMatch will hire a third-party firm for yearly penetration testing and run a bug bounty program so vulnerabilities are found before attackers can exploit them. Every release must also pass the under-2% CPU benchmark on budget hardware so players with older PCs are never left at a disadvantage.

## **Cultural Policy**

#### **Core Values**
TrueMatch's goal is to be viewed by its customers and the public as a company that prioritizes its players first and makes decisions that can be trusted by its community. TrueMatch's values are built on Honesty, Integrity, and Transparency (HIT). Among the values that guide TrueMatch, Honesty is part of the core foundation that supports our company. It allows TrueMatch to be transparent about the functionality of its software and the data it collects from its users. In addition, our employees are expected to prioritize the players' information, report mistakes quickly, and to never hide a security problem to protect the reputation of the company. Another core foundation of TrueMatch is Integrity, which prevents this company from straying off course. It allows TrueMatch to follow strict ethical guidelines even when no one is watching. If a decision were to be made where it would improve performance or speed at the cost of the players' trust, for instance, scanning more of a player’s system than is necessary, we expect our employees to prioritize the trust of the players over the decision. The final core that builds the foundation that TrueMatch is built upon is Transparency, where we demonstrate what our software monitors and why. It also gives the employees the chance to explain telemetry guidelines in layman’s terms to players and studios. In addition, coworkers share the reasoning behind their decisions amongst each other. The core foundation that TrueMatch is built on shapes a community where people feel responsible for the player who relies on our company.

#### **Motivation**
TrueMatch strives to work in an environment where people are curious, speak up, and take pride in solving hard technical problems, for instance, making kernel-level monitoring run with little to no performance loss. We want to encourage open discussion of false bans and mistakes, careful testing before releasing updates, and reasonable deadlines so engineers can do careful work. We also love hearing from gamers themselves, because many of us have felt the frustration of lag in a competitive match or of an unfair ban.

TrueMatch fears a company culture that rushes, hides problems, or treats players as data instead of people. We are cautious about over-monitoring and unclear data collection that can make players distrust other anti-cheat tools, as well as the data leaks that can follow. This company tries to avoid being a blame-focused workplace where employees hide mistakes and face pressure to hit targets, which leads to careless decisions about bans. To avoid these outcomes, we will use clear telemetry rules, limit access to player data, and reward employees who report problems early. These concerns and passions drive us to work carefully, openly, and with the players at the center.

#### **Summary**

1. Honesty
2. Integrity
3. Transparency
4. Players first

## **Ethics Policy**
### **Core Items**

At TrueMatch, our goal is to develop anti-cheat software that keeps competitive gaming fair without compromising players’ privacy, security, or gaming experience. To achieve this, our company will follow several ethical principles that guide our decisions and software development.

#### **Privacy and Data Protection**

TrueMatch will respect players’ privacy by collecting only the information necessary to detect cheating. Since our software uses kernel-level monitoring, we understand that players may be concerned about what information we can access. We will not collect unrelated personal information, and any collected data will be securely protected. Players should feel safe using our software without worrying about their private information being exposed.

#### **Fairness and Accurate Detection**

Our purpose is to prevent cheating, but we also have a responsibility to protect innocent players. TrueMatch will carefully test its detection systems to reduce false bans. Players who believe they were unfairly banned will have the opportunity to appeal their cases. We believe accuracy is more important than simply banning large numbers of players because wrongful bans can ruin someone’s gaming experience.

#### **Transparency and Accountability**

TrueMatch will be honest about how our software operates and what information it collects. Players deserve to understand what they are installing on their computers. However, we will not reveal technical details that could help cheaters bypass our systems. If our company makes mistakes, we will acknowledge them and take steps to fix them rather than hiding the problem.

#### **Security and Responsible Development**

Because kernel-level software has significant access to a computer, security is extremely important. Our developers will regularly test the software for vulnerabilities and address security issues quickly. We will also encourage security researchers to report potential problems. Protecting players’ computers will always be a priority when developing new features.

#### **Performance and User Experience**

One of TrueMatch’s main goals is to improve the performance of anti-cheat software. We will work to minimize CPU and memory usage so our software does not unnecessarily slow down games. Before releasing updates, we will test their impact on performance. Players should be able to enjoy smooth gameplay while remaining protected from cheaters.

#### **Employee Responsibility**

TrueMatch employees will be expected to follow ethical standards when developing and managing our technology. We will encourage employees to report security concerns and unethical decisions without fear of punishment. Management will also be responsible for making sure the company follows its ethical commitments. We believe responsible employees are necessary for building a trustworthy company.

### **Board**

TrueMatch would establish an Ethics Board consisting of three individuals with experience in cybersecurity, privacy, and gaming technology. Their knowledge would help our company make responsible decisions while balancing security, fairness, and performance.

**Bruce Schneier**

Bruce Schneier is a cybersecurity expert and author who has spent decades researching computer security, privacy, and the effects of technology on society. I would select him because TrueMatch’s kernel-level monitoring raises important privacy and security concerns. His expertise would help our company determine how much computer access is necessary to detect cheating without violating players’ privacy. He would also help ensure that our security decisions protect users rather than create additional risks.

**Katie Moussouris**

Katie Moussouris is a cybersecurity expert known for her work with vulnerability disclosure and bug bounty programs. She has helped major technology organizations improve how they identify and address security weaknesses. I would choose her because vulnerabilities in anti-cheat software could expose players’ computers to serious risks. Her experience would help TrueMatch establish responsible security testing procedures and work with researchers who discover vulnerabilities. She would also help ensure that our company responds ethically and quickly when security problems are reported.

**John Carmack**

John Carmack is a well-known programmer and game developer who helped create influential FPS games such as Doom and Quake. He has extensive experience with game engines and performance optimization. I would select him because TrueMatch focuses on developing anti-cheat software for competitive FPS games. His technical knowledge would help us reduce performance problems caused by anti-cheat monitoring. He could also help our company understand how security software affects gameplay and identify ways to improve efficiency without sacrificing cheat detection.
Together, these three individuals would help TrueMatch balance player privacy, computer security, and gaming performance. Their combined experience would support our goal of creating effective and trustworthy anti-cheat software.


### **YouTube Link**
* [Link](https://youtu.be/Eei0XFd-TVc)

### **References**
* [1] [Anti-Cheat Software Market Size, Growth, Share, & Analysis Report - 2033](https://datahorizzonresearch.com/anti-cheat-software-market-47917)
* [2] [Kernel-Level Anti-Cheat: Performance Trade-offs and Security Risks Most Players Ignore | by Vinit K | Medium](https://medium.com/@becojok747/kernel-level-anti-cheat-performance-trade-offs-and-security-risks-most-players-ignore-1ad6dfab326c)
* [3] Joltfly. 2025. Reduce Anti-Cheat Input Lag & Stutter: Ultimate FPS Guide. (December 2025). Retrieved November 7, 2026 from https://joltfly.com/reduce-anti-cheat-input-lag-stutter-ultimate-fps-guide/
* [4] Igor Wallossek. 2021. Battleye and Easy Anti-Cheat: RGB control software causes bans and account suspensions again, bought games worthless. (April 2021). Retrieved November 7, 2026 from https://www.igorslab.de/en/battleye-and-easy-anti-cheat-rgb-control-software-causes-anew-bans-and-accounts-blocks-that-make-games-worthless/
* [5] Van Buren v. United States. 2021. 593 U.S. 374. Supreme Court of the United States. Retrieved November 12, 2026 from https://www.law.cornell.edu/supremecourt/text/19-783
* [6] Association for Computing Machinery. 2018. ACM Code of Ethics and Professional Conduct. Retrieved November 12, 2026 from https://www.acm.org/code-of-ethics
* [7] Jay Peters. 2023. Valve warns Counter-Strike 2 players that AMD's Anti-Lag+ feature could get them banned. The Verge (October 2023). Retrieved November 12, 2026 from https://www.theverge.com/2023/10/13/23916091/valve-counter-strike-2-amd-anti-lag-plus-vac-ban