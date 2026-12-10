# 🛡️ NIST CSF Security Audit — Botium Toys Case Study

## 📌 Scope & Goals
* **Scope:** The entire security program at Botium Toys—assessing all IT/physical assets alongside internal processes and procedures related to security controls and compliance best practices.
* **Goals:** Evaluate existing assets and complete a controls and compliance checklist to determine which safeguards must be implemented to improve Botium Toys' overall security posture.
* **Framework Used:** NIST Cybersecurity Framework (CSF) — *Identify, Protect, Detect, Respond, Recover*.

---

## 🖥️ Assets Assessed
* **Infrastructure & Network:** On-premises equipment, internal network, internet access, data retention/storage, and end-of-life legacy systems.
* **End-User & Physical Assets:** Desktops, laptops, smartphones, remote workstations, surveillance cameras (CCTV), and retail/warehouse inventory systems.
* **Business Software & Services:** Accounting, telecommunication, database, security, e-commerce, and inventory management platforms.

---

## ⚠️ Risk Assessment Summary
* **Overall Risk Score:** **8 / 10 (High)**
* **Primary Risk Driver:** Inadequate asset classification and missing technical/administrative controls protecting customer **PII/SPII** and credit card data, creating high exposure to regulatory fines (GDPR/PCI-DSS) and data breaches.

### Key Findings: Existing Controls vs. Security Gaps
| Status | Area | Audit Finding |
| :--- | :--- | :--- |
| ✅ **In Place** | Network & Endpoint Defense | Properly configured firewall rules and regularly monitored antivirus software. |
| ✅ **In Place** | Breach Notification & Physical Security | 72-hour E.U. customer breach notification plan, documented privacy policies, CCTV, locks, and fire suppression. |
| ❌ **Gap** | Access Control | All employees can access internally stored customer PII/SPII and cardholder data; **least privilege** and **separation of duties** are missing. |
| ❌ **Gap** | Data Encryption | Customer credit card information is accepted, processed, transmitted, and stored locally **without encryption**. |
| ❌ **Gap** | Detection & Recovery | No **Intrusion Detection System (IDS)**, no **disaster recovery plan**, and **no backups** of critical data. |
| ❌ **Gap** | Authentication & Legacy Systems | Weak password complexity policy with no centralized password manager; legacy systems lack a formal maintenance schedule. |

---

## 🛠️ Prioritized Remediation Recommendations
1. **Enforce Least Privilege & RBAC:** Restrict access to customer PII/SPII and payment databases strictly to authorized personnel.
2. **Implement End-to-End Encryption:** Encrypt cardholder data both in transit (TLS) and at rest to meet PCI-DSS and GDPR standards.
3. **Deploy IDS & Automated Backups:** Install network intrusion detection (IDS) and establish encrypted, tested backups with a formal Disaster Recovery (DR) plan.
4. **Strengthen Password & Legacy Governance:** Enforce strong password complexity via a centralized password manager and institute a scheduled legacy-system maintenance/decommissioning plan.
