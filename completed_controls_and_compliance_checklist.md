# Completed Controls and Compliance Checklist — Botium Toys

**Company:** Botium Toys  
**Audit Type:** Internal Security Audit  
**Scope:** Employee devices, internal network, systems, and physical locations  

---

## Part 1: Controls Assessment Checklist

Does Botium Toys currently have this control in place?

| Yes | No | Control | Simple Explanation |
| :---: | :---: | :--- | :--- |
| [ ] | [x] | **Least Privilege** | Right now, every employee can view company data. Access needs to be limited so people only see what they need for their job. |
| [ ] | [x] | **Disaster recovery plans** | There is no plan for recovering after an attack or accident. A plan is needed to keep the business running. |
| [ ] | [x] | **Password policies** | Password rules are too weak. Stronger rules are needed so hackers cannot easily guess passwords. |
| [ ] | [x] | **Separation of duties** | One person has too much control over operations and payroll. Tasks should be split up to stop mistakes or fraud. |
| [x] | [ ] | **Firewall** | A firewall is set up and uses good rules to block unwanted network traffic. |
| [ ] | [x] | **Intrusion detection system (IDS)** | There is no IDS installed. Adding one will help spot hackers or unusual activity on the network. |
| [ ] | [x] | **Backups** | Important data is not being backed up. Regular backups are needed to restore data if it is lost or stolen. |
| [x] | [ ] | **Antivirus software** | Antivirus software is installed on devices and checked regularly by the IT team. |
| [ ] | [x] | **Manual monitoring, maintenance, and intervention for legacy systems** | Older systems are checked sometimes, but there is no set schedule or clear steps to fix problems. |
| [ ] | [x] | **Encryption** | Data is not scrambled (encrypted). Turning on encryption will help keep customer credit card numbers private. |
| [ ] | [x] | **Password management system** | There is no central tool to manage passwords. Adding one will help enforce strong passwords and save IT time on resets. |
| [x] | [ ] | **Locks (offices, storefront, warehouse)** | All physical areas—offices, store, and warehouse—have good locks. |
| [x] | [ ] | **Closed-circuit television (CCTV) surveillance** | Working security cameras are installed at the store and office. |
| [x] | [ ] | **Fire detection/prevention (fire alarm, sprinkler system, etc.)** | Working fire alarms and sprinklers are in place at the physical location. |

---

## Part 2: Compliance Checklist

Does Botium Toys currently follow this best practice?

### Payment Card Industry Data Security Standard (PCI DSS)

| Yes | No | Best Practice | Simple Explanation |
| :---: | :---: | :--- | :--- |
| [ ] | [x] | Only authorized users have access to customers' credit card information. | All employees can currently see internal data, including card details. |
| [ ] | [x] | Credit card information is stored, accepted, processed, and transmitted internally, in a secure environment. | Card data is not encrypted, and too many employees can access it. |
| [ ] | [x] | Implement data encryption procedures to better secure credit card transaction touchpoints and data. | The company does not use encryption right now. |
| [ ] | [x] | Adopt secure password management policies. | Password rules are very basic, and there is no password management tool. |

### General Data Protection Regulation (GDPR)

| Yes | No | Best Practice | Simple Explanation |
| :---: | :---: | :--- | :--- |
| [ ] | [x] | E.U. customers' data is kept private/secured. | Without encryption and tighter access rules, customer data is not fully safe. |
| [x] | [ ] | There is a plan in place to notify E.U. customers within 72 hours if their data is compromised/there is a breach. | The IT team already has a 72-hour breach notice plan ready. |
| [ ] | [x] | Ensure data is properly classified and inventoried. | Assets are listed, but they have not been sorted by how sensitive or important they are. |
| [x] | [ ] | Enforce privacy policies, procedures, and processes to properly document and maintain data. | Privacy rules are written down and followed by the IT team and staff. |

### System and Organizations Controls (SOC Type 1, SOC Type 2)

| Yes | No | Best Practice | Simple Explanation |
| :---: | :---: | :--- | :--- |
| [ ] | [x] | User access policies are established. | Least privilege and separation of duties are missing, so everyone can see internal data. |
| [ ] | [x] | Sensitive data (PII/SPII) is confidential/private. | Personal customer data is not protected with encryption or strict access limits. |
| [x] | [ ] | Data integrity ensures the data is consistent, complete, accurate, and has been validated. | The IT team has controls in place to keep data accurate and complete. |
| [ ] | [x] | Data is available to individuals authorized to access it. | Data is available to everyone, not just the specific workers who need it for their jobs. |

---

## Recommendations for the IT Manager

To lower the risk score (**8/10**) and meet compliance rules, Botium Toys should:

1. **Limit access:** Put **least privilege** and **separation of duties** in place so workers only see data needed for their role.
2. **Protect data with encryption:** Encrypt customer credit card info and personal details.
3. **Improve passwords:** Create stronger **password rules** and set up a **password management tool**.
4. **Plan for emergencies:** Start making regular **backups** and write a **disaster recovery plan**.
5. **Watch the network and older systems:** Add an **IDS** to spot threats and make a clear schedule for checking **legacy systems**.
6. **Sort assets:** Classify all company assets so the team knows which ones need the most protection.