Home SIEM Lab

Overview

This project documents my experience building and using a home Security Information and Event Management (SIEM) lab with Wazuh, Ubuntu, and Windows 11.

The goal of this project was to learn how security monitoring works, understand system activity, and practice investigating security alerts.

Environment

SIEM Platform: Wazuh 4.14.11

Server: Ubuntu Virtual Machine

Endpoint: Windows 11 Home

Virtualization: Virtual Machine

Project Objectives

Set up a working SIEM environment.

Connect a Windows endpoint to Wazuh.

Monitor system activity and security events.

Investigate alerts and understand what they indicate.

Practice distinguishing normal system activity from potentially suspicious behavior.

Investigations

During this project, I investigated:

Registry key changes and deletions.

Windows system events.

Vulnerability detection alerts.

File Integrity Monitoring (FIM) events.

Skills Developed

Security monitoring

Log and alert analysis

Windows event investigation

SIEM configuration

Basic vulnerability assessment

Project Status

Completed initial lab setup and hands-on alert investigations. Documentation and screenshots are being organized.

## Screenshots

### File Integrity Monitoring Test

This shows Wazuh detecting changes to a test file on my system.

![FIM Test](screenshots/fim-test-redacted.png)

### Registry Investigation

This shows an alert I investigated involving a deleted registry key.

![Registry Alert](registry-key-deleted.png)
