
# Microsoft Entra ID & AWS IAM Identity Center — SSO Integration

## Project Overview

Implemented federated Single Sign-On (SSO) between Microsoft Entra ID and AWS IAM Identity Center to support centralized authentication and cloud access management.

This hands-on project demonstrates identity and access management (IAM), SAML federation, identity mapping, cloud administration, and structured authentication troubleshooting.

**Project Status:** Implementation completed — October 2026  
**Project Type:** Independent technical project

## Project Objectives

- Establish centralized authentication using Microsoft Entra ID.
- Integrate AWS IAM Identity Center with an external identity provider.
- Configure SAML 2.0 federated authentication.
- Align user identities across both platforms.
- Investigate and resolve authentication failures.
- Validate successful end-to-end user access.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Microsoft Entra ID | Identity Provider (IdP) |
| AWS IAM Identity Center | Federated cloud access |
| SAML 2.0 | Authentication and identity federation |
| AWS CloudShell | Cloud administration and diagnostics |
| AWS CLI | Identity store investigation |
| Microsoft Entra Security Groups | Group-based identity management |

## Architecture

```mermaid
flowchart LR
    A[User] --> B[Microsoft Entra ID]
    B -->|SAML Authentication| C[AWS IAM Identity Center]
    C --> D[AWS Access Portal]
    D --> E[Authorized AWS Resources]
```

Microsoft Entra ID provides centralized authentication, while AWS IAM Identity Center manages access to authorized AWS resources.

## Implementation

1. Configured the Microsoft Entra enterprise application.
2. Established SAML federation with AWS IAM Identity Center.
3. Configured and aligned user identities.
4. Investigated authentication and identity lookup errors.
5. Corrected username mapping inconsistencies.
6. Validated end-to-end federated authentication.

## Troubleshooting

### Identity Mapping Errors

Encountered user lookup and authentication issues during the integration.

Investigated identity configuration across Microsoft Entra ID and the AWS identity store. Updated username formatting to align with email-based identities.

### Authentication Issues

Investigated sign-in failures and redirect behavior during SSO testing.

Reviewed identity configuration and authentication workflows to identify inconsistencies and validate the integration after configuration changes.

## Project Results

- Successfully established federated SSO.
- Aligned user identities across both platforms.
- Resolved identity mapping and authentication issues.
- Validated end-to-end user authentication.

## Technical and Transferable Skills Demonstrated

- Identity and Access Management (IAM)
- Cloud Identity Administration
- SAML Federation
- Single Sign-On (SSO)
- Authentication Troubleshooting
- Root Cause Analysis
- System Integration
- Configuration Validation
- Technical Problem-Solving
- Technical Documentation
- Independent Learning

## Lessons Learned

Consistent identity attributes are critical to successful federation. Authentication troubleshooting requires evaluating both the identity provider and the service provider rather than treating each platform independently.

## Security and Privacy

This repository contains sanitized technical documentation. No production credentials, confidential business information, access tokens, or sensitive identity records are published.

## Author

Latara Stephens

Enterprise Technology Professional | Identity & Access Management | Cybersecurity | Technical Product Management

[LinkedIn](https://www.linkedin.com/in/latara-stephens-27817857/)
