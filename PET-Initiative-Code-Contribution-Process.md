**# Overview of the PET Initiative**

The Privacy‑Enhancing Technologies (PET) Initiative is a community‑driven project under the Linux Foundation (LF).  Its goal is to develop and support open‑source tools that minimize personal data use and maximize data security while enabling data‑driven innovation.  PETs include secure multi‑party computation, federated learning, homomorphic encryption and other techniques; the initiative aims to make these technologies broadly accessible and interoperable and sees them as critical for building trust across data‑driven industries.
The initiative’s mission and long‑term vision include:
- Enable open collaboration. Provide a neutral home where experts and organisations can work together on research and implementations.
- Advance practical PET solutions. Encourage production‑ready tools and frameworks for real‑world use cases across sectors.
- Foster user trust and protect privacy. Help organisations analyse data while keeping personal information private.
- Ensure accessibility and transparency through open‑source practices so that PETs are accessible, transparent and globally impactful.
- Educate and grow the community. Share best practices, reference implementations and educational resources to accelerate PET adoption.
Governance is provided by a Technical Steering Committee (TSC). The TSC, composed of key contributors and committers, sets the project’s technical direction, ensures needed resources and infrastructure, resolves technical and community issues and reports progress to stakeholders. TSC decisions are made via majority vote or consensus in regular public meetings.

**# Basic Process for Code Contribution**

If you wish to contribute code to the PET Initiative, please follow these steps.  The process may evolve as the TSC refines its procedures, so always check the latest guidance.
1. Verify your contribution.  Before proposing code, consult with any relevant collaborators or stakeholders to ensure there are no underlying licence, intellectual‑property or copyright issues. Contributions should be original or appropriately licensed.
2. Email the community mailing list.  Introduce your proposal on the PET Initiative’s public mailing list (technical‑discuss@lists.privacyenhancingtech.org). This list is the primary forum for announcements, design discussions and community Q&A.  In your message, include the details outlined in the proposal template (see below).  Mailing‑list archives and subscription links are at https://lists.privacyenhancingtech.org/g/technical-discuss/ [github-wiki-see.page](https://github-wiki-see.page/m/privacy-enhancing-technologies/Privacy-Enhancing-Technologies-Initiative/wiki/PET-Initiative-Technical-Steering-Committee-(TSC)#:~:text=Resources%20and%20Links).
3. TSC review and vote.  After a proposal is shared, a member of the Technical Steering Committee will schedule it for discussion.  The TSC evaluates how the project aligns with the initiative’s mission and goals, considers the completeness of the information provided and determines whether to accept the proposal as a new subproject.  Decisions are made by a majority vote or consensus during open TSC meetings, and meeting notes are posted publicly in the project’s wiki.
Following these steps ensures transparency and gives the community an opportunity to provide feedback before the TSC makes a decision.

**# Proposal Template**

When submitting a subproject proposal to the mailing list, please structure your email using the following template.  Comprehensive information helps the TSC evaluate the project and accelerates the review process.

**## General Information**
| Field                        | Description                                                                                                                                       |
|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Name of Code contribution             | Provide the code's name (and any abbreviations).                                                                                               |
| Code Description          | Summarize what the code does, its origin and history, and why it is valuable to the PET ecosystem.                                             |
| Alignment with PET Initiative | Explain how the project advances the PET Initiative’s mission and goals, such as enabling open collaboration, advancing practical PET solutions or fostering privacy and trust. |
| Project Website URL          | Link to the project’s website or primary documentation.                                                                                           |

**## Legal Information**
| Field                         | Description                                                                                                        |
|-------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Code Logo URL or attachment | Provide a link to an official logo or attach an image.                                                            |
| Code licence               | Specify the software licence under which the code is released (e.g., Apache 2.0).                              |
| Existing financial sponsorship | List any existing financial support or sponsorship agreements.                                                     |
| Trademark status              | Indicate whether the project name or logo is trademarked and by whom. Check with LF staff whether the trademark needs to be transferred.                                             |

**## Technical Information**

| Field                            | Description                                                                                                                                                            |
|----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Source control URL               | Link to the code's source‑code repository (e.g., GitHub).                                                                                                          |
| Issue tracker URL                | Provide the URL to your issue tracker (GitHub issues, JIRA, etc.).                                                                                                    |
| External dependencies and licences | List any third‑party libraries or systems your project depends on and their licences.                                                                                |
| Names of initial committers      | Identify the individuals who will serve as initial maintainers or committers, especially if they differ from the proposal submitters.                                |
| Additional considerations         | Include any other information the TSC should consider, such as security posture, community governance or planned roadmap.                                            |

**Uploading Approved Code**

Once the Technical Steering Committee (TSC) has formally approved your proposal (see steps 1–3 in the basic contribution process, follow these steps to upload your code and transition it into an official PET Initiative subproject:

1. Coordinate repository creation – Work with the TSC to set up a new repository under the PET Initiative’s GitHub organization. If your code already exists in another repository, arrange either to transfer ownership or to push a clean import into the new repository. Ensure the project name aligns with the one described in your proposal.

2. Add licensing and legal files – Before uploading code, confirm that every file includes the proper SPDX license identifier and that the repository contains the agreed‑upon license (e.g., Apache‑2.0). Include copies of the Contribution Agreement and any additional legal documents referenced in the PET Initiative’s governance materials.

3. Prepare documentation – Provide a comprehensive README.md that describes what the code does, its origin, and how it supports the PET Initiative mission. Include build instructions, usage examples, and clear contribution guidelines with DCO sign‑off requirements. A CONTRIBUTING.md file should explain how new contributors can participate.

4. Push the initial code – Use Git (command line, GitHub CLI or web UI) to commit and push the code to the new repository. Tag the initial commit (e.g., v0.1.0-initial) and include a Signed‑off‑by line in the commit message to certify you have the right to contribute. If transferring an existing repository, GitHub provides a transfer ownership feature.

5. Set up continuous integration and security – Work with the PET Initiative infrastructure team to configure CI pipelines that enforce coding standards, run tests, and scan for vulnerabilities. Leveraging Linux Foundation tools (such as LFX Security) helps ensure compliance with open‑source best practices.

6. Ongoing maintenance – After upload, committers are responsible for triaging issues, reviewing pull requests, and engaging the community via the mailing list and bi‑weekly technical meetings. Keep documentation current and align future development with the PET Initiative’s mission, as emphasised in the proposal template.

**# Additional Guidance and Resources**

- Community collaboration.  The PET Initiative thrives on open collaboration.  New contributors are encouraged to introduce themselves on the mailing list, discuss design ideas and participate in working groups.  You can also engage via GitHub by opening issues or submitting pull requests.
- Meetings.  The initiative holds bi‑weekly technical meetings (every other Thursday at 10:00 AM Pacific Time).  Meetings are open to all and meeting agendas, slides and notes are published on the project wiki.  Proposals may be discussed during these meetings.
- Governance documents.  The draft Technical Charter, Contribution Agreement and Series Agreement outline the project’s scope, governance structure and contributor licence terms.  Review these documents (available via links in the project’s README) to understand contributor obligations.
- Mission alignment.  To be accepted as a code, proposals should align with the PET Initiative’s mission and goals.  Highlight how your project contributes to open collaboration, advances practical PET solutions or promotes privacy and trust.
By following this process and providing the requested information, you help ensure that the PET Initiative can fairly evaluate new ideas and integrate promising technologies into its growing ecosystem. As the community evolves, the TSC may refine these guidelines; consult the mailing list and wiki for updates.
