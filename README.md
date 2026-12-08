# Project 6 – Microsoft Entra ID Conditional Access

## Project Overview

This hands-on IAM project demonstrates the configuration, documentation and baseline testing of a group-based Conditional Access policy within a personal Microsoft Entra ID lab environment.

## Project Objectives

- Configure a Conditional Access policy requiring MFA.
- Implement group-based policy assignments.
- Establish emergency administrative access.
- Identify and mitigate administrative lockout risks.
- Perform Conditional Access What If simulations.
- Understand the differences between Off, Report-only and On policy states.

## Technologies Used

- Microsoft Entra ID
- Microsoft Entra ID P2
- Conditional Access
- Microsoft Authenticator
- Security Groups
- Sign-in Logs
- Conditional Access What If Tool

## Conditional Access Policy Configuration

| Setting | Configuration |
|---|---|
| Policy Name | CA-01-Require-MFA-Test-Users |
| Included Group | CA-Test-Users |
| Excluded Accounts | Three administrator accounts |
| Target Resources | All resources |
| Grant Control | Require multifactor authentication |
| Policy State | Off |
| Security Defaults | Enabled |

## Testing and Validation

Two test identities were used:

- Alex Morgan – Member of the pilot security group.
- Jordan Mitchell – Non-member serving as a control user.

The What If tool was used to simulate access to Exchange Online from a Windows device using a browser.

Both simulations confirmed that the custom policy would not apply because the policy was disabled.

## Security Risk Identification

A Single Point of Failure (SPOF) was identified when the primary and emergency administrator accounts relied on the same physical authentication device.

To mitigate administrative lockout risks, Security Defaults remained enabled, and the custom Conditional Access policy was created in the Off state.

## Key Skills Demonstrated

- Identity and Access Management
- Conditional Access policy configuration
- Group-based access control
- MFA configuration
- Emergency access account management
- Authentication troubleshooting
- Security risk assessment
- Administrative lockout prevention
- Policy simulation and validation
- Technical documentation

## Lessons Learned

- Pilot groups help minimize the blast radius of policy deployments.
- Emergency access accounts should have independent authentication methods.
- Report-only mode evaluates policies without enforcing them.
- The What If tool simulates sign-in scenarios without modifying user accounts or policies.
- Security controls should be implemented without unnecessarily disrupting business operations.

## Project Status

**Configuration and baseline testing: Completed**

Report-only evaluation and live MFA enforcement testing were intentionally deferred pending independent phishing-resistant authentication, additional emergency access redundancy and replacement baseline security protections.

## Completion Date

December 8, 2026
