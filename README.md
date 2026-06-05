Hi there. I'm Diwakar
<a href='www.linkedin.com/in/diwakarkandel88'>Linkedin</a>

🔐 MSc Cyber Security Management student | Aspiring SOC Analyst & Cyber Security Analyst
Passionate about Blue Team security, threat detection, incident response, and protecting individuals and organizations from cyber threats. Currently building my cybersecurity skills through hands-on projects, labs, and continuous learning.


# SSH-Brute-Force-Investigation


## Executive Summary

A security alert was generated within the SIEM indicating multiple failed SSH login attempts from an external source. The objective of this investigation was to determine whether the activity represented malicious behavior and identify appropriate containment actions.

## Investigation Objectives

* Identify the suspicious IP address.
* Analyze authentication events.
* Assess the risk level.
* Perform threat intelligence checks.
* Recommend mitigation actions.

## Tools Used

* SIEM Dashboard
* Threat Intelligence Platforms
* Firewall Management Console

## Timeline of Events

| Time  | Event                                       |
| ----- | ------------------------------------------- |
| 13:25 | Multiple failed SSH login attempts detected |
| 13:29 | Successful SSH login observed               |
| 13:35 | Threat intelligence investigation initiated |
| 13:45 | Incident escalated                          |
| 13:50 | Firewall block implemented                  |

## Analysis

The source IP generated repeated authentication attempts against SSH services. A successful login was eventually observed, increasing the likelihood of unauthorized access.

Threat intelligence checks indicated suspicious reputation indicators associated with the IP address.

## Impact Assessment

Potential compromise of a system through unauthorized SSH access.

Risk Level: Critical

## Containment Actions

  ![Image Alt](image_url)(https://github.com/diwakarkandel88-CyberD/SSH-Brute-Force-Investigation/blob/1a4822010e96fa5fef0d1c14a771642ccb8ce183/Screenshot%202026-06-05%20145250.png)
* Blocked the malicious IP address.
* Escalated the incident for further review.
* Recommended credential verification.

## Lessons Learned

* Failed login monitoring is critical.
* Threat intelligence improves alert triage.
* Rapid containment reduces risk.

## Skills Demonstrated

* SIEM Monitoring
* Log Analysis
* Incident Response
* Threat Intelligence
* Firewall Administration
* Security Reporting

## Acknowledgment

This project was completed as part of a hands-on cybersecurity lab on TryHackMe.

The lab environment, scenarios, and learning materials were provided by TryHackMe. This repository contains my personal notes, analysis, and learning outcomes developed during the exercise.

