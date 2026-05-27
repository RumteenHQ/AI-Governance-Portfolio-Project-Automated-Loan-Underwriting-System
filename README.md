# Cyber Pros AI Governance Portfolio Project: Automated Loan Underwriting System (Rumteen Tebyanian)

## Executive Summary

I served as the **AI Governance Lead** for a fictional high-risk AI governance assessment involving Meridian Financial Services, a mid-sized financial services company piloting an automated loan underwriting system.

The system uses a third-party AI model, **CrediSure Credit Decision Engine v2.3**, to evaluate small business loan applications and produce one of three outcomes:

- Auto-approve
- Auto-deny
- Route to manual review

Because approximately **94% of applications are processed automatically** and the system affects access to credit, I classified this as a **high-risk AI use case** requiring governance review before production deployment.

My final recommendation was:

> **Proceed with conditions. Meridian should not approve unrestricted production deployment until fairness testing, proxy-bias review, reason code validation, human oversight triggers, appeal procedures, vendor evidence review, monitoring thresholds, and governance committee approval are completed.**

<img width="1401" height="923" alt="Screenshot 2026-05-26 at 6 32 31 PM" src="https://github.com/user-attachments/assets/c11420a3-a9d5-465d-853b-71984f6d607f" />

> **Caption:** This screenshot shows the EU AI Act FRIA summary for the Meridian Automated Loan Underwriting System, including stakeholder consultation status, flagged rights, risk score, and conditional approval recommendation. 

## Frameworks Applied

| EU AI Act | NIST AI Risk Management Framework | ISO/IEC 42001 |
|---|---|---|
| High-risk AI classification | Governance roles and responsibilities | AI management system scope |
| Fundamental Rights Impact Assessment | System context and intended use | Organizational roles and responsibilities |
| Human oversight| Risk measurement and testing evidence | AI risk assessment |
| Logging | Risk prioritization and treatment | AI risk treatment |
| Explanation to affected persons | Human-AI oversight | Management review |
| Fundamental Rights Impact Assessment |  | AI system lifecycle management |
| Appeal and contestability|  | Third-party AI risk management |
| Deployment conditions |  | |


This portfolio demonstrates my ability to perform practical AI governance work for a high-risk AI system.

Specifically, this project shows that I can:

- Lead an AI governance review for a high-risk AI use case
- Document an AI system profile and governance intake record
- Identify and assess AI risks related to fairness, explainability, automation, vendor risk, and human oversight
- Apply EU AI Act, NIST AI RMF, and ISO/IEC 42001 concepts in a practical way
- Review third-party AI model and vendor governance concerns
- Design human oversight, exception review, and appeal procedures
- Prepare an executive-ready production readiness recommendation
- Use AI governance tooling to organize evidence, risks, policies, and framework assessments

---

## Central Governance Question

This portfolio answers one central question:

> **Should Meridian Financial Services approve production deployment of a 94% automated AI loan underwriting system?**

My answer:

> **Not for unrestricted production deployment. The system may proceed only with conditions because the current governance evidence does not fully support safe, fair, explainable, accountable, and well-monitored deployment.**

## Portfolio Artifacts

| Artifact | Purpose | Link |
|---|---|---|
| AI System Profile and Intake Record | Documents system purpose, users, affected groups, data, vendor, and risk classification. | [View Artifact](https://docs.google.com/document/d/1hXe6iNGRV8zj1DYXNj1x0N_1WK-a7Pj3/edit?usp=drive_link&ouid=111181077344039417532&rtpof=true&sd=true) |
| AI Risk Register and Mitigation Summary | Documents key AI risks, severity, controls, residual risk, and recommendations. | [View Artifact](https://docs.google.com/document/d/1dMTmxx2w9NZOQ10eXE_qnsqQVQEHEzog/edit?usp=drive_link&ouid=111181077344039417532&rtpof=true&sd=true) |
| Human Oversight and Appeal Procedure | Defines human review triggers, override authority, escalation, and applicant appeal process. | [View Artifact](https://docs.google.com/document/d/15zfYwN_bLJRucByRyCggyK5jVdINPxes/edit?usp=drive_link&ouid=111181077344039417532&rtpof=true&sd=true) |
| Third-Party Vendor and Model Review | Evaluates CrediSure AI vendor risk, model limitations, and required evidence. | [View Artifact](https://docs.google.com/document/d/1Yyw5y4FjOOiS6f5qmDgKRKNI9Ens3ntR/edit?usp=drive_link&ouid=111181077344039417532&rtpof=true&sd=true) |
| Production Readiness Decision Memo | Provides final executive recommendation. | [View Artifact](https://docs.google.com/document/d/1UQWhteKYWQ8qasPabIG-IFrgAgAtAuY9/edit?usp=drive_link&ouid=111181077344039417532&rtpof=true&sd=true) |
| Final VerifyWise Portfolio Report | Consolidated portfolio report generated from VerifyWise. | [View Report](https://drive.google.com/file/d/1nFkKmFqvY4AnxDNJW4kyzdltXI1IQ-o1/view?usp=drive_link) |

---

## Practical AI governance Skill Proof (Screenshots) 

### 1. Use Case Registration

<img width="764" height="753" alt="Create Use Case" src="https://github.com/user-attachments/assets/15a8f92e-924d-4b93-ac39-c65601fad861" />

> **Caption:** This screenshot shows the Meridian Automated Loan Underwriting System registered as a high-risk AI use case in VerifyWise.

**Skill demonstrated:** AI use case intake, risk classification, and governance workflow setup.

---

### 2. Model Inventory

<img width="815" height="739" alt="Add the Model to Model Inventory" src="https://github.com/user-attachments/assets/44f7bcbb-3419-49c0-8217-171a10bfdf74" />

> **Caption:** This screenshot shows the CrediSure Credit Decision Engine v2.3 documented in the model inventory.

**Skill demonstrated:** Model inventory documentation, model limitation tracking, and third-party AI model governance.

---

### 3. Dataset Record

<img width="764" height="753" alt="Datasets" src="https://github.com/user-attachments/assets/815cbdac-2ba0-49a9-b03d-1d0e34d4ffae" />

> **Caption:** This screenshot shows the Small Business Loan Underwriting Dataset documented with data purpose, source, PII status, known bias concerns, and mitigation approach.

**Skill demonstrated:** Dataset governance, PII awareness, data source documentation, and bias mitigation planning.

---

### 4. AI Risk Register

<img width="1507" height="738" alt="Risk register" src="https://github.com/user-attachments/assets/1fe5d986-1f4c-4a2a-8565-395bcfaa043c" />

> **Caption:** This screenshot shows the six priority AI risks documented for the Meridian Automated Loan Underwriting System.

**Skill demonstrated:** AI risk identification, risk rating, mitigation planning, residual risk analysis, and approval workflow documentation.

## Key Risks Identified

| Risk | Why It Matters |
|---|---|
| Discriminatory lending outcomes | The system may unfairly approve or deny applicants based on biased data, proxy variables, or historical lending patterns. |
| Proxy bias through credit and business variables | Variables such as geography, business age, industry, credit history, thin credit files, or cash-flow volatility may create unfair outcomes. |
| Weak explainability and incomplete reason codes | Meridian may be unable to explain automated denials, support appeals, or demonstrate compliance during review. |
| Accountability gaps in third-party AI deployment | Meridian remains responsible for deployment even if the vendor controls key model details. |
| Inaccurate automated denials | Qualified applicants may be incorrectly denied credit due to model error, incomplete data, or overly strict thresholds. |
| Lack of meaningful human oversight | Routing only 6% of applications to human review may be insufficient for a high-risk credit decision system. |

---

### 5. Vendor Record

<img width="576" height="528" alt="Vendor List" src="https://github.com/user-attachments/assets/30712114-cd1e-43e9-b5fb-7a2c82427223" />

> **Caption:** This screenshot shows the CrediSure AI vendor record documenting the third-party provider responsible for the credit decisioning model.

**Skill demonstrated:** Third-party AI vendor risk management and vendor governance documentation.

---

### 6. Framework Assessments

<img width="1490" height="548" alt="ISO 42001 Part 1" src="https://github.com/user-attachments/assets/60a62fad-a831-40bd-a641-4defd28dee7d" />
<img width="1490" height="960" alt="ISO 42001 Part 2" src="https://github.com/user-attachments/assets/df02ec1b-0080-44eb-9a3b-c40be6b5cd06" />

> **Caption:** This screenshot shows selected framework assessment progress for NIST AI RMF, ISO/IEC 42001, and EU AI Act governance requirements.

**Skill demonstrated:** Practical framework application and evidence-based AI governance assessment.

---

### 7. Fundamental Rights Impact Assessment (FRIA) Summary

<img width="1401" height="923" alt="The EU AI Act Assessment" src="https://github.com/user-attachments/assets/5eb055cf-466f-4805-bc2c-f4f266a9ccd4" />

> **Caption:** This screenshot shows the EU AI Act Fundamental Rights Impact Assessment summary for the Meridian Automated Loan Underwriting System.

**Skill demonstrated:** Fundamental rights risk assessment, high-risk AI review, human oversight analysis, and conditional deployment recommendation.

---

### 8. Final Report

[Rumteen Tebyanian_AI_Governance_Portfolio_Report.pdf](https://drive.google.com/file/d/1nFkKmFqvY4AnxDNJW4kyzdltXI1IQ-o1/view?usp=drive_link)

<img width="780" height="714" alt="Report" src="https://github.com/user-attachments/assets/21a33c3e-cdca-4f72-8bb4-6c34e961d01e" />

> **Caption:** This screenshot shows the final VerifyWise portfolio report generated for the Meridian Automated Loan Underwriting System.

**Skill demonstrated:** Governance evidence organization and final reporting.


## Final Recommendation

My final recommendation is:

> **Proceed with conditions.**

Meridian should not approve unrestricted production deployment at this time.

The system may move forward only if the following conditions are completed:

- Complete fairness testing and disparate impact analysis
- Complete proxy-bias review
- Validate denial reason codes
- Define mandatory human review triggers
- Establish appeal and reconsideration procedures
- Complete vendor documentation review
- Complete security and privacy review
- Define model and outcome monitoring thresholds
- Implement decision-level audit logging
- Establish incident escalation procedures
- Obtain governance committee approval

---

## Portfolio Conclusion

This project demonstrates my ability to evaluate a high-risk AI system from an AI governance, risk, and compliance perspective.

The Meridian Automated Loan Underwriting System offers business benefits, including faster decisions, improved consistency, and operational efficiency. However, because it affects access to credit and automates most decisions, it requires strong governance before deployment.

As AI Governance Lead, my assessment found that the system should not receive unrestricted production approval until Meridian completes required fairness, explainability, human oversight, vendor, monitoring, privacy, and governance controls.

This project reflects how I would support responsible AI deployment in a real organization.

---

## Disclaimer

This is a fictional educational portfolio project created for AI governance, risk, and compliance training. It does not represent legal advice, regulatory certification, credit decisioning advice, or an actual assessment of a real financial institution.
