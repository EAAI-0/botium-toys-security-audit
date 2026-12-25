# Risk Assessment Notes — Botium Toys

**Company:** Botium Toys
**Audit Type:** Internal Security Audit
**Reference:** *Botium Toys: Scope, goals, and risk assessment report*

## 1. Audit Scope & Goals

* **Scope:** The entire security program at Botium Toys, including employee equipment and devices, the internal network, and company systems.
* **Goals:** Review existing assets, complete the controls and compliance checklist, and find out which controls and best practices need to be added to improve security.

## 2. Current Assets Managed by IT

* On-premises equipment for in-office business needs
* Employee equipment (desktops, laptops, smartphones, remote workstations, headsets, cables, keyboards, mice, docking stations, surveillance cameras, etc.)
* Storefront products sold on-site and online (stored in the adjoining warehouse)
* Systems, software, and services (accounting, telecommunication, database, security, ecommerce, and inventory management)
* Internet access and internal network
* Data retention and storage
* Legacy system maintenance (older, end-of-life systems that need human monitoring)

## 3. Risk Assessment Summary

* **Overall Risk Score:** **8 / 10** (fairly high)
* **Why the risk is high:** Inadequate asset management, missing security controls, and not fully following U.S. and international compliance rules.
* **Asset Loss Impact:** **Medium** (the IT team does not yet know which assets are most at risk).
* **Risk to Assets & Regulatory Fines:** **High** (missing controls expose sensitive customer data and could lead to fines).

## 4. Key Findings from the Report

### What Is Working Well
* A **firewall** is in place and blocks traffic using proper security rules.
* **Antivirus software** is installed and monitored regularly by the IT team.
* Physical security at the office, storefront, and warehouse is strong, with sufficient **locks**, up-to-date **CCTV cameras**, and working **fire detection/prevention** systems.
* IT has a plan to notify E.U. customers within **72 hours** if there is a data breach.
* **Privacy policies and procedures** are written down and followed by IT and staff.
* **Data integrity** and availability controls are in place.

### Main Security Gaps
* **Broad access:** All employees can access internally stored data, including potential credit card info and PII/SPII. **Least privilege** and **separation of duties** are not in place.
* **No encryption:** Credit card data accepted, processed, transmitted, and stored locally is not encrypted.
* **No IDS:** The IT department has not installed an intrusion detection system (IDS).
* **No recovery plan or backups:** There is no disaster recovery plan and no backups of critical data.
* **Weak password controls:** Password rules are minimal, and there is no central password management system.
* **Unscheduled legacy maintenance:** Older systems are monitored, but there is no regular schedule or clear steps for fixing issues.

## 5. NIST CSF First Step: Identify

The first function of the **NIST Cybersecurity Framework (CSF)** is **Identify**. Botium Toys needs to:
1. Inventory and **classify** all existing assets by importance and sensitivity.
2. Determine how losing each asset or system would affect business continuity.

## 6. Recommended Next Steps

1. Limit employee access using **least privilege** and **separation of duties**.
2. Turn on **encryption** for customer credit card details and personal data.
3. Strengthen **password policies** and deploy a centralized **password management system**.
4. Install an **IDS**, start regular **backups**, and create a **disaster recovery plan**.
5. Set a regular schedule and clear procedures for maintaining **legacy systems**.
6. Classify all assets to satisfy **GDPR** and **NIST CSF (Identify)** requirements.