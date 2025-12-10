\# Cloud SOC Lab using AWS \& Wazuh



This repository documents a hands-on \*\*Cloud Security Operations Center (SOC) lab\*\* built on AWS using \*\*Wazuh SIEM\*\*. The project demonstrates deploying a SIEM in the cloud, onboarding a Linux endpoint, generating security events, and analyzing them using a SOC analyst mindset and the MITRE ATT\&CK framework.



---



\## 📌 Project Objectives



\- Build a basic SOC environment in AWS

\- Deploy Wazuh as a SIEM (Manager, Agent, Dashboard)

\- Monitor a Linux endpoint for security events

\- Generate and analyze alerts such as:

&nbsp; - Agent stop/start (defense evasion)

&nbsp; - Rootcheck anomaly detection

\- Practice SOC-style alert interpretation and triage



---



\## 🏗️ Architecture Overview



\*\*Cloud Provider:\*\* AWS  

\*\*Region:\*\* ap-south-1  



\### Components:

\- \*\*AWS VPC\*\*: `10.0.0.0/16`

\- \*\*Public Subnet\*\*: `10.0.1.0/24`

\- \*\*Wazuh Manager EC2\*\*

&nbsp; - OS: Ubuntu Server 22.04 LTS

&nbsp; - Services: Wazuh Manager, Indexer (OpenSearch), Dashboard

\- \*\*Monitored Endpoint EC2\*\*

&nbsp; - OS: Amazon Linux 2023

&nbsp; - Role: Generates logs sent to Wazuh



---



\## 🔐 Network \& Ports



| Port | Protocol | Purpose |

|-----|----------|---------|

| 22 | TCP | SSH access |

| 443 | TCP | Wazuh Dashboard (HTTPS) |

| 1514 | TCP | Wazuh agent log ingestion |

| 1515 | TCP | Wazuh agent registration |



Security Groups were used to restrict access where possible.



---



\## 🛠️ Tools \& Technologies



\- AWS (EC2, VPC, Security Groups)

\- Wazuh SIEM (v4.x)

\- Linux (Ubuntu \& Amazon Linux)

\- OpenSearch

\- MITRE ATT\&CK Framework

\- SSH, systemd



---



\## ⚙️ Implementation Summary



1\. Created a custom VPC and subnet

2\. Deployed Wazuh Manager on Ubuntu EC2

3\. Configured firewall rules and networking

4\. Deployed an Amazon Linux EC2 as a monitored endpoint

5\. Installed and registered the Wazuh agent

6\. Generated security events manually

7\. Analyzed alerts in the Wazuh Dashboard



---



\## 🧪 Security Events Observed



\### Defense Evasion – Security Agent Stop

\- \*\*Alert:\*\* Wazuh agent stopped

\- \*\*MITRE Technique:\*\* T1562.001 – Impair Defenses

\- \*\*Tactic:\*\* Defense Evasion

\- \*\*Context:\*\* Triggered intentionally during lab testing



\### Host-Based Anomaly Detection

\- \*\*Alert:\*\* Rootcheck anomalies

\- \*\*Reason:\*\* Initial baseline scan after agent installation

\- \*\*Severity:\*\* Medium

\- \*\*Analyst Decision:\*\* Expected behavior, no escalation



---



\## 🧠 SOC Analysis Approach

📄 Detailed alert breakdowns: [docs/alert-analysis.md](docs/alert-analysis.md)




Alerts were analyzed using:

\- Event correlation in time

\- Severity and rule context

\- MITRE ATT\&CK mapping

\- Administrative vs malicious intent validation



Expected administrative actions were identified as false positives with no indicators of compromise.


This lab focuses on alert context and triage rather than alert volume, emphasizing false-positive identification, MITRE ATT&CK mapping, and analyst decision-making.

---



\## 📂 Repository Structure





