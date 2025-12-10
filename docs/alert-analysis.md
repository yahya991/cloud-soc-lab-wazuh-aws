\# Alert Analysis – Cloud SOC Lab (AWS + Wazuh)



This document contains SOC-style analysis of security alerts generated in a cloud-based SOC lab using AWS and Wazuh SIEM. Alerts were reviewed with context, timeline correlation, and MITRE ATT\&CK mapping to determine whether activity was malicious or expected.



---



\## 🛑 Alert 1: Wazuh Agent Stopped



\*\*Time:\*\* Dec 11, 2025 @ 01:02:00  

\*\*Rule ID:\*\* 506  

\*\*Rule Level:\*\* 3  

\*\*Description:\*\* Wazuh agent stopped  

\*\*MITRE ATT\&CK Technique:\*\* T1562.001  

\*\*MITRE Tactic:\*\* Defense Evasion  



\### What happened?

The Wazuh agent service on the Amazon Linux endpoint was stopped using `systemctl stop wazuh-agent`.



\### Why was this alert generated?

Stopping security tools is a common attacker technique to evade detection. Wazuh correctly maps this activity to \*\*Defense Evasion (T1562.001 – Impair Defenses)\*\*.



\### Analyst investigation

\- Reviewed event timeline

\- Verified agent restarted shortly after

\- No additional suspicious events (lateral movement, persistence, privilege escalation) observed



\### Analyst verdict

✅ \*\*Expected administrative activity (False Positive)\*\*  

The action was performed intentionally during lab testing.



---



\## 🔍 Alert 2: Host-Based Anomaly Detection (Rootcheck)



\*\*Rule ID:\*\* 510  

\*\*Rule Level:\*\* 7  

\*\*Description:\*\* Host-based anomaly detection event (rootcheck)



\### What happened?

The rootcheck module performed system integrity checks and detected anomalies related to baseline configuration.



\### Why was this alert generated?

Rootcheck performs aggressive scans for:

\- Hidden files

\- Unauthorized permission changes

\- Rootkit indicators



These alerts appeared immediately after agent installation and startup.



\### Analyst investigation

\- Timing correlated with initial agent registration

\- No repeated or persistent anomalies observed

\- No indicators of compromise



\### Analyst verdict

✅ \*\*Normal baseline activity\*\*  

No escalation required.



---



\## 🔌 Alert 3: New Wazuh Agent Connected



\*\*Rule ID:\*\* 501  

\*\*Rule Level:\*\* 3  

\*\*Description:\*\* New Wazuh agent connected



\### What happened?

A new Wazuh agent successfully registered and connected to the manager using `agent-auth`.



\### Analyst verdict

✅ \*\*Expected onboarding event\*\*  

Endpoint visibility increased. No risk.



---



\## 🧠 Summary \& SOC Conclusion



All detected alerts were analyzed with context and timeline correlation. Activities were confirmed as legitimate administrative actions during lab testing. No malicious behavior was identified.



This lab demonstrates effective SIEM deployment, alert visibility, MITRE ATT\&CK mapping, and SOC-style triage decision-making.



