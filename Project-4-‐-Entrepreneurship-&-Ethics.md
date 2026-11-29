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
- **Key Result:** The product will ship with complete API documentation and SDK packaging to allow for seamless integration. 

#### OKR1: Metric(s) with Experimentation

- Total time to first build
  - This will measure the total number of hours or days it will require a partner to successfully import TrueMatch SDK, utilize API features, and compile a functional build in their environment
- API Documentation Usability score
  - Partner developers will rate the clarity, completeness, and ease of use of the SDK feature and API reference on a 1-10 scale.
- Error Frequency Rate
  - Track the total number of build errors or compilation bottlenecks during partner’s initial SDK implementation

#### OKR1: Experiment Details

TrueMatch will seek two internal or beta-testing companies to try the initial SDK package and API documentation
- Team 1 will be provided with the standard SDK libraries and API documentation to integrate independently 
- Team 2 will be provided the same standard SDK package and API documentation, but  will also be provided interactive code snippets, sample templates, and helper scripts

#### OKR1: Measurement and Evaluation

Each team will be tracked on the time it will take to complete a first build, and then record the specific areas that API documentation or the SDK lead to compilation errors. The comparison of each team will reveal the overall SDK package effectiveness while also revealing any discrepancies in API use. This will allow TrueMatch the ability to refine the toolkit prior to full release.

#### OKR1: Ethical Impact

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

#### OKR1: Ethical Safeguards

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

<div align="center">

### **OKR2**

</div>

- **Objective:** TrueMatch will stop cheaters quickly while making sure every ban is accurate, explained, and to ensure it’s fair
- **Key Results (by end of year two):**
  - 95% of confirmed cheaters are planned to be banned within 24 hours of being detected
  - The wrongful-ban rate is to stay below 1%
  - 100% of bans notices will exsp[lain the violation category and will explain how to appeal the ban
  - 90% of appeals are answered within 48 hours and 100% within a couple of days

This OKR puts together both Projects 3 OKRs: one focused on banning cheaters quickly and one focused on transparency and fairness. We put them together because speed and fairness are usually paired together, and the company has to manage both at the same time. Fast bans protect honest players and the studio pays us but the issue is a wrongful fast ban is something that can ruin the trust between the gaming studio and TrueMatch. This OKR answers the exact question we are trying to answer which is “what is the appeal process for a false ban?”

The stakeholders are players who are mainly teens and young adults between 13 and 35 and usually use older or budget PC’s; the game studios that pay for our service; TrueMatch’s reviewers, who handle the cases; and regulators that enforce the privacy laws like the California Consumer Privacy Act and COPPA. Studios want cheaters to be removed quickly, players want to be treated fairly, and reviewers are between the speed targets and the careful decisions the anti cheats make.

#### OKR2: Metric(s) with Experimentation

TrueMatch will measure this OKR with four different metrics for three months with a partner studio from OKR 1.

The first metric is ban speed and the percentage of actual cheaters getting banned within 24 hours of the first detection. Every detection and the time the ban happened is recorded automatically, so the share that meets the 24 hour window can be calced every week. The target is 95%.

The second metric is the wrongful-ban rate which we calculate as incorrect bans by reviewed bans multiplied by 100. Each month a reviewer who was not actually in the original decision will re-look at 500 randomly selected bans and the ban overturned on appeal will be added to the count. The Target is below 1% this metric makes sure that the speed is quick to ban but not rewarded for having inaccuracy. 
The third metric is the explanation and appeal coverage. Every month truematch will audit 200 random ban notices to make sure every single one names the appeal reasoning and has the instructions for their appeal instructions. Automatic timestamps will track how long each appeal takes to be solved. 

The fourth metric is the player fairness score. A group of 300 players from the different ages, regions , computer types and skill levels will be asked if they wish to rate the three statements from 1 to 10 how fair TrueMatch’s bans are and how clear bans are explained and how confident they are in understanding and doing the appeal process. They will also answer yes or no if they know how to appeal. Three rating are averaged and put to a percentage with the target of 85%. The yes and no answer are reported separately.

To test our enforcement design TrueMatch will run an experiment on borderline cases meaning that cases where the detection model is not super confident in the ban. During the pilot borderline cases will be put into two different groups. In Group A accounts are banned automatically the same way as high confidence cases. In Group B accounts get a temporary suspension and a human reviewer will need to confirm the decision within 24 hours. We will compare next to one another the wrongful ban rates with appeal reversal rate and ban speeds of both groups. If group B lowers wrongful bans while still meeting the 34 hour target the tiered process will become our standard.

#### OKR2: Ethical Impact(s)/Issue(s)

The main ethical issue with this OKR is that a 24-hour ban target makes a lot of pressure to act on incomplete info. When a deadline is close the company may skip careful review, and innocent players may have to pay the price. This risk is real. In 2023 Valve warned Counter-Strike 2 players that AMD’s Anti-Lad+ graphics feature could get them banned, even though it was legitimate driver software [7]. In 2021 players were banned by BattlEye and Easy Anti-Cheat because of a RGB lighting control application making games that they paid for unusable [4]. TrueMatch could make the same kind of mistakes. 

A wrongful ban hurts more than one match. Players can lose their account skins and anything else that they paid for and streamers or esport players could also lose income or their own reputation. Bias is another concern. Players with older computers accessible controllers or play in wired ways during the matches can also look suspicious to the anti cheat which is trained to remember typical ways players play, so some of the groups could be banned wrongfully more than others.

Reviewers face their own conflicts because they are pressured to decide quickly but expected to check carefully and they need access to player data to make the decision. Van Buren v. United States shows why that access is risky [5]. A police sergeant used his status and his official access to a license plate database to search for them for money, and the Supreme Court ruled this did not violate the Computer Fraud and Abuse Act because he was allowed to access that information. In the same way TrueMatch reviewers could look up a streamer's personal information outside of the vase and the lawe might not stop them from doing so.

Finally transparency creates tension on its own. Explaining bans in detail could teach cheaters how to avoid detection better but vague explanations would make innocent players with no way to defend themselves from the ban.

#### OKR2: Ethical Safeguards

TrueMatch will put four safeguards in place each one following its own ACM Code of Ethics principles to avoid harm (1.2) be fair and take action not to discriminate (1.4) respect privacy (1.6) and honor confidentiality (1.7) [6].

The first safeguard is the tired ban process when the model is super confident the account is banned in the 24 hours. When a case is borderline the account gets a temporary suspension instead and a trained human reviewer has to make the final decision within 24 hours. This makes sure that cheaters are removed from the servers without actually permanently taking away an innocent player's account and purchases because of a model mistake. The process will be made by a machine learning engineer, a privacy lawyer and a player advisory panel of about 20 volunteers from different age regions and PC types. And it will be measured the effectiveness via the wrongful-ban rate and the share of appeals answered in 48 hours.

The second safeguard is making sure there are clear explanations and independent appeals. Every ban will give a notice including the category that they are suspected of breaking and explain how they will be capable of appealing it, without actually giving the exact detection methods the cheaters would use to exploit. Every appeal will be reviewed by someone who was nit involved in the original decision. The third safeguard is fairness testing before every update. Engineers will test detection against different hardware accessibility tools and common software that are normally in pc’s such as RGB softwares computer configuration softwares and 3rd party mouse accelerators mouse and keyboard applications etc learning from the cases from [4] and [7]. TrueMatch will keep a list of allowed safe known softwares and will update it regularly with the partner studios. Monthly audits will go through the wrongful bans by hardware type and regions and any group with a higher rate will make a new review of the model.

The fourth safeguard is limited reviewer access with audit logs. Reviewers will only see the data tied to their specific case names will be replaced with anonymous ID’s and every lookup will be logged automatically. An outside ethics auditor from a university computer science department or a professional group like the ACM will look at a random sample of the logs each month with the main goal of zero unsolved violations. Reviewers will also be evaluated on accuracy not just speed which can also reduce the pressure to make a quick decision. This safeguard makes sure to remove the gap that was in the Van Buren case as TrueMatch enforces limits in its own systems where the law does not.

<div align="center">

### **OKR3**

</div>

- **Objective:** Players trust what TrueMatch does on their computers.
- **Key Result (by the end of year three):**
  - 85% of surveyed players rate their understanding of what TrueMatch scans and why at 7 or higher out of 10
  - 100% of the data types the client collects appear on a public approved data list
  - The TrueMatch silent adds less than 2% CPU usage during matches on budget midrange and high end PCs, verified by independent benchmarks.

This OKR makes the individual Project 3 OKR on player consent and data access. It also supports our long-term vision of fixing two problems with kernel-level anti cheat. Performance loss and unclear data collection [2]. TrueMatch needs deep access to the players computer in order for our models to be capable of catching advanced cheats, and players will only accept that access if they understand it and trust it. This OKR answers our key question about stopping
data leaks and trying to avoid performance degradation and it puts the transparency part of our HIT values into practice.

The stakeholders are players many of which are students using budget or shared family computers which have parents files the game studio depends on the anti cheat for their game and their reputation and depends on the anti cheat they choose and regulators who enforce laws like the COPPA in the U.S and the GDPR in Europe that limits what data can be collected especially from minors.

#### OKR3: Metric(s) with Experiments(s)

The first metric is the Player Understanding score of the percent of surveyed players who rate their understanding of the software at a 7 or higher on a 10 point scale. About 100 players will be surveyed every quarter in one week of the installation. The sample is split into about 300 different players that are in ages 13 to 17 (surveyed with the parents consent). 305 players aged 18 to 24 and 350 players 25 and older. This makes sure younger players are represented since they are the most likely to click the accept notice without actually trying to read it. The survey will ask them:
1. On a scale of 1 to 10 how much do you understand what this anti cheat software scans on your computer?
2. Do you know that the anti cheat software only runs while the game is open? Yes or no
3. On a scale of 1 to 10 how comfortable are you having this software installed
4. Have you considered uninstalling the game because of our anti cheat software Yes or No

The key result is met if at least about 85% of players rate the question at a 1 or 7 or higher. If any age group gets anything lower than a 75% then we will try and investigate why.

The second metric is data scope compliance, the % of collected data types that are on our public approved data list. Before every release an independent cybersecurity firm will do a run of the new client, see all of the traffic and then compare each data type against the list the target we are trying to get is at least 100% and any update that collects unlisted data will not be released until it is fixed.

The third metric is Performance Overhead before each release an independent lab will measure CPU usage and the framerate with and without the TrueMatch silent on three different test PCs: budget mid range and high end the target is to get at least less than 2 percent added CPU usage and the result will be published. 

To test how well the players understand our software TrueMatch will run a three month experiment in one partner game. Half will see a short plain language screen talking about what is scanned and when the software runs and what data we take from the computers to be processed at our servers. Both the groups will take the same sort of quiz and the plain language group scores higher and goes to like lets say 85% correct answers the screen will be rolled out to every game.

#### OKR3: Ethical Impacts/Issues

The main ethical issue with this OKR is that the anti-cheat software is going to need deep kernel level access to catch the advanced cheats. Once installed the software could get more than what it actually needs like personal files and a list of every program they have running or browsing activity. Because most anti-cheat software is closed source players cannot check what it scans and software with this much access can be a target for attackers if it has a security flaw in its code.

Consent is another problem, players technically agree to install the software but most just click accept without actually reading the terms so their consent isn't actually informed. This is mainly worse for minors because for example lets say a 15 year old installs a new game on the family computer and accepts the terms without reading them. The software could then scan the parents documents and banking software even though the parents never agreed to anything. In the second scenario TrueMatch servers are breached and personal data that never needed to be collected is then released and then it can cause harm to both the thousands of players and the reputation of both TrueMatch and the Game Studio paying us.

Van Buren v. The United States shows why the law alone will not protect players [5]. The Supreme Court ruled that accessing info you are authorized to access even if it's for improper use does not violate the Computer fraud and Abuse act. This same type of logic also goes with TrueMatch. Since every player is authorized to install software collecting more data than necessary, it may not be 100% illegal but it's still very unethical.

Performance is also an ethical issue because kernel level anti cheats can use the expensive parts of a CPU and cause lag or even stutters in games where even small changes can affect the players performance heavily [2] [3]. Players paid for their hardware and those budget computers who are usually younger and lower income are usually hit the hardest this can put them at a competitive disadvantage which isn't fair to the plates who our product is made to protect.

#### OKR3: Ethical Safeguards

These safeguards follow ACM Code of principal 1.6 which says only the minimum personal info is necessary should be collected and principal 2.8 which says that a system being accessible does not mean someone is authorized to use it [6]. A player installing TrueMatch doesn't give us permission to access everything on their computer.

The first same guard is a plain language permission screen that is seen before the installation. Instead of a long legal agreement players can see a short screen explaining how the software scans when it runs and what data we take from their computers to be sent to our servers. Players under the age of 18 see a much simpler version and parents can view the same info through a link. The screen will also be designed by a user interface designer, a privacy lawyer and an advisory group of at least 15 players from different age groups and it will be tested through experiments as said above. Its effectiveness is measured by the quiz with a foal of 85% correct answers.

The second safeguard is a public approved data list with independent audits. The client can only get data that are on the public list. An independent security firm will check every update and TrueMatch will publish yearly reports to show their transparency with the data that was collected, how long they kept it for what issues were found and our performance bench marks. Effectiveness is measured by the data SCope compliance metric and the number of the adits that we issue found every year and we want to see it decrease over the time.

The third safeguard is enforcing limits in the code itself, not just in its policy. The client starts only when the game is actually opened and shuts down completely when the game closes. It is made to be hard coded to look only at processes and memory linked to known cheat patterns and never at personal files browsing history or anything else. Basic detection runs on the players device and flagged reports are then deleted by 30 days unless an appeal is open. Writing these limits into the software means that the gate from the Van Buren case is enforced by code not just by a promise.

The fourth safeguard protects security and performance TrueMatch will hire a third party firm for yearly penetration testing and run a bug program so any sort of vulnerabilities are found before attackers find them. Every release will also need to pass the 2% CPU benchmark on budget hardware so that players with older hardware are not left out.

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

References: OKR 2 and 3
[5] Van Buren v. United States. 2021. 593 U.S. 374. Supreme Court of the United States. Retrieved November 12, 2026 from https://www.law.cornell.edu/supremecourt/text/19-783
[6] Association for Computing Machinery. 2018. ACM Code of Ethics and Professional Conduct. Retrieved November 12, 2026 from https://www.acm.org/code-of-ethics
[7] Jay Peters. 2023. Valve warns Counter-Strike 2 players that AMD's Anti-Lag+ feature could get them banned. The Verge (October 2023). Retrieved November 12, 2026 from https://www.theverge.com/2023/10/13/23916091/valve-counter-strike-2-amd-anti-lag-plus-vac-ban

