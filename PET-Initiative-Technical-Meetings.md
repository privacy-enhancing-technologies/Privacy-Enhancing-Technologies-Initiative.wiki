Bi-weekly Technical Meetings

Thursdays, 10:00 America/Los_Angeles (Sometimes different time if presenter has time conflict, check for each meeting)

Ways to join meeting:
1. Join from PC, Mac, iPad, or Android
[Join Meeting](https://zoom-lfx.platform.linuxfoundation.org/meeting/97918693361?password=9acc61ee-bf9d-4b89-bc0b-4fbee2c688ee)
If the button above does not work, paste this into your browser: https://zoom-lfx.platform.linuxfoundation.org/meeting/97918693361?password=9acc61ee-bf9d-4b89-bc0b-4fbee2c688ee

2. Join via audio
One tap mobile:

US: [+12532158782,,97918693361#,,,,*002318#](tel:+12532158782,,97918693361%23,,,,*002318%23) or [+13462487799,,97918693361#,,,,*002318#](tel:+13462487799,,97918693361%23,,,,*002318%23)

Or dial:

US: +1 253 215 8782 or +1 346 248 7799 or +1 669 900 6833 or +1 301 715 8592 or +1 312 626 6799 or +1 646 374 8656 or 877 369 0926 (Toll Free) or 855 880 1246 (Toll Free)

Canada: +1 647 374 4685 or +1 647 558 0588 or +1 778 907 2071 or +1 204 272 7920 or +1 438 809 7799 or +1 587 328 1099 or 855 703 8985 (Toll Free)

Meeting ID: 97918693361

Meeting Passcode: 002318

[International numbers](https://zoom.us/u/alwnPIaVT)

<details>

<summary>Technical meeting #12</summary>

**Date:** Thursday, Dec 11, 10:00 America/Los_Angeles  

**Agenda**
1. Generating Differentially Private Synthetic Videos  
2. Reinforcement Learning-Guided LLM Fine-Tuning for Privacy-Preserving Text Rewriting  

</details>

<details>

<summary>Technical meeting #11</summary>
Thursday, Oct 30, 10:00 America/Los_Angeles

**Agenda**
1. Presentation by David Zagardo @ Secludy AI: Advancing Tabular Data Synthesis: Setting the Standard for Privacy-Preserving Synthetic Data Evaluation at Scale

**Participants**

Ben Cerchio

David Zagardo

Emanuele Ragnoli

JAMILU ABDULLAHI

Liang Cheng

Mingshen Sun

Pedro

Sally

Tony

Yefeng Yuan

**Meeting Summary**

Quick Recap
The team reviewed experimental results comparing differential privacy approaches for time series data analysis, with window level DP showing superior utility while maintaining perfect privacy scores. David demonstrated new interactive HTML dashboards and discussed the implementation of synthetic data generation using diffusion models, including plans for handling multiple interconnected tables and addressing privacy concerns. The group concluded by discussing code contributions to open source repositories, exploring potential collaborations, and establishing plans for further development of the dashboard framework and synthetic data evaluation tools.

Next Steps
David: Clean up dashboard code and prepare it for PR in the next few days
Yefeng: Create a new issue for the linting tasks that need to be updated to make all tests pass
Liang: Create a new issue in SynEval for the work on getting all tests to pass
David: Check if synthetic data can be shared with Yefeng for evaluation testing and get back to Yefeng
Yefeng: Test the synthetic data provided by David to reproduce the scores
Ben: Send Slack channel invite to Dave
Tony: Post meeting topics in Slack channel or mailing list before future meetings

Summary

SynEval DP Experiment Results:

Dave presented results from experiments using SynEval pipeline with time series data, comparing row-level and window-level differential privacy approaches. The experiments showed that window-level DP provided significantly better utility than row-level DP, especially at lower epsilon values, while both approaches achieved perfect privacy scores. Dave also demonstrated new interactive HTML dashboards that compile various metrics and will be contributed to the codebase as a PR.

Differential Privacy in Time Series:

David explained the use of time series synthetic data in differential privacy, highlighting the importance of windowing processes in capturing temporal dependencies and the need for careful calibration of noise to ensure privacy guarantees. He noted that models seeing the dataset multiple times per epoch could affect privacy, and traditional noise calibration is based on a single pass over the data. Liang requested access to the slides for context on the use case, and David agreed to share them.

Diffusion Models and Data Structure:

David explained they were using diffusion models to train on a dataset of 3,000 rows, divided into windows of approximately 24 rows each, with the ability to batch large numbers of windows. Liang inquired about handling multiple interconnected tables using foreign keys, to which David acknowledged this was a complex problem they were developing a solution for. Yefeng questioned about the windowed data structure and noted concerns about diversity and privacy scores being over 100%, prompting David to clarify they were using a utility model with specific privacy and diversity matrices.

Data Analysis and Metrics Review:

David and Yefeng discussed the metrics and data types used in their analysis, confirming that all columns are continuous. Yefeng identified the need to explore time series data use cases and investigate why diversity metrics exceed 100%. David suggested that differential privacy might affect the data scaling, and Yefeng requested synthetic data for testing. Liang recommended creating a new issue for further evaluation, and Ben proposed sharing datasets in the repository for easier comparison.

SynEval PR Merge Update:

Yefeng reported that he had merged David's input for the SynEval repo and resolved the PR issues, though some linting tasks remain. Liang instructed Yefeng to create a new issue for fixing all tests, as they need to keep track of the work. David was asked about his plans for contributing the UI to the eval, with Liang suggesting a direction to combine efforts for a higher impact, company-neutral project that could benefit various startups.

Synthetic Data Dashboard Framework:

The team discussed pushing dashboard code to a repository to establish a framework for synthetic data evaluation. Liang emphasized making the code open and company-neutral, while Ben highlighted the importance of robust frameworks for synthetic data development. Yefeng suggested integrating an interactive frontend into SynEval, allowing users to drag and add local datasets for comprehensive dashboard visualization. David expressed enthusiasm for improving the user experience for non-technical users through a user friendly interface.

Open Source Collaboration Planning:

The team discussed contributing code to open source and prioritizing backend efforts. David plans to clean up code for a PR in the next few days. Yefeng mentioned researching differential privacy checks for text data generation. The group agreed to continue offline discussions through a Slack channel, with Ben offering to send invites to David and Pedro. They also discussed potential future collaborations, including co-authoring papers and open source code contributions.

**Meeting Recording**

https://zoom.us/rec/share/foO6cTxQCR3gfV0-c9aoikDuyF1bDTKu_F1O9knph-M9ghZCqY-swWh4i-1JSR4.G3nEtvrcR-5dVvIW


</details>

<details>
<summary>Technical meeting #10</summary>
Thursday, Oct 16, 10:00 America/Los_Angeles

**Agenda**

1. Technical problem statement framework

**Participants**

Ben Cerchio

Liang Cheng

Mingshen Sun

Mike Bursell

David Zagardo

Kirubhakaran Vyravan

Ming

Sally

Tony

Yefeng Yuan

**Meeting Summary**

Quick Recap
The team discussed a new technical problem statement framework for Privacy Enhancing Technologies (PETs), focusing on regulatory considerations, domain applications, and the need for open source collaboration. They explored various sectors where PETs could be useful and debated the structure of a problem statement, with Mingshen suggesting a domain-based approach and Mike emphasizing the importance of clarifying the initiative's intended audience. The conversation ended with discussions about technology domains, problem statements, and codebase updates, including membership inference assessment and potential collaborations with other researchers.

Next Steps

Mingshen to create a questionnaire using LFX and send it to the mailing list to gather feedback on domains, sectors, technologies of interest, and problems to solve in PET.
All participants to review and contribute to the problem statement document by adding information to the technology sections and providing comments.
David to collaborate with Yefeng on the Cineval repository pull requests to fix the torch import issues and clarify the membership inference metric.
Mike and Mingshen to schedule a chat next week to discuss the problem statement further.
Mingshen to send out an email requesting agenda items for the next meeting and prepare a schedule.

Summary

Technical Problem Statement Framework:

Mike presented a new technical problem statement framework, which Mingshen suggested adding background context to, including Ming Shen's point about including how they arrived at the current situation.

Understanding Privacy Enhancing Technologies:

Mike discussed the complexities of regulatory and compliance issues, as well as the distinction between technologies and domains in their field. He emphasized the importance of open source, especially in light of their involvement with the Linux Foundation. Mike outlined various sectors where privacy enhancing technologies (PETs) are particularly useful and listed key technologies associated with PETs, such as differential privacy and secure multi party computation. He concluded by suggesting the need for brief descriptions of each technology to aid understanding and further exploration.

PET Problem Statement Discussion:

The team discussed the structure and content of a problem statement for PET (Privacy Enhancing Technology) adoption. They debated whether to focus on domain specific problems, technical aspects, or regulatory considerations, with Mingshen suggesting a domain-based approach. Mike emphasized the need to clarify who the initiative is intended to help, as this would influence the problem statement's focus. They explored potential areas of interest, including technical development, deployments, standards, and regulatory engagement. Mike shared his experience with the Confidential Computing Consortium and suggested starting with open source projects before expanding to other areas.

Unifying Privacy-Enhancing Technologies Approach:

The meeting focused on discussing the challenges and opportunities related to the adoption and development of Privacy-Enhancing Technologies (PETs). Mike highlighted the need for alignment among manufacturers, open-source companies, and technology suppliers to create a unified approach to PETs, emphasizing the importance of matching goals and resource allocation. Mingshen noted the lack of standardized technology and formal protocols, such as differential privacy, which hinders widespread adoption. Both participants agreed on the necessity of organizing a community to develop a unified architecture, reference implementation, and regulatory endorsement, while addressing the challenges faced by suppliers and users.

Enhancing Stakeholder Input for Problem Statement:

Mike and Mingshen discussed the need for more diverse input to develop a comprehensive problem statement, emphasizing the importance of gathering perspectives from various stakeholders. Mike suggested using a mailing list or Slack for broader engagement and proposed that contributors should focus on suggesting rather than editing to allow the document to evolve. He also encouraged experts to contribute paragraphs on their areas of expertise in confidential computing and requested that they include their names. Tony pointed out the lack of edit access for the document, which Mike immediately addressed by fixing the issue.

Expanding PETs Applications Across Sectors:

The team discussed privacy enhancing technologies (PETs) and their applications across various sectors. They agreed to add blockchain and e-commerce as domains where PETs are used, with Liang highlighting the importance of trust in e-commerce transactions. Mike acknowledged the significance of these additions and encouraged further suggestions from the team. David mentioned that banking and financial services were already covered under banking and privacy.

Technology Domains Review Discussion:

The team discussed a document outlining technology domains and problem statements, with Mike requesting everyone to review and add comments, particularly in the designated sections. Mingshen proposed using Linux Foundation tools to distribute a questionnaire to gather community input on domain interests and problem areas. Mike agreed to this approach and mentioned he would be available for a chat with Mingshen next week. David briefly mentioned opening pull requests on the SynEval repository, but the discussion was cut short as the conversation ended.

Codebase Updates and Dependency Fixes:

David discussed updates to a codebase, addressing issues with Torch imports and library dependencies. He explained changes made to enable lazy importing and fix errors in the run.py, utility, fidelity, privacy, and diversity files. David also mentioned a README update to correct a repository link, ensuring users have the necessary setup files to get started.

Distributional Drift for Privacy Metrics:

David suggested reframing the current membership inference assessment as a distributional drift metric that measures utility rather than privacy risk, particularly for models trained with differential privacy. Liang acknowledged this feedback and mentioned that the PR is ready, with plans for the PD students to reach out to David for further collaboration. They discussed the challenges of explaining and implementing membership inference attacks (MIA) and agreed to explore new metrics or terminology to better capture privacy risks.

Team Collaboration and Meeting Planning:

The team discussed connecting with Carlini and Kobe Neeson for potential collaboration, with Liang suggesting using the Slack channel for real-time communication. Mingshen mentioned they would send out an email to set the agenda for the next meeting and prepare a schedule. Yefeng, who missed part of the meeting due to a school conference, was advised to review the video recording and contact Ian regarding compiling errors and terminology in the MIA verification request. Mingshen confirmed that the meeting would be recorded and the video would be published on the Marinista page, with Zoom summarizing the minutes for distribution.

**Meeting Recording**

https://zoom.us/rec/share/fk41iQchgG4cYDx7ZlNTf6tzF93nIHtjTvznAl1F8pMOXYUXxnvQ9qfyQqfq3GG5.2m0trWGMgFsYV8hk


</details>

<details>
<summary>Technical meeting #9</summary>
Thursday, Oct 2, 10:00 America/Los_Angeles

**Agenda**

1. SynEval technical issues resolution, all, 10 mins, https://github.com/privacy-enhancing-technologies/SynEval/issues

2. NetDPSyn technical issues resolution, all, 10 mins, hhttps://github.com/privacy-enhancing-technologies/NetDPSyn/issues 

3. Presentation on Problem Statement from Compliance, Kirubhakaran Vyravan, Sunoco, 10 mins, https://docs.zoom.us/doc/i2AsFg-VQzylHWlbkl9DMw

**Participants**

Tina Tsou, TikTok

Ben Cerchio, Secludy

Kirubhakaran Vyravan, Sunoco

Danyu Sun, UCI

Emanuele Ragnoli, Provably

Jamilu Abdullahi, Abu Dhabi Commercial Bank

Liang Cheng, eBay

Mingshen Sun, TikTok

Flynn Feng, SCU

Neetu Jain, JP Morgan Chase

Mike Bursell, CCC

**Meeting Summary**

**Quick Recap**

The meeting began with Kirubha introducing his approach to simplify compliance discussions in the privacy space, sharing his background and discussing regulatory challenges in the energy industry. The team then reviewed technical issues from a previous meeting and discussed various privacy and regulatory perspectives, including the importance of harmonization and stakeholder involvement in rulemaking processes. The session concluded with updates on ongoing projects and upcoming presentations, including discussions on synthetic data generation, pseudonymization versus anonymization techniques, and various action items related to restructuring problem statements and exploring synergies between different initiatives.

**Next Steps**

Mike and Mingshen to restructure the problem statement.
Ben and Kirubha to work on incorporating energy industry requirements into the technical problem statement.
Neetu and Liang to discuss further development of SyncEval to meet retail, e-commerce, and fintech requirements.
Ben, Tina, and Liang to meet to discuss how SyncEval benchmark can be used together with cybersecurity.
Danyu to explore synergy between NetDPSyn and OpenDP, potentially contacting James .
Emanuele to present on verifiable databases on October 30th.
Emanuele to present on privacy budgets in mid-November.
Yefeng to continue addressing any new issues discovered in SyncEval.

**Summary**

**Privacy Compliance Simplification Discussion:**

Kirubha, a new member in the privacy compliance space, presented her approach to simplify compliance discussions, emphasizing current timelines and existing technologies. She shared her background in data compliance and regulators' interactions in the energy industry, expressing her intent to foster a collaborative discussion rather than a presentation. The team discussed technical issues from the previous meeting, which Mike had resolved, and Mingshen mentioned needing more time to review the problem statement.

**Energy Industry Regulatory Compliance Challenges:**

Kirubha discussed the challenges of navigating regulations in the energy industry, highlighting how regulatory frameworks and stakeholder perspectives shape operational practices. He emphasized the need for a proactive compliance strategy in a global and digital environment, advocating for a privacy-first culture to address consumer expectations and operational challenges. Tina acknowledged Kirubha's insights and shared her recent interaction with a manager from PG&E, which provided additional context on the complexities of the energy industry.

**Privacy Harmonization and Technology Integration:**

Kirubha discussed privacy and regulatory perspectives, emphasizing the need for harmonization and stakeholder involvement in rulemaking processes. He highlighted the challenges of legacy systems and the importance of viewing privacy as a business enabler. The group discussed how privacy-enhancing technologies could benefit industries like energy, and Ben shared his company's work in differential privacy. Tina encouraged Kirubha and Ben to collaborate on incorporating these ideas into a problem statement for the technical project.

**SynEval and NetDPSyn Resolutions:**

The team discussed the resolution of technical issues related to SyncEval and NetDPSyn. Yefeng explained that he had closed seven issues, including fixing installation problems, adding unit tests, and implementing GPU configuration options. The team agreed to use the SyncEval framework to address real-world problems, with potential use cases in New Zealand and within the company. Danyu presented solutions for eight issues in Net DPC, including fixing code typos and updating installation instructions. The discussion concluded with Tina emphasizing the importance of collaboration between organizations and encouraging further integration of industry experience into the projects.

**OpenDP and Synthetic Data Solutions:**

The team discussed OpenDP progress and synthetic data generation, with Liang explaining that Singiba is an open source benchmark with 150+ metrics for evaluating synthetic data quality, privacy, and fidelity. Neetu, representing Chase, expressed interest in exploring encryption and tokenization solutions for enhancing data privacy in synthetic data workflows, while Liang shared that eBay is investigating differential privacy approaches to protect both structured and unstructured data, though they are still working on practical implementations for various query types beyond simple counting.

**Pseudonymization vs Anonymization Techniques:**

The discussion focused on the differences between pseudonymization and anonymization techniques in data privacy. Liang explained that pseudonymization involves reversible encryption, while anonymization aims to remove all identifying information, though achieving 100% anonymity is challenging and risky. Neetu asked why pseudonymization alone isn't sufficient, leading to a discussion about the trade-offs between performance and privacy, with Ben adding that unstructured text data often retains sensitive contextual information. The conversation concluded with Ben offering to discuss synthetic data generation and privacy red teaming with Neetu.

**Project Updates and Presentation Planning:**

The team discussed various ongoing projects and upcoming presentations. Emanuele will present on verifiable databases and existing productized work on October 30th, with a separate presentation on privacy budgets planned for mid-November. Tina requested Emanuele to send a formal email for the agenda item. The team also reviewed several action items, including Mike and Mingshen's work on restructuring the province statement, Ben and Kirubakh's efforts to incorporate energy requirements into the technical province document, and Neetu and Liang's discussion on further development to meet retail, e-commerce, and fintech requirements. Ben, Tina, and Liang will meet to discuss how Sync Valley will be used for benchmarking with cybersecurity. Flynn will explore synergies with OpenDP and contact the community.

**Meeting Recording**

https://zoom.us/rec/share/gzTV5yaZrz70KkGe_6D-JHQPYd_YQWY5TsJhu1ccM-kj7KKmebbki-0J_nZUJBOR.zi88NXsOiHFYwKCF

</details>

<details>
<summary>Technical meeting #8</summary>
Thursday, Sep 18, 10:00 America/Los_Angeles


**Agenda**

1. Presentation about AI supply chain provenance, Marcela Melara, Marcin Spoczynski, Intel, 30 mins

2. Problem Statement from Compliance, Kirubhakaran Vyravan, Sunoco, 10 mins

3. SynEval technical issues discussion, all, 10 mins, https://github.com/privacy-enhancing-technologies/SynEval/issues

4. NetDPSyn technical issues discussion, all, 5 mins, hhttps://github.com/privacy-enhancing-technologies/NetDPSyn/issues

5. AoB, all, 5 mins

**Participants**

Tina Tsou, TikTok

Liang Cheng, eBay

Marcela Melara, Intel

Ben Cerchio, Secludy

Danyu Sun, UCI

Flynn, SCU

Jamilu Abdullahi, Abu Dhabi Commercial Bank

Kirubhakaran Vyravan, Sunoco

Ming, Secludy

Mingshen Sun, TikTok

Mike Bursell, CCC

**Meeting Summary**

**Quick Recap**

The meeting began with introductions and presentations from various participants including Ben and Ming from Seclude discussing differentially private synthetic data, and Marcin and Marcela from Intel Labs presenting their work on AI supply chain security and the Atlas framework for model transparency. The team discussed technical aspects of their security solutions including ML pipeline vulnerabilities, model integrity frameworks, and the development of Atlas with its various components for provenance tracking and verification. The conversation ended with discussions about technical issues in codebases, repository access, and potential collaboration opportunities, including regulatory compliance challenges in the energy industry.

**Next Steps**

Marcela and Marcin to upload their Atlas Framework presentation slides to the wiki for easier access.
UCI team to upload their NetDP presentation to the wiki.
Kirubhakaran to update the technical problem statement document with his perspectives on regulatory compliance challenges.
Flynn to address and submit pull requests for the 7 issues in the SineWave repository.
Danyu to fix the 8 issues in the NetDP Sync repository.
Marcela and Marcin to check with Vinxi from Google about potential collaboration on provenance statements.
Marcela and Marcin to consider contributing the Atlas adapting module to the PET initiative.

**Summary**

**AI Security and Privacy Innovations:**

The meeting began with introductions, including new participants Ben and Ming from Seclude, who presented their work on differentially private synthetic data for AI models. Marcin and Marcela from Intel Labs then introduced themselves and their research on AI supply chain security and provenance tracking. Marcela was set to present on their open framework called Atlas for end-to-end machine learning model transparency, focusing on stakeholder needs and their approach to achieving model integrity.

**ML Pipeline Security Vulnerabilities:**

Marcin presented on ML pipeline vulnerabilities and security risks in AI model workflows. He explained the standard ML pipeline process from raw data through model training, foundation model storage, fine-tuning, and deployment. Marcin highlighted several security concerns including data poisoning, compromised service providers, malicious model uploads to repositories, unverified model provenance, and vulnerabilities in outsourced training processes and authenticated model artifacts. The presentation was cut off as Mingshen raised a question about the slides.

**Model Privacy and Safety Foundations:**

Mingshen highlighted privacy and safety risks in model training and inference, including data source verification, anonymization, and trust and safety evaluation. Marcin acknowledged these concerns and explained that while current implementation focuses on system integrity and provenance, future capabilities can be built to address privacy and safety risks. Marcela emphasized the importance of starting with integrity and provenance as a foundation for demonstrating other model properties, aligning with regulatory requirements for transparency and evidence.

**Model Integrity Frameworks Overview:**

Marcela discussed the current state of model integrity frameworks, highlighting the use of digital signatures through formats like Intoto and transparency logs like SigStore. She explained the need for addressing provenance and integrity in machine learning models, focusing on transparency and cryptographic auditing. Marcela also mentioned the Atlas Framework's role in addressing stakeholder needs, particularly for model producers and ML-as-a-service providers, while noting that privacy, safety, and model quality are additional properties that should be built on top of provenance and integrity.

**Atlas: Provenance and Security Framework:**

Marcin explained the development of Atlas, which includes two preliminary building blocks: C2PA (Coalition for Content Provenance and Authenticity) for tracking content modifications and a hardware foundation using Intertrust domain extension for memory encryption and integrity. He outlined three models within Atlas: a provenance model for tracking artifacts and generating metadata, a verification model for cross-validation of signatures and manifests, and a security foundation leveraging Intertrust for stack integrity and attestation. Marcela began to summarize how these components work together to provide end-to-end lifecycle transparency, though her full explanation was cut off at the end of the transcript.

**Atlas TDX Trust Implementation Overview:**

Marcela explained the implementation of Atlas prominence modules running alongside pipelines within Intel TDX VMs for hardware-based trust, with monitoring and signed metadata collection stored in transparency logs. Marcin added that they currently have examples using MNIST and BERT models, with plans to expand to more LLM fine-tuning pipelines, though additional testing framework iterations are needed. The team confirmed they train and run inference models using FHI from Microsoft, focusing on smaller models for efficiency, and store verification proofs for test processes.

**Privacy-Proof Machine Learning Solutions:**

Liang asked about the relationship between synthetic data generation and privacy, and Marcin explained how cryptographic methods and hardware like Intel's can be used to prove data integrity and protect privacy during machine learning model training. Marcin and Marcela discussed how their solution can provide assurance through hardware attestation and provenance tracking, though additional layers would be needed for complete confidentiality when transmitting data between different systems. Marcin positioned their current implementation as a proof of concept rather than a full product, with potential use cases including model verification in public cloud environments and fine-tuning models for different departments, particularly in edge computing scenarios.

**Atlas Security Integration Discussion:**

The team discussed the integration of Atlas, a security solution, with Google Cloud and TDX models. Marcin and Marcela explained that while the current implementation focuses on CPUs and supports TDX, it can also function as a software-based solution without hardware support. They clarified that the solution currently only supports TDX but could be extended to support other hardware security modules. The discussion also touched on the differences between TDX and Intel SGX, with Marcela noting that TDX's VM-level granularity makes it more suitable for their use case than SGX's process-level approach. Tina suggested exploring collaboration with the OpenSSF and potentially contributing code to the PET initiative.

**Regulatory Compliance Challenges in Energy:**

Kirubhakaran, representing Sunoco in the energy industry, shared his perspective on regulatory compliance challenges, emphasizing the importance of balancing public rights, regulatory frameworks, and business needs. He highlighted issues such as evolving technology outpacing regulations, data silos, overlapping requirements due to global regulations, and the impact of legacy systems on compliance and transparency. Kirubhakaran expressed his willingness to engage in discussions and provide insights to help address these challenges.

**Codebase Review and Issue Resolution:**

The team discussed technical issues in two codebases, with Liang and Flynn reviewing 7 issues in one repository and Danyu reviewing 8 issues in another. Tina assigned all identified issues to the respective team members for resolution through pull requests. The team also discussed uploading presentation slides to the wiki for easier access, and there was a brief discussion about repository access issues that were later resolved.

</details>

<details>
<summary>Technical meeting #7</summary>
Thursday, Sep 4, 10:00 America/Los_Angeles

**Agenda**

1. Additional TSC members election result, https://lists.privacyenhancingtech.org/g/technical-discuss/message/26, 10 mins

2. Problem Statement update, https://github.com/privacy-enhancing-technologies/Privacy-Enhancing-Technologies-Initiative/wiki/PET-Initiative-Documents,all, 20 mins

3. Review paperwork of SynEval, Liang Cheng, eBay, Yuhong Liu, Yefeng Yuan, SCU, 15 mins

4. Draft community health documents for review, Tina Tsou, PET Initiative TSC member, 15 mins

5. AoB, all, 15 mins

**Participants**

Tina Tsou, TikTok

Yuhong Liu, SCU

Mike Bursell, LF CCC

Liang Cheng, eBay

Sunit Randhawa, CyberArk

Emanuele Ragnoli, Probably

Flynn Yuan, SCU

Mingshen Sun, TikTok

Ning Bao, TikTok

Zhou Li, UCI

Jamilu Abdullahi, Abu Dhabi Commercial Bank

**Meeting Summary**

**Quick Recap**

The PET Initiative technical meeting began with the announcement of new TSC members and covered various agenda items including compliance updates, paperwork reviews, and community health studies. The team discussed concerns about the Privacy-Enhancing Technologies initiative document and worked on defining a clear problem statement to guide the initiative effectively. The conversation ended with presentations on synthetic data generation frameworks, code donation plans to the Linux Foundation, and TSC approvals of new projects and community housekeeping documents.

**Next Steps**

Mike to write a brief framework for a technical problem statement for the PET initiative and share it with the group early next week.
Liang and Professor Liu to send the SynEval project materials to the mailing list as a record of the approved code contribution.
Tina to discuss with Linux Foundation about the code donation process for the SynEval project and communicate requirements back to Liang and Professor Liu.
Tina to change the community health documents from private to public.
Emanuele to fix his Zoom display name that incorrectly shows "IBM" in brackets.

**Summary**

**Path Initiative Technical Meeting Updates:**

The technical meeting of the Path Initiative began with the announcement of new TSC members, Emanuele and Liang, who were elected for the 2025-2026 term. Tina led the meeting and discussed the agenda items, including the compliance statement update, which Hirooub was unable to attend and will address next time. The team reviewed the paperwork for sync eval from eBay and SCU and discussed the community health studies for review. Sunit encountered an issue accessing a webpage due to potential firewall restrictions, and James was identified as the person responsible for resolving this.

**Refining PET Initiative Document:**

The team discussed concerns about the current state of a document meant to guide the Privacy-Enhancing Technologies (PET) initiative. Mike expressed that the document lacks a clear problem statement and is too narrative in nature, focusing more on domains rather than solutions or technologies. James suggested categorizing technologies by their typical use in end-to-end systems, while Emanuele compared it to the Linux Foundation's Confidential Computing Consortium (CCC) and questioned the document's purpose. The group agreed that before proceeding further, they need to clarify the document's intended purpose and determine what the first essential document should be to guide the initiative effectively.

**Privacy and Technology Problem Statement:**

The group discussed the need to define a technical problem statement for an initiative aimed at closing the gap between privacy regulations and technology. Liang explained that the initiative seeks to address evolving privacy regulations and enhance technology to balance data quality and privacy preservation. Mike offered to draft a simple problem statement outlining key issues, domains, and technologies without overcomplicating categorization. Mingshen confirmed that the existing document was a brainstorming tool and emphasized the need to abstract key challenges to form a focused problem statement.

**Warranty Document and Framework Collaboration:**

The team discussed a warranty document that Mike will revise, with plans to share it early next week and potentially meet with Ming Shen at the AI Infrastructure Summit in California. Yuhong Liu from Santa Clara University presented a document about a framework collaboration with eBay, which Tina requested to be shared with the team via email. The conversation ended with Yuhong preparing to share their screen to give a high-level overview of their project.

**Synthetic Data Evaluation Framework:**

The team presented a comprehensive evaluation framework for synthetic data generation, focusing on four aspects: statistical similarity to original data, utility for downstream applications, diversity to address underrepresented groups, and privacy protection. They have developed over 150 quantitative metrics and made the code available on Github, with a paper uploaded to archive. The project, sponsored by eBay and Colorado University, is open to external collaborations and aims to attract more stakeholders from companies interested in synthetic data privacy protection. The team is currently working on consolidating the 150 metrics into a single indicator and seeking industry input on the most useful metrics.

**Linux Code Donation Discussion:**

The team discussed donating code to the Linux Foundation, with Liang explaining that the current code is hosted by Santa Clara University and will be moved to the Linux Foundation while remaining under MIT 2.0 license. Mike clarified that a full donation would require more than just forking the code, including transferring GitHub admin rights and addressing branding/IP considerations, and suggested consulting with the Linux Foundation about their specific requirements. Tina confirmed that both Ning Bao and the foundation are comfortable with the contribution process, though they found it somewhat strict, and agreed to discuss the donation details further with the Linux Foundation.

**TSC Approves New Code Contribution Proposal:**

The Technical Steering Committee (TSC) approved a new code contribution proposal, with all voting members present and voting in favor. Mingshen requested that the proposal be shared on the mailing list to inform those not in the call. The TSC also reviewed and approved several community housekeeping documents, including updates to the code of conduct, contributing guidelines, and security policies. The team discussed a 90-day contributor growth plan and agreed to make some documents public.

**Meeting Recordings**

https://zoom.us/rec/play/W1HRpufeqAYLwpq_tBl4sO6qLL1ZkT3jLC7kknaq0sHcrygoSZTOR2ml_7PsU-Q1se4yLllSlHnCeyHT.15KATUXoAXRue9oO?eagerLoadZvaPages=sidemenu.billing.plan_management&accessLevel=meeting&canPlayFromShare=true&from=share_recording_detail&continueMode=true&componentName=rec-play&originRequestUrl=https%3A%2F%2Fzoom.us%2Frec%2Fshare%2FlrzcQ-b4gZUgoU1ZAd5eshMqhFjn38JhfAGY_sEQf4oJnWk47_8irtTubSHKkdRn.xRvdwVLbap5X4aJK

</details>

<details>
<summary>Technical meeting #6</summary>
Thursday, Aug 21, 12:00 America/Los_Angeles

**Agenda**

1. Identity and provenance in PETs, Vint Cerf, Google, 10 mins

2. Additional TSC members election status update, voting needed, https://lists.privacyenhancingtech.org/g/technical-discuss/message/9, 5 mins

3. Problem Statement comments resolving, https://github.com/privacy-enhancing-technologies/Privacy-Enhancing-Technologies-Initiative/wiki/PET-Initiative-Documents, 10 mins, 

4. Code contribution, 10 mins

4.1 DP: https://github.com/privacy-enhancing-technologies/NetDPSyn, Zhou Li, UCI

4.2 Synthetic Data: Technical meeting #5, https://github.com/privacy-enhancing-technologies/Privacy-Enhancing-Technologies-Initiative/wiki/PET-Initiative-Technical-Meetings, Liang Cheng, eBay

5. Lightweight process, https://github.com/privacy-enhancing-technologies/Privacy-Enhancing-Technologies-Initiative/wiki/PET-Initiative-Subproject-Proposal-Process, Mingshen Sun, TikTok, 10 mins

6. AoB, 15 mins

**Participants**

Emanuele Ragnoli, Provably

James Honaker, OpenDP, Mozilla

Kirubhakaran Vyravan, Sunoco

Liang Cheng, eBay

Marcela Melara, Intel

Mingshen Sun, TikTok

Nancy Lee, SuperMicro

Ning Bao, TikTok

Ori Shadmon, AnyLog

Sanjay Jain, Stealth Mode

Tina Tsou, TikTok

Vinton Cerft, Google

**Meeting Summary**

**Quick Recap**

The meeting focused on enhancing online trust through identity verification and provenance management, with discussions on technical approaches like digital signatures rather than blockchain for establishing validity and the importance of strong authentication for privacy protection. Members reviewed updates to their problem statement document, discussed code contributions including Net DPC (a system for synthesizing network traces with differential privacy), and established a lightweight process for proposing new sub-projects to the PET initiative. The group also addressed licensing concerns for contributed code, scheduled future presentations on software supply chain information and confidential computing, and confirmed their next meeting for September 4th despite the Labor Day holiday.

**Next Steps**

Vint to add identity and provenance impacts into the technical problem statement document.
Ori and James to work on simplifying the technical problem statement document from structure level.
Ori to work with Mingshen to simplify the technical problem statement document.
Liang to determine the appropriate license for the C-Eval project by evaluating dependency libraries' licenses.
Tina to invite Liang to the meeting with Scott from LF on Monday to discuss licensing questions.
Tina to update the contribution process document to clarify that trademark transfer is not required.
Marcela to check with colleagues about presenting work on software supply chain information or confidential computing at the September 4th meeting.
Emanuele to inform the group if he can present something in September after returning from vacation.

**Summary**

**Identity and Provenance Online:**

Vint discusses the importance of identity and provenance in the online world, highlighting how distinguishing between humans and AI agents is becoming increasingly difficult yet socially important. He suggests that establishing social norms around identity disclosure could improve trust online, similar to how social engineering changed norms around smoking and seatbelt use. Tina asks if these provenance concerns should be included in their technical problem statement document, and Vint agrees, mentioning the C2PA effort that specifically addresses establishing provenance.

**Digital Security Beyond Blockchain:**

Vinton discusses online safety components including strong authentication methods to prevent impersonation. When asked about blockchain use for prominence management, Vinton expresses skepticism due to concerns about transaction rate scalability and the growing cost of storing information long-term, noting that Google uses blockchains only for specific applications like certificate tracking. He suggests digital signatures as a more reliable alternative to blockchains for establishing validity, and mentions the need to shift to post-quantum cryptography to preserve integrity for extended periods.

**Privacy Paradox and Authentication Challenges:**

James points out a paradox in privacy where knowing the source of information (provenance) is actually essential for ensuring privacy, as formal methods like differential privacy require attributing signals to individuals to prevent information leakage. Vinton agrees and adds that strong authentication is also important for access control, helping prevent impersonation and unauthorized information access. When Tina asks about existing identity management systems, Vinton explains that certificate authorities exist but are imperfect solutions due to technical vulnerabilities and corruption, citing a recent European debate where browser makers successfully argued to maintain their authority to evaluate and reject untrustworthy certificate authorities.

**TSC Election and Document Updates:**

Tina updates the group on the TSC member election status, noting that voting ends on August 23rd. The group discusses changes to the problem statement document, agreeing to include cloud computing for data privacy as Mike suggested. Several members mention their vacation schedules affecting their ability to contribute, with James returning from the mountains and Emanuele leaving for a hiking trip. Ori will work with Mingshen to simplify the document structure, and Tina adjusts editing permissions to allow Ori to make changes.

**Net DPC Code Contribution Update:**

Tina Tsou discusses the code contribution for Net DPC, a system that synthesizes high-fidelity network traces under differential privacy guarantees, which is now live in the organization's repository. Liang explains that they chose to develop C-Eval because no existing framework comprehensively evaluates synthetic data across multiple aspects including fidelity, diversity, and privacy. The team is currently working on finalizing the licensing for the project before sending an email to the Mini list. Tina then presents the lightweight process for proposing new sub-projects to the PET initiative, which includes verifying contributions via email to maintainers and TSC review, designed to address IP concerns from member companies.

**Document Signing and Licensing Discussion:**

Tina and Liang discuss document signing requirements for a project, deciding to clarify that certain documents don't need signatures by adding a note or removing them from the README to avoid confusion. They agree that companies can keep their trademarks when contributing to the technical project without transferring them to the Linux Foundation. Liang raises a question about determining the appropriate license for their project, noting they need to consider the licenses of 10-20 dependency libraries before finalizing their choice.

**Licensing and Contribution Discussion:**

Tina informs Liang about a meeting with Scott from LF next Monday to discuss licensing concerns, and she will resend the invitation to his eBay email. Liang explains they are worried about using libraries contributed by other organizations with more relaxed licenses. Tina mentions looking forward to the contribution about "single" that will work well with the DP part. The group confirms the next meeting will be on September 4th at 10 AM PT (1 PM ET) despite it being the week of Labor Day, and they will review action items including Wing adding identity and provenance impacts to the technical problem statement, completing the team member election, and addressing Liang's questions about contributed code for synthesis data.

**Software Supply Chain Security Presentation:**

Marcela offers to present her work on software supply chain information reduction related to software bill of materials or her work on confidential computing as an integrity mechanism for software and machine learning models. Tina tentatively schedules Marcela for September 4th, giving her two weeks to prepare, and mentions that the document they're working on is a living document that can incorporate existing work. Kirubhakaran introduces himself as an enrollment manager working in economic regulatory compliance who serves as an intermediary between entities and regulators, expressing interest in learning about technology initiatives that support better community outcomes.


</details>

<details>
<summary>Technical meeting #5</summary>
Thursday, Aug 7, 10:00 America/Los_Angeles

**Agenda**

0. Synthetic data proposal, Liang Cheng, eBay, 20 mins, https://github.com/SCU-TrustworthyAI/SynEval

1. TSC Call for nomination, all, 5 mins, https://lists.privacyenhancingtech.org/g/technical-discuss/message/5

2. Discussion on Problem Statement Document on Edge Data privacy, DP, MPC, 15 mins, Vint Cerf, Google; Zhou Li, UC Irvine; Neetu Jain, JPMorgan Chase; Marcela Melara, Intel; Mingshen Sun, Tina Tsou, TikTok; Ori Shadmon, AnyLog, https://github.com/lfpet/Linux-Foundation-Privacy-Enhancing-Technologies-Initiative/wiki/LF-PET-Initiative-Documents

3. "I Love PET" community hosted webinar recap, Frankie Berry, 10 mins, https://github.com/lfpet/Linux-Foundation-Privacy-Enhancing-Technologies-Initiative/wiki/LF-PET-Events#i-love-pets-webinar-july-22nd

4. Rename the repo to "[Privacy-Enhancing-Technologies-Initiative](https://github.com/lfpet/Privacy-Enhancing-Technologies-Initiative)"? because LF and Linux Foundation is reserved for funded umbrella projects, and PET Initiative is a technical project, not funded umbrella project.

5. Open discussion, all, 5 mins

**Participants**:

Liang Cheng, eBay

Moshe Shadmon, AnyLog

Emanuele Ragnoli, Provably

Heng Yin, UC Riverside

Jamilu Abdullahi, Abu Dhabi Commercial Bank

Mike Bursell, CCC

Mingshen Sun, TikTok

Ori Shadmon, AnyLog

Tina Tsou, TikTok

**Quick Recap**

Liang from eBay presented on synthetic data generation for protecting customer information while enabling data mining, introducing SynthEval, an open-source framework that evaluates synthetic data quality across fidelity, diversity, and privacy dimensions. The group discussed technical aspects including entropy measures, federated learning approaches, and the potential integration with Edge Lake for distributed data processing, while also addressing questions about seed data quality and the closed-loop evaluation system. Administrative matters were covered including TSC nominations, document revisions regarding data protection and confidential computing, project renaming requirements, and the setup of a Slack channel for team communication.

**Next Steps**

Liang to send an email to the mailing list about the synthetic data evaluation framework project, including IP considerations and licensing details for potential hosting under the PET initiative.
Mike to find and share the CCC project submission process with Tina as a reference for the PET initiative.
Mike to review and make changes to the confidential computing section in the problem statement document.
Tina to update the meeting invitation to include the agenda link.
Ori to work with Mingshen to simplify the problem statement document from a structural level.
Mike to ask his governing board about potentially joining the TSC and send an email about it.
Emanuele to set up a Slack channel for the PET initiative and ask Tina for the list of people to invite.
TSC nominees to submit their nominations by the deadline .
All members to help connect with tech giants like Google, Meta, Microsoft for supporting the PET initiative.
Moshe to follow up with Liang offline about Edge Lake and distributed data processing.

**Summary**

**eBay's AI Security Data Strategy:**

Liang from eBay introduces himself as working in global INFOSEC and security, focusing on protecting eBay from data breaches, especially in AI. He discusses the importance of synthetic data, explaining his interest in generating scalable, high-quality data with privacy preservation for both structural and unstructured data. Liang mentions that eBay has accumulated 30 years of transaction and bidding history data, representing valuable assets that can be mined.

**Synthetic Data Generation at eBay:**

Liang explains that synthetic data can address two key challenges: data scarcity despite increasing computing resources, and regulatory pressures around customer data protection. He describes how synthetic data generation at eBay involves using GAN models for structured data and large language models for unstructured content, with the generated data serving various downstream applications. Liang also introduces SynthEval, an open-source evaluation framework jointly developed by eBay and Santa Clara University that measures synthetic data quality across three dimensions: fidelity, diversity, and privacy protection.

**Amazon Synthetic Data Evaluation Demo:**

Liang presents a demo using Amazon product review data to showcase how their tools can refill missing data and evaluate synthetic data quality. The evaluation metrics include fidelity (how well synthetic data captures original data statistics), utility (whether downstream applications can use the data effectively), diversity (ensuring varied review content), and privacy preservation (measuring if synthetic data reveals information about real data). Liang concludes by mentioning that code is available and opens the floor for questions.

**Data Privacy and Entropy Metrics:**

Mike asks about established measures of entropy in the field, specifically regarding privacy metrics. Liang explains that entropy is one important indicator for data anonymization, with higher entropy values suggesting better anonymization, which regulators appreciate. When Moshe inquires about distributing processing closer to end users rather than centralizing data, Liang clarifies that eBay currently holds customer data in private on-premises data centers but is interested in federated learning approaches that would allow pre-processing on local devices before sending non-confidential information to centralized servers.

**Edge Lake and Synthetic Data Discussion:**

Moshe from anylog discusses Edge Lake, a project under LF that allows data to remain in place while creating a virtual layer for data logic, which could be relevant for Agentic AI and federated learning. Liang explains that eBay's synthetic data generation framework is still developing but is being used in limited scenarios like generating product reviews, with a closed-loop system that uses evaluation metrics to improve the prompting process. Jamilu asks about the importance of seed data quality for evaluations, and Liang encourages community contributions to the open-source framework. The group discusses the TSC nomination process with a deadline of 4 PM California time, and Mike offers to share CCC's established process for project submissions.

**Confidential Computing Document Review Meeting:**

Tina reviews changes to a document, discussing data protection, privacy, and confidential computing. Mike points out that MPC is not a subset of homomorphic encryption, and offers to make edits to the confidential computing section. Tina mentions they're waiting for major companies to join as supporting organizations before announcing at an event in late August or September. Ori agrees to work with Mingshen to simplify the document's structure. The group also discusses a community webinar with 16 speakers whose presentations are now available on demand.

**Project Renaming and Governance Discussion:**

Tina announces that Scott has advised renaming the project by removing "Links Foundation" as it's reserved for founding umbrella projects, while keeping it as a Links Foundation project. She reminds everyone about the TSC nomination deadline and clarifies to Mike that TSC membership is individual-based, not company-based. Emanuele offers to set up a free Slack channel for the group, noting that messages will delete after 90 days. Liang and Tina discuss licensing for project submissions, with Mike confirming that MIT licenses are acceptable to the Linux Foundation as long as they're OSI-approved.



</details>

<details>
<summary>Technical meeting #4</summary>
Thursday, July 24, 10:00 America/Los_Angeles

**Participants**:

Vint Cerf, Google

Zhou Li, UCI

James Honaker, Mozilla / OpenDP

Mike Bursell, CCC

Mingshen Sun, TikTok

Ori Shadmon, AnyLog

Tina Tsou, TikTok

Liang Cheng, eBay

Jamilu Abdullahi, Abu Dhabi Commercial Bank

**Meeting Description**:

****Agenda****: 

0. Discussion of contribution at NetDPSyn, Prof. Zhou Li, UCI, 10 mins [Paper link](https://dl.acm.org/doi/10.1145/3646547.3689011)
1. TSC Composition, volunteering from initial committers, all, 10 mins, 
2. Update of Problem Statement Document on Edge Data privacy, DP, MPC, 10 mins, Zhou Li, UC Irvine Neetu Jain, JPMorgan Chase; Marcela Melara, Intel; Mingshen Sun, Tina Tsou, TikTok; Ori Shadmon, AnyLog, https://github.com/lfpet/Linux-Foundation-Privacy-Enhancing-Technologies-Initiative/wiki/LF-PET-Initiative-Documents
3. "I Love PET" community hosted webinar recap, Frankie Berry, 10 mins, https://github.com/lfpet/Linux-Foundation-Privacy-Enhancing-Technologies-Initiative/wiki/LF-PET-Events#i-love-pets-webinar-july-22nd
4. Open discussion, all, 5 mins

**Quick Recap**

The meeting covered research on applying differential privacy to protect network trace data, with Professor Zhou presenting a method for synthesizing tabular data while maintaining privacy and accuracy. The team discussed governance structures and technical challenges related to data privacy, including differential privacy, homomorphic encryption, and federated learning, while exploring potential integration with multiparty computation. The group also addressed open source initiatives, community contributions, and collaboration efforts, particularly focusing on OpenDP as a community-driven project for establishing differential privacy standards.

**Next Steps**

Zhou to update the meeting agenda page with paper link and Q&A

Tina/Mingshen to draft concrete process for TSC process

Vint to write paragraph describing confidential computing method for multi-party data sharing

Ori to review and potentially reorganize/simplify the problem statement document

James to review and provide input on sectors/verticals for privacy use cases

James to edit OpenDP section of the document

Team to categorize and simplify the core PET domains section in the problem statement document

Team to add more description about homomorphic encryption in the problem statement document

Team to format and make more readable the governance structure section for PET adoption

Team to add reference links for Edge Lake and Edge data privacy

Team to post YouTube recording link of the webinar to the event details page

Team to create Slack channel for the group

**Summary**

Differential Privacy in Network Traces:

Professor Zhou presented research on applying differential privacy to protect private information in network traces, highlighting the challenges of data sharing in network applications. He explained that while generative adversarial networks were previously used for data synthesis, they could still leak sensitive information. The new approach involves using differential privacy to protect data, which is more efficient and better for privacy protection. Zhou's student at UCI led most of the research work, and the next steps involve contributing the developed code to the LFX repo.

Differentially Private Tabular Data Synthesis:

Zhou presented a method for synthesizing tabular data while ensuring differential privacy by first extracting marginals and then adding noise to the marginal tables. The approach was shown to be effective for network data, achieving accuracy comparable to training on raw data but without privacy concerns. Zhou also highlighted that their method is faster than other approaches like GAN-based methods, which are more suitable for image data.

Data Synthesis Project Update:

Zhou presented updates on a data synthesis project that maintains privacy while preserving temporal patterns, which is currently hosted in a student repository at UCI. He outlined plans to improve the user interface, address bugs, and develop more generic methods for tabular data beyond network traces. Tina confirmed that the project would follow the normal foundation process, with a proposal to be drafted and reviewed by the community in about a week. Vint raised a question about how the noise addition process preserves important data patterns, which Zhou did not fully address.

Differential Privacy and Noise Mechanisms:

Zhou explained the concept of differential privacy, focusing on how noise is added to data to protect user privacy while maintaining utility. He described the balance between privacy and utility through the privacy budget and noise mechanisms, particularly using Laplace noise. James raised questions about the relationship between sampling error and the noise added for privacy, and Zhou explained their approach to optimizing noise for one-way marginals while avoiding issues like the "noisy arrow" problem. They discussed the trade-offs involved in selecting which marginals to include and how to minimize overall bias.

Proposal Process and TSC Involvement:

The team discussed the process for preparing a proposal, including providing project details, clarifying license considerations, and identifying maintainers and contributors. Tina outlined the steps for community review and submission, emphasizing the need for a sponsor from the TSC. The group also addressed TSC composition, with Tina inviting volunteers from initial committers and contributors to join. Mike expressed interest in joining the mailing list to track technical developments.

Edge Data Privacy Challenges Update:

The team discussed updates to the problem statement document on edge data privacy, with contributions from Ori and Professor Lee. They explored various technical challenges, including differential privacy (DP) and federated learning, and discussed the potential integration of MPC (Multiparty Computation) with other privacy techniques. Vint shared Google's approach to MPC using confidential computing, which involves encrypted data and program execution in a secure environment to protect privacy. The team agreed to continue adding visualizations and links to relevant resources to enhance understanding of the challenges.

Privacy Initiative Problem Statement:

The group discussed creating a technical problem statement for a privacy initiative, with Tina explaining it should be accessible to non-engineers while providing detailed technical solutions. James suggested organizing the content into three main privacy areas: data joining, computation, and output release, while Vint offered to write a paragraph describing a specific method for multi-party information sharing. The team agreed to maintain a three-stage approach similar to the IETF process, with Tina and James expressing willingness to contribute to different sections of the document.

Homomorphic Encryption: Challenges and Progress:

The group discussed the state of homomorphic encryption, with Zhou explaining that while multiparty computation (MPC) represents a more efficient subset of fully homomorphic encryption (FHE) suitable for real-world applications, FHE still faces significant computational challenges that may require specialized hardware like ASIC accelerators. Zhou mentioned that projects like Darpa's previous efforts have shown promise in this area, though deploying such solutions at scale remains challenging. Liang joined the meeting after returning from a trip and mentioned having previously shared a pre-recording about synthetic data, though the specific details weren't discussed in this segment.

Differential Privacy and Data Protection:

The team discussed differential privacy and its role in protecting data algorithms rather than personal data, with Liang and Zhou explaining that it prevents inference of individual information through query protection. Vint offered to provide a comparison between homomorphic encryption and differential privacy, which he would forward to Tina. Ori explained edge data privacy concepts, highlighting that data remains private when processed locally at the edge rather than being centralized in the cloud. Mingshen suggested reorganizing the core pet domains section to clearly separate core technologies (like differential privacy and federated learning) from their application challenges in different scenarios.

Governance and Integration Challenges:

The meeting focused on discussing governance structures for pet adoption, data privacy, and integration of air development and regulation. Participants, including Jamilu from Abu Dhabi Commercial Bank, discussed challenges such as scalability, performance, usability, accessibility, and regulatory compliance. The group identified overlapping use cases in smart cities, government cloud, public sector data sharing, and healthcare. Ori volunteered to reorganize and simplify the document, while James agreed to review and discuss sectors and verticals.

OpenDP Community Initiatives Update:

The meeting focused on open source initiatives, community contributions, and collaboration efforts, particularly highlighting OpenDP as a community-driven project aiming to establish standards and practices for differential privacy. Tina discussed the success of a recent webinar that attracted over 50,000 views and mentioned plans for upcoming announcements at the Open Source Summit Europe in Amsterdam, pending support from major tech organizations. Liang inquired about the inclusion of synthetic data within the initiative's scope, expressing interest in anonymization techniques, and Tina confirmed that contributions in this area would be welcome. The group also discussed the process of becoming a supporting organization, which involves a simple email application with no fees, and addressed the need for additional supporting organizations to strengthen the initiative.
</details>

<details>
<summary>Technical meeting #3</summary>
Thursday, July 10, 10:00 America/Los_Angeles

Meeting Description:

Participants:

Manu Fontaine, CEO, Hushmesh

Ori Shadmon, AnyLog

Jenny Lee, Perforce Delphix

Zhou Li, UC Irwin

Tom Syth, Perforce Delphix

John Sender, Informatica

Nick Carter, Vonage

Sachin Bhakar, Shell

Tina Tsou, TikTok

****Agenda****: 
1. TSC Composition, volunteering from initial committers, all, 10 mins, 
2. Update of Problem Statement Document, 10 mins, Neetu Jain, JPMorgan Chase; Marcela Melara, Intel; Mingshen Sun, Tina Tsou, TikTok; Ori Shadmon, AnyLog, https://github.com/lfpet/Linux-Foundation-Privacy-Enhancing-Technologies-Initiative/wiki/LF-PET-Initiative-Documents
3. "I Love PET" community hosted webinar, Frankie Berry, 5 mins, https://github.com/lfpet/Linux-Foundation-Privacy-Enhancing-Technologies-Initiative/wiki/LF-PET-Events#i-love-pets-webinar-july-22nd
4. Open discussion, all, 5 mins

**Meeting Summary**

Quick Recap
The meeting began with introductions and discussions about privacy-enhancing technology, including a startup presentation on automated encryption key management and the formation of a Technical Steering Committee. The group reviewed various technical initiatives including a mesh system for secure communication and discussed upcoming events including a webinar on AI adoption and Linux Foundation initiatives. The conversation ended with planning for future meetings, discussions about documentation updates, and preparations for an upcoming seminar, including speaker arrangements and logo requirements.

Next Steps
All attendees to subscribe to the mailing list for meeting notifications and updates.
Ori to create a Slack channel for the group within the Linux Foundation Slack.
Manu to review the problem statement document and provide input on edge data privacy solutions.
Zhou (Joe) to review the problem statement document and add content related to DP, FL, and MPC.
Zhou (Joe) to reply to Frankie's email and provide speaker information for the July 22nd webinar.
John to ask internally for Informatica's PNG logo and provide it to Tina or update the Wiki page.
Zhou (Joe) to find and add the official UC Irvine logo URL to the Wiki page.
All attendees to review the problem statement document and provide feedback or additions within two weeks.
Ori to discuss with Manu how to leverage Hashmesh for edge data privacy use cases and reflect this in the problem statement.
Tina to consider creating a skeleton of the white paper based on the maturity of the problem statement at the next meeting.
John to bring technical team members to the next meeting for more in-depth discussions.
Summary
Privacy-Enhancing Encryption Key Management:
The meeting focused on discussing privacy-enhancing technology and cryptographic security. Manu and Tina introduced their startup, Hush Mash, which aims to automate global-scale encryption key management. They encountered some technical difficulties with the meeting scheduling and reminder system, which Tina investigated. The group discussed the importance of subscribing to the mailing list to stay informed about future meetings.

Team Introductions and Roles Overview:
The meeting began with Tina introducing herself and other participants, including Sachin, Tom, Joe, Jenny, John, Ori, and Manu, who shared their roles and backgrounds. Sachin discussed his work at Shell leading open-source efforts, while Tom and Jenny, both from Perforce, expressed interest in the meeting's purpose. Manu, a cybersecurity startup founder, highlighted their extensive use of confidential computing technology. The introductions aimed to familiarize newcomers with the group and set the stage for further discussions.

TSC Volunteer Recruitment Meeting:
The Technical Steering Committee (TSC) composition meeting was held to gather volunteers for the committee, which is composed of key contributors and committers. Several members, including Ori, Zhou, and others, expressed interest and agreed to join, while some, like Manu and Jenny, needed more information before committing. Tina explained the TSC's responsibilities, including setting technical strategy, resolving disputes, and communicating project status, and encouraged attendees to read the charter for further details. The conversation ended with a brief discussion about updating the privacy statement document, with Ori set to present updates made since the last meeting.

Community Data Privacy Document Review:
Ori and Tina discussed a document on spending in different areas of community work, with Ori focusing on federated learning and data privacy. They reviewed use cases, including smart cities, healthcare, and biomedical research, emphasizing the importance of data privacy in these areas. Ori suggested combining different parts of the document into blog posts for publication, and Tina agreed to mark it as a draft for further comments.

Linux Foundation AI Webinar Planning:
Tina discussed the upcoming webinar on July 22-25, which aims to activate the Linux Foundation's pet community and promote AI adoption. She mentioned that 10 speakers have been confirmed, including representatives from Google, eBay, ServiceNow, Visa, and Urban, with more speakers still being recruited. The event will be a half-day webinar from 10 AM to 2:30 PM, featuring 20-minute talks from 12 different speakers. Tina also invited Manu to discuss Hashmish, a CCC member, and encouraged newcomers to share their thoughts on privacy, security, and AI-related initiatives.

Mesh System for Secure Computing:
Manu explained a new approach to internet security called the "mesh" system, which replaces traditional web servers with confidential computing servers that encrypt data from the start using unique keychains. The proposed system includes a Universal Name System and Universal Certificate Authority to automate naming, resolution, and key management at scale, while maintaining privacy and security through hardware-level encryption. The architecture is designed to be hierarchically recursive and operates at the smallest possible attack surface by verifying servers cryptographically at the chip level.

Mesh Infrastructure for Secure Communication:
Manu presented a proposal for a talk on the 22nd about a mesh infrastructure that enables encrypted communication between various entities, including humans and AI agents. He demonstrated a messaging app built on this infrastructure and invited others to try it. Ori expressed interest in potential collaboration and requested a 2-page document about the mesh. Tina highlighted the potential of the mesh for edge data privacy and mentioned ongoing work in related areas. The group discussed creating a Slack channel for further communication, and Manu explained the current limitation of the mesh to 9 participants in a chat space.

Meeting Expansion and Mentorship Updates:
The group discussed plans to accommodate larger meeting groups in the coming month and agreed to include technical discussions in future meetings, with John noting his limited ability to contribute due to his role as a salesperson for TikTok. Tina mentioned that a mentorship program submitted to Denis Foundation is awaiting approval, and Zhou provided feedback on the program's text, highlighting his research areas including DP, FL, and MPC. The conversation ended with a brief discussion about acknowledging contributors and welcoming further professional contributions from Zhou.

Meeting Subscription and Schedule Updates:
The team discussed subscription and notification settings for their meeting invites, with Tina guiding others on how to subscribe through the wiki page on GitHub. They confirmed the next meeting would be held bi-weekly on July 24th at 10 AM California time, and agreed to use the session to recap a webinar scheduled for July 22nd.

Province Statement and Mesh Updates:
The team discussed updates to a province statement document, with Tina and Ori having already contributed their parts. Manu expressed difficulty in balancing his involvement with CCC and his startup responsibilities, but agreed to explore how the mesh could address edge data privacy use cases. The group decided to wait two weeks to assess whether the province statement was mature enough to create a white paper, with Ori tasked to review the mesh's potential solutions. Tina also requested John to subscribe to the Mini list and bring technical team members for future discussions on problem statements and technical details.

Seminar Preparation and Logistics:
The team discussed seminar preparations, including uploading speaker information and bios. Tina confirmed that Zhou's name was included in the schedule and mentioned that they had secured a keynote speaker, the "father of the internet." The group also addressed the need for supporting organizations to provide their logos in PNG format, with John agreeing to check internally and provide Informatica's logo. Zhou agreed to verify and update the correct URL for the UC Riverside logo.
</details>

<details>
<summary>Technical meeting #2</summary>

Thursday, June 26, 10:00 America/Los_Angeles

Meeting Description:

****Agenda****: 
1. Recap the LF PET BoF, Tina Tsou, 10 mins, https://github.com/lfpet/pet/wiki/PET-Events
2. TSC, all, 20 mins 
3. Preparation of Problem Statement Document, 10 mins, Neetu Jain, JPMorgan Chase; Marcela Melara, Intel; Tina Tsou, TikTok, Ori Shadmon, AnyLog
4. "I Love PET" community hosted webinar, Frankie Berry, 5 mins
4. Open discussion, all, 5 mins

****Participants****

Neetu Jain, JPMorgan Chase
Ori Shadmon, AnyLog
Frankie Berry, Copper Lanterns
Mingshen Sun, TikTok
Ning Bao, TikTok
Tina Tsou, TikTok

**Meeting Summary**

**Quick Recap**
The meeting began with agenda setting and technical discussions, including a recap of the FPAD meeting and plans for a community-hosted webinar. The team engaged in discussions about privacy-focused projects and technical presentations, while also addressing GitHub access and contributor identification for the Technical Steering Committee (TSC). The conversation ended with a review of a draft technical problem statement document and discussions about TSC formation, including the need for employer clearance for some participants.

**Next Steps**
Tina to upload the presentation document to the events section of the wiki.
Tina to contact potential TSC members individually to gauge their interest and availability for regular participation.
Tina to create a Google Doc version of the problem statement document for collaborative editing.
Neetu to seek clearance from employer for TSC participation and update the team.
Frankie to create a new entry in the Pets event section of the wiki for the community hosted webinar.
Ori to discuss with his team and confirm who will present on Federated learning at the webinar.
Neetu to explore potential speakers from the FinOS community for the webinar.
All team members to consider speaking at the webinar and inform Frankie if interested.
All team members to subscribe to the mailing list to receive calendar invites for future meetings.

**Summary**

**BoF Recap and Agenda Planning**:
The meeting began with Tina addressing technical difficulties and introducing the agenda, which included a recap of the FPAD meeting, preparation for the province statement document, and an open discussion. Frankie mentioned the community-hosted webinar idea for July 20th, which Tina added to the agenda. Tina then reviewed the FPAD meeting recap, noting that 14 people attended. The conversation ended with a brief overview of the agenda items and time allocation for each topic.

**Privacy Projects and Community Engagement**:
The meeting covered a roundtable discussion on privacy-focused projects, including MPC and DP applications, and emphasized the importance of community engagement and open source contribution. Tina updated the GitHub README link and announced plans for an official announcement in Europe in August, while also reaching out to potential partners like Google, Microsoft, and Meta. The team discussed monitoring privacy regulations in different countries and highlighted technical presentations on privacy-preserving technologies and data-driven insights without compromising privacy. The conversation ended with a discussion on GitHub access setup and the need to identify contributors and committers for the Technical Steering Committee (TSC).

**TSC Composition and Engagement Discussion**:
Tina presented a list of contributors to the project, including several individuals from various organizations who have made technical contributions. Mingshen raised a question about the TSC's involvement and engagement, suggesting that potential members should be contacted to confirm their interest and willingness to participate actively. They agreed to start a thread for the TSC and invite interested contributors to the next meeting to discuss their involvement and draft the TSC composition document for consensus.

**Technical Problem Statement Review Meeting**:
Tina presented a draft technical problem statement document and outlined its structure, including sections on executive summary, technical challenges, federated learning, MPC, edge data privacy, governance structure, AI development, and cross-cutting concerns. The team agreed to use Google Docs for collaborative editing rather than the wiki. Neetu Jain expressed the need to get employer clearance for open source project participation, which might not be ready by the next meeting, but she will keep the team updated. The group also discussed the formation of the Technical Steering Committee (TSC), with members committing to bi-weekly meetings and a document to be drafted for consensus.

</details>
<details>
<summary>Technical meeting #1</summary>

Wednesday, June 11th, 10:00 America/Los_Angeles

Repeats: Every 14 days at 10:00 America/Los_Angeles

Meeting Description:
Agenda: 
1. Recap the LF PET Initiative governance documentation, Tina Tsou, 10 mins, https://docs.google.com/document/d/1cfToNLRbOSf3n_tLMuEkCVUqzErYy-FhnROTNkjlDAI/edit?tab=t.0
2. Problem statement, Mingshen Sun, 20 mins 
3. Shadow AI, Dineshwar Sahni, Visa, 10 mins
3. BoF in OSS NA, Tina Tsou, 10 mins, https://github.com/lfpet/pet/wiki/PET-Events
4. Open discussion, all, 10 mins



**Participants**:

Tina Tsou, TikTok

Dineshwar Sahni, Visa

Emanuele Ragnoli, Provably

Frank Berry, ITPulsBrand

Frankie Berry, CopperLanterns

Heng Yin, UC Riverside

Mingshen Sun, TikTok

Ori Shadmon, AnyLog

Ning Bao, TikTok

Zhou Li, UC Irwin

**Recording and Transcript**

https://zoom.us/rec/share/EVsfx2beLX5XHLCpliUIJI0k_Tx61OF9EcYoRAAoewV-5smrTzEjglVdkCe-dUEy.ec4a1N5qKgyyI01x

**Meeting Summary**

**Quick Recap**

The meeting focused on privacy-enhancing technologies and AI security challenges, with discussions on governance structures, open-source solutions, and the need for balancing innovation with security measures. Participants shared insights on managing data at the edge, training developers in AI security, and addressing privacy concerns in various contexts, including city utilities and regulated industries. The group also planned future events and collaborations to further explore these topics and develop effective frameworks for privacy and security in AI development.

**Next Steps**

Mingshen to summarize and send out a summary email to the mailing list about the collection of problem statements from different industries.
Mingshen to create and maintain a living document for problem statements based on input from various industries.
Tina to set up a Zoom meeting for remote participation in the Birds of a Feather (BoF) session at OSS North America on June 24th.
Tina to work with LF Event team to explore the possibility of live streaming the BoF session.
Tina and Mingshen to work on the meeting notes based on the meeting recording.
All participants to review and update the meeting notes as needed.
All interested parties to mark their calendars for the BoF session on June 24th at OSS North America in Denver.
All interested parties to consider attending the Open Source Summit in Europe in Amsterdam on August 26th for a larger announcement of the initiative.
**Summary**

**Meeting Access and Setup Tutorial**:

The meeting began with Tina addressing the private setting of the meeting, which she had changed to open access. She confirmed that the meeting would be recorded and provided the agenda link through GitHub. Tina guided Ori through accessing the shared link and screen-sharing setup, ensuring that all participants could follow along with the agenda.

**Privacy Technologies Governance Discussion**:

The meeting focused on discussing the privacy-enhancing technologies (PET) initiative, including its governance structure and TikTok's past contributions in the field. Tina presented the technical charter, outlining the mission to develop privacy technologies and the roles of the Technical Steering Committee (TSC). Mingshen shared TikTok's history of investing in privacy research and open-sourcing various projects, including differential privacy and multi-party computation tools. The discussion concluded with Ori mentioning the need to explore privacy requirements and challenges from the perspective of city utilities, indicating a desire to expand the initiative's scope to address diverse user needs.

**Edge Lake: Edge Data Management**:

Ori presented Edge Lake, an open-source solution for managing data at the edge, allowing users to process data locally instead of sending it to the cloud. The product aims to reduce costs and provide enhanced security options, particularly for government clouds. Tina suggested creating a wiki or documentation to compile the province statements shared by the community into a single document, and Mingshen volunteered to take on this task.

**AI Security Training Strategy Discussion**:

Dineshwar discussed the importance of training software developers and AppSec engineers to manage risks associated with AI, emphasizing the need for a unified approach to security. He shared his screen to illustrate his points but encountered some technical difficulties with screen sharing. Despite the initial issues, the meeting continued with Dineshwar explaining his perspective on AI and security risks, and Tina and Mingshen assisting with technical aspects.

**AI Security Governance Framework**:

Dineshwar discussed the challenges of maintaining software security while using AI-based open-source models, highlighting the rapid growth of available models and the need for effective governance and control, especially in regulated industries. He emphasized the importance of balancing speed of innovation with security, noting that 60-80% of code relies on open-source libraries, and proposed a framework that provides guidelines rather than just gates to address these challenges. Dineshwar also stressed the need for better training and equipping developers and product security engineers to identify and prioritize vulnerabilities early in the development cycle.

**AI Security and Developer Productivity**:

Dineshwar discussed the impact of AI tools on developer productivity, noting a 30-40% increase in throughput, but highlighted concerns about security risks such as unsanctioned AI usage, model hallucinations, and supply chain attacks. He emphasized the need for developers and security practitioners to ensure secure AI practices, including controlling model vulnerabilities and preventing data poisoning. Tina provided technical support to help Dineshwar share his screen during the meeting.

**Balancing AI Development and Security**:

Dineshwar discussed the need to balance rapid AI development with effective governance and security measures. He emphasized the importance of breaking down silos, implementing centralized AI policies, and ensuring that security practices are integrated into the development process from the start. Dineshwar highlighted the success of their DevSecOps approach, which led to a 30-40% increase in development speed, and stressed the need for continuous improvement and training of developers as security champions.

**Agentic AI Privacy Challenges**:

The meeting focused on privacy and data security challenges in the context of agentic AI, with Dineshwar emphasizing the importance of balancing privacy with development speed. Tina discussed the creation of a problem statement document and shared details about an upcoming Birds of Feather (BoF) session at the Open Source Summit North America in Denver on June 24th. The group also discussed potential remote participation options for those unable to attend in person, and Emanuele inquired about the official announcement of the technical group, which Tina clarified would be made at a later date.
</details>