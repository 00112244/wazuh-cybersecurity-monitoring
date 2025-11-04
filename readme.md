# Strengthening Cybersecurity with Wazuh

## Overview

This project focuses on enhancing cybersecurity defenses through the deployment and configuration of **Wazuh**, an open-source SIEM platform. The goal was to achieve real-time threat detection, vulnerability management, and centralized log analysis across **Kali Linux** and **Windows** environments.

The implementation demonstrates the ability to design and maintain a complete monitoring infrastructure that automates incident response and strengthens system visibility.

---

## Objectives

* Deploy and configure Wazuh agents on Kali Linux and Windows systems.
* Detect malware and system anomalies in real time.
* Integrate vulnerability scanning with CVE feeds for proactive threat management.
* Centralize logs using the ELK stack for faster forensic analysis.
* Automate incident response and alerting to improve operational efficiency.

---

## Implementation Details

### 1. Malware Analysis and Threat Detection

* Installed and configured Wazuh agents on Kali Linux and Windows endpoints.
* Monitored file integrity, system logs, and network activities to identify suspicious patterns.
* Created custom detection rules tailored to the organization’s threat environment.
* Set up automated responses and alerting mechanisms for potential security incidents.

### 2. Vulnerability Management

* Integrated Wazuh with public vulnerability databases to perform scheduled scans.
* Implemented CVE (Common Vulnerabilities and Exposures) feed synchronization for prioritizing vulnerabilities by severity.
* Configured automated alerts and reporting for identified vulnerabilities.
* Improved remediation timelines through proactive scanning and prioritization.

### 3. Centralized Log Management and Analysis

* Integrated Wazuh with the Elastic Stack (Elasticsearch, Logstash, and Kibana).
* Centralized log data from multiple systems into a unified analysis environment.
* Designed custom Kibana dashboards and visualizations for security event correlation.
* Improved investigative workflows and reduced forensic analysis time by approximately 40%.

---

## Results and Impact

* Reduced average threat detection time and improved system visibility.
* Streamlined incident investigation and forensic analysis through centralized dashboards.
* Improved proactive threat management by integrating CVE data.
* Enhanced understanding of SIEM operations, incident response, and log correlation techniques.

---

## Tools and Technologies

| Category                            | Tools / Technologies                        |
| ----------------------------------- | ------------------------------------------- |
| SIEM Platform                       | Wazuh                                       |
| Log Management                      | ELK Stack (Elasticsearch, Logstash, Kibana) |
| Operating Systems                   | Kali Linux, Windows                         |
| Threat & Vulnerability Intelligence | CVE Feeds, Wazuh Rules                      |
| Automation & Scripting              | Bash, PowerShell                            |

---

## Future Enhancements

* Integrate MITRE ATT&CK framework for detailed threat mapping.
* Extend Wazuh deployment to cloud-based environments for hybrid monitoring.
* Implement anomaly detection using machine learning models for predictive analysis.
* Enhance alert automation and correlation with SOAR (Security Orchestration, Automation, and Response) integration.

---

## Conclusion

This project demonstrates the practical implementation of a security monitoring infrastructure using Wazuh.
It showcases skills in system configuration, threat detection, vulnerability assessment, and log forensics, contributing to improved cybersecurity posture and operational resilience.

---
