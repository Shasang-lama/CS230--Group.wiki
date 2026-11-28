# **Ethical Business Plan**

#### **Company Name:** TrueMatch

#### **Long-Term Vision Statement**

TrueMatch aims to provide high quality anti-cheat software to ensure all players experience fair competitive gameplay in cutting edge graphics, massive scale, and high production (AAA) first-person shooter (FPS) video games.
Goals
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

### OKR1
- **Objective:** TrueMatch will ship anti-cheat software to the market by successfully integrating with two major gaming studios. 
- **Key Result:** The product will ship with complete API documentation and SDK packaging to allow for seamless integration. 
#### OKR1: Metric(s) with Experimentation
- Total time to first build
  - This will measure the total number of hours or days it will require a partner to successfully import TrueMatch SDK, utilize API features, and compile a functional build in their environment
- API Documentation Usability score
  - Partner developers will rate the clarity, completeness, and ease of use of the SDK feature and API reference on a 1-10 scale.
- Error Frequency Rate
  - Track the total number of build errors or compilation bottlenecks during partner’s initial SDK implementation

#### Experiment Details
TrueMatch will seek two internal or beta-testing companies to try the initial SDK package and API documentation
- Team 1 will be provided with the standard SDK libraries and API documentation to integrate independently 
- Team 2 will be provided the same standard SDK package and API documentation, but  will also be provided interactive code snippets, sample templates, and helper scripts

#### Measurement and Evaluation

Each team will be tracked on the time it will take to complete a first build, and then record the specific areas that API documentation or the SDK lead to compilation errors. The comparison of each team will reveal the overall SDK package effectiveness while also revealing any discrepancies in API use. This will allow TrueMatch the ability to refine the toolkit prior to full release.

#### Ethical Impact

The core ethical impact of developing anti-cheat software is the delicate balance between gameplay integrity and data privacy and control of one’s own hardware. Effective anti-cheat software must monitor system memory and background processes in order to flag any malicious third party software that may alter the current game session. This kind of monitoring raises the risk of surveillance and of system vulnerabilities.

The urge for fair competitive gameplay and system monitoring always sparks the debates of forced unauthorized access. In Van Buren v. United States, a Georgia police sergeant used his valid credentials to access the police department license plate database and exchange information for money [1]. The Supreme Court overall ruled that Van Buren’s actions did not violate the Computer Fraud and Abuse Act (CFAA) and described it as a “gates-up-or-down” lookup. Due to Van Buren possessing valid credentials to the database, he technically did not violate the CFAA but may have violated any internal policies. However, internal policies do not dictate the ruling.

The Van Buren v. United States case is inline with the risk that TrueMatch faces. TrueMatch’s a “gate” refers to its access to a personal system to monitor specific patterns within an active game session. If the access is only specified in a policy and not enforced in code, then there is a potential risk that the software could splinter off its main purpose and access unauthorized data. To help prevent any boundary ambiguities, similar to Van Buren’s case, TrueMatch must translate the policy into code that will directly be injected to the client itself.

There are some scenarios where this can arise, such as but not limited to:
- False-Positive bans: If a player uses a legitimate, non-cheat signature software and is banned, then the player loses access to a legit purchased game if the studio does not reverse the ban.
- Data Breach: If an attacker finds a vulnerability within the client and is able to access cloud services that contain player information, list of third-party software, and behavior telemetry.
- Minor players: There’s a risk that minor’s data is being collected under privacy policies in which they can not consent to. This raises a major risk and concern for data protection under local laws.

**Players**
- **Financial(Mid):** No direct payment to TrueMatch but false bans could mean loss of digital library if studios do not reverse wrongful bans.
- **Privacy(High):** Software scans memory and background processes on players machines and if a report is made, then it will carry account IDs and telemetry. Players are at a higher risk of data harvesting or from monitoring and some players are minors, which further increases the risk.
- **Conflicting Interest (Mid):** Players seek privacy and control over their machine, while TrueMatch warrants visibility to keep all matches fair, which players also benefit from.
- **Violation of Rights (Mid):** TrueMatch demands monitoring to play, so by nature, players will have less control over their systems during an active game session. By limiting what and when the software scans can lower overall risk.

**Game Studios**
- **Financial (High):** A large volume of false bans or reports of game instability caused by integration can lead to the loss of revenue, player retention, and brand reputation.
- **Privacy (Low):** Studios will be purchasing the software and not undergo any type of monitoring, so data privacy is not a concern
- **Conflicting Interest (High):** Studios need to have a delicate balance of high player retention and acquisition but also ensuring fair, yet strict, monitoring to allow for fair gameplay.
- **Violation of Rights (Low):** Integration control and final ban decision lie within the rights of the studios, making the violation risk fairly low.

**Startup - TrueMatch**
- **Financial (High):** Revenue will solely depend on successful studio adoption. A breach of security or large false-positive bans could result in liability claims and lost contracts.
- **Privacy (Mid):** The company will mainly process data and not monitor players directly, however data mishandling could lead to compliance investigations.
- **Conflicting Interest (Mid):** Conflicts will mainly be internal between engineering team building software while maintaining ethical obligation for security safeguards and management teams pressuring for product release.
- **Violation of Rights (Low):** The company’s role is to protect players rights and a vulnerable product can introduce hardships

#### Ethical Safeguards

Safeguard methods that will assist in removing or reducing ethical impacts are as follows:

**Strict Monitoring execution and Automatic Deletion**
- TrueMatch anti-cheat client will become active only when a protected game session begins and will completely terminate any processes when the user also ends the gaming session. The ACM Code 1.6, Respect privacy, states that a computing professional must establish clear policies and procedures that will illustrate “what data is being collected and how it is being used” [2].
- Additionally, ban reports that have been successfully transmitted to cloud services will automatically delete after 30 days or immediately following a human reviewer. Local system memory will also be cleared upon confirmation of cloud server receipt of reports.

**Strict Telemetry Monitoring**
- TrueMatch software will be hard-coded to collect only specific process identifiers and memory systems that are directly related to known cheat patterns, which aligns with the final section of ACM 1.6 stating that; “Only the minimum amount of personal information necessary should be collected in a system” [2].
- Any personal files, web history, or other unrelated application data will not be monitored.

In order to successfully implement safeguard methodologies, the following teams will play a crucial role:

**Engineering teams**
- Main engineering team to build the core anti-cheat product and minimize any false-positives to ensure fair but desirable gaming experience.
- Security engineering team will assist in further developing and strengthening product against kernel-level attacks and developing strong, and secure transmission pipelines
- UI/UX and technical writers will assist in creating clear user agreements and ensuring distinct visual indicators alerting players that anti-cheat software is actively running.

**Legal Team**
- The team will ensure the product and other teams adhere to strict compliance with data protection laws.

To ensure company and teams are adhering to safeguards, the following will be implemented for verifications:
- Hire third-party audit companies on an annual basis to stress-test product to ensure no unauthorized monitoring is occurring and also to ensure no backdoor vulnerabilities exist
- Implement surveys to track user comfortability with privacy policies while also tracking any privacy related support tickets

### OKR2
- **Objective:** TrueMatch will stop cheaters quickly while making sure every ban is accurate, explained, and to ensure it’s fair
- **Key Results (by end of year two):**
  - 95% of confirmed cheaters are planned to be banned within 24 hours of being detected
  - The wrongful-ban rate is to stay below 1%
  - 100% of bans notices will exsp[lain the violation category and will explain how to appeal the ban
  - 90% of appeals are answered within 48 hours and 100% within a couple of days

This OKR puts together both Projects 3 OKRs: one focused on banning cheaters quickly and one focused on transparency and fairness. We put them together because speed and fairness are usually paired together, and the company has to manage both at the same time. Fast bans protect honest players and the studio pays us but the issue is a wrongful fast ban is something that can ruin the trust between the gaming studio and TrueMatch. This OKR answers the exact question we are trying to answer which is “what is the appeal process for a false ban?”

The stakeholders are players who are mainly teens and young adults between 13 and 35 and usually use older or budget PC’s; the game studios that pay for our service; TrueMatch’s reviewers, who handle the cases; and regulators that enforce the privacy laws like the California Consumer Privacy Act and COPPA. Studios want cheaters to be removed quickly, players want to be treated fairly, and reviewers are between the speed targets and the careful decisions the anti cheats make.
#### OKR2: Metric(s) with Experimentation


### OKR3


## **Cultural Policy**

#### **Core Values**
TrueMatch's goal is to be viewed by its customers and the public as a company that prioritizes its players first and makes decisions that can be trusted by its community.TrueMatch's values are built on Honesty, Integrity, and Transparency(HIT). Among the values that guide TrueMatch, Honesty is part of the core foundation that supports our company. It allows TrueMatch to be transparent about the functionality of its software and the data it collects from its users. In addition, our employees are expected to prioritize the players' information, report mistakes quickly, and to never hide a security problem to protect the reputation of the company. Another core foundation of Truematch is Integrity, which prevents this company from straying off course. It allows Truematch to follow strict ethical guidelines even when no one is watching. If a decision were to be made where it would improve performance or speed at the cost of the players' trust, for instance, scanning more of a player’s system than is necessary. We expect our employees to prioritize the trust of the players over the decision. The final core that builds the foundation that TrueMatch is built upon is Transparency, where we demonstrate what our software monitors and why. It also gives the employees the chance to explain telemetry guidelines in layman’s terms to players and studios. In addition, coworkers share the reasoning behind their decisions amongst each other. The core foundation that TruMatch is built on shapes a community where people feel responsible for the player who relies on our company.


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
to appropriately reference 
- [2] [Kernel-Level Anti-Cheat: Performance Trade-offs and Security Risks Most Players Ignore | by Vinit K | Medium](https://medium.com/@becojok747/kernel-level-anti-cheat-performance-trade-offs-and-security-risks-most-players-ignore-1ad6dfab326c) 
- [3] Joltfly. 2025. Reduce Anti-Cheat Input Lag & Stutter: Ultimate FPS Guide. (December 2025). Retrieved November 7, 2026 from https://joltfly.com/reduce-anti-cheat-input-lag-stutter-ultimate-fps-guide/
- [4] Igor Wallossek. 2021. Battleye and Easy Anti-Cheat: RGB control software causes bans and account suspensions again, bought games worthless. (April 2021). Retrieved November 7, 2026 from[ https://www.igorslab.de/en/battleye-and-easy-anti-cheat-rgb-control-software-causes-anew-bans-and-accounts-blocks-that-make-games-worthless/](https://www.igorslab.de/en/battleye-and-easy-anti-cheat-rgb-control-software-causes-anew-bans-and-accounts-blocks-that-make-games-worthless/)

REFERENCES FOR OKR1
[1] Van Buren v. United States. 2021. 593 U.S. 374. Supreme Court of the United States. https://www.law.cornell.edu/supremecourt/text/19-783
[2] Association for Computing Machinery. 2018. ACM Code of Ethics and Professional Conduct. https://acm.org/about-acm/acm-code-of-ethics-and-professional-conduct
