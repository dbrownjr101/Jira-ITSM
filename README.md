---

# 🎟️ Enterprise ITSM Ticketing & Identity Lifecycle Integration

## 📌 Section Overview
To bridge the gap between back-end system administration and structured IT Service Management (ITSM), this phase integrates an enterprise-grade cloud ticketing platform (**Jira Service Management**) with the local **Active Directory (AD DS)** infrastructure. 

This setup simulates real-world Service Desk operations—demonstrating how incoming user requests, incident triage, and identity provisioning are tracked, audited, and resolved within standard ITIL service management frameworks.

---

## 🛠️ ITSM Environment Architecture
*   **Ticketing Portal:** Jira Service Management (Cloud ITSM Tier)
*   **Identity Provider:** Windows Server 2022 Active Directory (`Oscorp.com`)
*   **Service Desk Workflow:** Incident Ingestion ➔ SLA Tracking ➔ Service Desk Triage ➔ AD Remediation ➔ Resolution & Closeout.

---

## 🚀 Incident Management Workflows & Artifacts

### 1. Request Ingestion & Service Desk Queue
*   **Customer Portal Submission:** End-users submit standardized IT service requests (e.g., account lockouts, password resets, access provisioning) via the Jira Help Center portal.
*   **Queue Management & Triage:** Incoming requests are automatically ingested into the primary Service Desk queue, assigning a unique tracking key (e.g., `DESK-101`), logging timestamps, and establishing SLA parameters for ticket response times.

![Jira Service Desk Queue](jira-queue.png)
*Figure 1: Jira Service Management queue showing open Tier-1 incident tickets and service requests awaiting administrative assignment.*

---

### 2. Incident Investigation & Workstation/AD Interventions
*   **Ticket Assignment & Status Tracking:** Service Desk agents claim ownership of the request, updating the lifecycle status from `Open` to `In Progress` to prevent redundant handling.
*   **Directory Services Intervention:** Agents transition to the Active Directory Users and Computers (ADUC) environment on the Windows Server 2022 Domain Controller to execute administrative actions (e.g., unlocking locked accounts or issuing forced password resets for impacted users such as `Sarah Lee / slee101`).

![Jira Ticket Details & AD Execution](jira-details.png)
*Figure 2: Active Jira ticket view detailing user impact alongside the corresponding administrative action taken within Active Directory.*

---

### 3. Resolution Documentation & Audit Trail
*   **Knowledge Base & Internal Notes:** Agents log detailed internal documentation outlining root causes and exact resolution steps to maintain an auditable ticket history.
*   **Service Closure:** The incident state is formally transitioned to `Resolved`, automatically notifying the end-user through the portal interface.

![Jira Resolved Ticket](jira-resolved.png)
*Figure 3: Completed Jira ticket displaying resolution notes, updated lifecycle status (Resolved), and closed audit log.*

---

## 📈 ITSM Technology Matrix & Keywords
*   **IT Service Management (ITSM):** Jira Service Management, ITIL Framework, Service Desk Operations, Incident Management, SLA Compliance.
*   **Ticket Lifecycle:** Issue Ingestion, Queue Management, Service Level Agreements (SLAs), Triage, Root Cause Analysis (RCA), Audit Logging.
*   **Identity & Access Operations:** Tier-1/Tier-2 Helpdesk Support, Password Reset Enforcement, Credential Lifecycle Management, Account Unlocking.
