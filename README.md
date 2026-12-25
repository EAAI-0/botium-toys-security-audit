# Internal Security Audit: Botium Toys

**Project:** Google Cybersecurity Professional Certificate — Course 2 (*Play It Safe: Manage Security Risks*)
**Role:** Cybersecurity Analyst (Internal Audit)
**Target Audience:** IT Manager & Executive Leadership

## Project Overview

This repository contains an internal security audit conducted for **Botium Toys**, a retail company operating an on-site storefront with an adjoining warehouse alongside an online e-commerce presence.

The audit evaluates Botium Toys' current security program, assets, controls, and compliance practices based on the *Botium Toys: Scope, goals, and risk assessment report*, *Controls and compliance checklist*, and *Control categories* documents.

## Audit Scope, Goals & Risk Summary

* **Scope:** The entire security program at Botium Toys, including employee equipment and devices, the internal network, and systems.

* **Goals:** Assess existing assets and complete the controls and compliance checklist to determine which controls and compliance best practices need to be implemented to improve Botium Toys' security posture.

* **NIST CSF Alignment:** The first of the five functions of the NIST Cybersecurity Framework is **Identify**. Botium Toys needs to dedicate resources to identify and classify existing assets and determine the impact of asset loss on business continuity.

* **Risk Score:** **8 / 10** (fairly high) due to inadequate asset management, missing controls, and non-adherence to compliance best practices.

* **Asset Loss Impact:** **Medium** (the IT department does not currently know which assets would be at risk).

* **Risk to Assets / Regulatory Fines:** **High**.

### Assets Managed by the IT Department

* On-premises equipment for in-office business needs

* Employee equipment (desktops/laptops, smartphones, remote workstations, headsets, cables, keyboards, mice, docking stations, surveillance cameras, etc.)

* Storefront products available for retail sale on-site and online (stored in the adjoining warehouse)

* Management of systems, software, and services (accounting, telecommunication, database, security, ecommerce, and inventory management)

* Internet access and internal network

* Data retention and storage

* Legacy system maintenance (end-of-life systems requiring human monitoring)

## Controls Assessment Checklist

The table below reflects the exact controls, categories, types (from *Control categories.pdf*), and current statuses based on the risk assessment report:

| Control | Category | Control Type | Status | Findings from Report | 
| ----- | ----- | ----- | ----- | ----- | 
| **Least Privilege** | Administrative/Managerial | Preventative | **No** | Not implemented; all employees have access to internally stored data, potentially including cardholder data and PII/SPII. | 
| **Disaster recovery plans** | Administrative/Managerial | Corrective | **No** | No disaster recovery plans are currently in place. | 
| **Password policies** | Administrative/Managerial | Preventative | **No** | A policy exists, but requirements are nominal and do not meet current minimum complexity requirements (e.g., at least 8 characters, letters, at least one number, special characters). | 
| **Separation of duties** | Administrative/Managerial | Preventative | **No** | Access controls pertaining to separation of duties have not been implemented. | 
| **Firewall** | Technical | Preventative | **Yes** | Firewall is in place and blocks traffic based on an appropriately defined set of security rules. | 
| **Intrusion detection system (IDS)** | Technical | Detective | **No** | The IT department has not installed an IDS. | 
| **Backups** | Technical | Corrective | **No** | The company does not have backups of critical data. | 
| **Antivirus software** | Technical | Preventative | **Yes** | Installed and monitored regularly by the IT department. | 
| **Manual monitoring, maintenance, and intervention for legacy systems** | Technical | Preventative | **No** | Legacy systems are monitored and maintained, but there is no regular schedule and intervention methods are unclear. | 
| **Encryption** | Technical | Deterrent | **No** | Not currently used to ensure confidentiality of customers' credit card information accepted, processed, transmitted, and stored locally. | 
| **Password management system** | Technical | Preventative | **No** | No centralized system enforces minimum requirements, causing productivity delays for password recovery/reset tickets. | 
| **Locks (offices, storefront, warehouse)** | Physical/Operational | Deterrent/Preventative | **Yes** | Sufficient locks are in place across the main offices, storefront, and warehouse. | 
| **Closed-circuit television (CCTV) surveillance** | Physical/Operational | Preventative/Detective | **Yes** | Up-to-date CCTV surveillance is in place. | 
| **Fire detection/prevention** | Physical/Operational | Detective/Preventative | **Yes** | Functioning fire detection and prevention systems (fire alarm, sprinkler system, etc.) are in place. | 

## Compliance Checklist

### Payment Card Industry Data Security Standard (PCI DSS)

| Best Practice | Status | Notes | 
| ----- | ----- | ----- | 
| Only authorized users have access to customers' credit card information. | **No** | All employees currently have access to internally stored data. | 
| Credit card information is stored, accepted, processed, and transmitted internally, in a secure environment. | **No** | Lack of encryption, least privilege, and IDS creates an insecure environment. | 
| Implement data encryption procedures to better secure credit card transaction touchpoints and data. | **No** | Encryption is not currently used. | 
| Adopt secure password management policies. | **No** | Password policy is nominal and no centralized password management system exists. | 

### General Data Protection Regulation (GDPR)

| Best Practice | Status | Notes | 
| ----- | ----- | ----- | 
| E.U. customers' data is kept private/secured. | **No** | Broad internal access and lack of encryption expose sensitive data. | 
| There is a plan in place to notify E.U. customers within 72 hours if their data is compromised/there is a breach. | **Yes** | Established by the IT department. | 
| Ensure data is properly classified and inventoried. | **No** | Inadequate asset management; IT does not know which assets are at risk. | 
| Enforce privacy policies, procedures, and processes to properly document and maintain data. | **Yes** | Developed and enforced among IT department members and other employees. | 

### System and Organizations Controls (SOC Type 1, SOC Type 2)

| Best Practice | Status | Notes | 
| ----- | ----- | ----- | 
| User access policies are established. | **No** | Least privilege and separation of duties are not implemented. | 
| Sensitive data (PII/SPII) is confidential/private. | **No** | Employees may be able to access cardholder data and PII/SPII; no encryption. | 
| Data integrity ensures the data is consistent, complete, accurate, and has been validated. | **Yes** | IT has integrated controls to ensure data integrity. | 
| Data is available to individuals authorized to access it. | **No** | While data is available to all employees, authorization needs to be limited to only the individuals who need access to it to do their jobs. | 

## Recommendations for the IT Manager

Based on the high risk score (**8/10**) and compliance gaps identified above, the following actions are recommended:

1. **Asset Identification & Classification (NIST CSF: Identify):** Inventory and classify all IT assets and data to determine business continuity impact and satisfy GDPR classification requirements.

2. **Enforce Access Controls:** Implement **least privilege** and **separation of duties** so only authorized users can access credit card data and PII/SPII.

3. **Implement Encryption:** Encrypt credit card information and sensitive customer data during acceptance, processing, transmission, and internal storage.

4. **Strengthen Password Controls:** Update the **password policy** to meet current complexity requirements and deploy a centralized **password management system**.

5. **Deploy Detection & Recovery Controls:** Install an **intrusion detection system (IDS)**, create **backups** of critical data, and establish formal **disaster recovery plans**.

6. **Formalize Legacy System Maintenance:** Establish a regular schedule and clear intervention procedures for **manual monitoring, maintenance, and intervention** of legacy systems.



## Supporting Artifacts
- [Completed Controls and Compliance Checklist](./controls-and-compliance-checklist.pdf)
- [Risk Assessment Notes](./risk-assessment-notes.md)
