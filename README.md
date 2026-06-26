# Disaster Recovery and Business Continuity-Plan
This document provides a practical Disaster Recovery (DR) and Business Continuity (BC) plan for the Microsoft 365 tenant. Its purpose is to minimize business disruption, restore critical IT services, and ensure employees can continue working during system failures or cyber incidents.

# Critical IT Systems and Services
*This shows what systems the tenant have* 

| System                        |                              Purpose             | 
| ------------------------------| -------------------------------------------------|
| Microsoft Entra ID (Azure AD) |  User authentication and identity management     |
| Microsoft Teams               |  Collaboration, meetings, chat                   |
| SharePoint Online             |  Document Management                             |
| OneDrive                      |  Personal Cloud Storage                          |
| Microsoft Intune              |  Device Management                               |
| Exchange Online               |  Email Communication                             |


# Risk Assessment and Potential Threats
*This shows what could kill the systems the tenant have?*

| Threat                        |           System                | Impact                 |
| ------------------------------| --------------------------------|------------------------|
| Ransomware                    | SharePoint, OneDrive, Ms Teams  | Loss of Files          |
| Account Compromise            | Entra ID, Exchange              | Unauthorised Access    |
| Phishing Attack               | Exchange, Teams                 | Credential Theft       |
| Microsoft 365 Outage          | Entire Tenant                   | Service interruption   |
| Internet Outage               | All cloud services              | Cloud inaccessibilty   |
| Misconfiguration              | Entra ID, Ms Intune             | Authentication failures|

# Recovery Strategy and Procedures
This section outlines the procedures for restoring critical Microsoft 365 services following a disruption or disaster. It defines the recovery methods, backup processes, and actions required to minimize downtime and ensure the timely restoration of business operations.

*This shows how the tenant is recovered*

| Incident                      |                    Recovery Procedure                                                                                       | 
| ------------------------------| ----------------------------------------------------------------------------------------------------------------------------|
| Ransomware                    | Immediately isolate infected devices from the network. Use Microsoft Defender to remove the threat, restore affected files from Microsoft 365 Backup or SharePoint/OneDrive version history, verify data integrity, and re-enable user access after confirming the environment is secure.    |
| Microsoft account compromised | Disable the compromised account, reset the user's password, revoke all active sessions, enforce Multi-Factor Authentication (MFA), review Microsoft Entra ID sign-in logs, and restore user access once the account has been secured.                                                            |
|Phishing Attack                | Remove malicious emails using Microsoft Defender for Office 365, block the sender and malicious URLs, reset passwords for affected users if credentials were exposed, and provide user awareness guidance to prevent future incidents.                                                          |
| Microsoft 365 Outage          | Verify the issue through the Microsoft 365 Service Health Dashboard, notify users of the disruption, implement alternative communication methods if necessary, and restore normal operations once Microsoft resolves the service outage.                |
| Internet Outage|    Switch to a secondary Internet Service Provider (ISP) or mobile hotspot, allow users to work from locations with internet access where possible, and restore normal connectivity once the primary network service is available. |
| Misconfiguration            |Identify the incorrect configuration through audit logs, revert to the previous known-good configuration, validate system functionality, test affected services, and document the changes to prevent recurrence|


*The Recovery Stages*
<img width="1313" height="143" alt="image" src="https://github.com/user-attachments/assets/f20cb9f4-d631-4f08-b5a8-35fd3da2b85f" />

# Roles and Responsibilities
*This shows who does what?*

| Role                          |                     Responsibilities             | 
| ------------------------------| -------------------------------------------------|
| IT Support Administrator      |  First response, troubleshoot, restore services  |
| Microsoft 365 Administrator   |  Recover tenant services, manage identities      |
| Security Administrator        |  Investigate incidents, isolate threats          |
| Help Desk                     |  Record incidents, communicate with users        |
| End Users                     | Report incidents immediately                     |


# Recovery Time Objectives (RTO) and Recovery Priorities  
*How long does it take*

This section defines the maximum acceptable downtime for critical systems and the order in which services must be restored after a disruption. Establishing recovery time objectives helps ensure that business operations resume within an acceptable timeframe while minimizing the impact on service delivery.

Recovery time is determined by the nature of the incident, the extent of its impact, and the criticality of the affected Microsoft 365 service. Services that support identity management, email, and communication, such as Microsoft Entra ID, Exchange Online, and Microsoft Teams, are classified as high priority and are therefore restored before non-critical services to minimize operational disruption.
The organization has established Recovery Time Objectives (RTOs) to define the maximum acceptable downtime for each critical service. These objectives guide the recovery process by ensuring that essential business functions are restored within an acceptable timeframe while reducing the impact on productivity and maintaining business continuity.
Throughout the recovery process, the IT Support and Microsoft 365 administration teams monitor system restoration activities, verify the integrity and availability of recovered services, and communicate progress to management and end users. Business operations are considered fully restored only after all critical services have been validated and are operating normally.





  


