
# SSO Troubleshooting and Root Cause Analysis

## Project Environment

- Identity Provider: Microsoft Entra ID
- Service Provider: AWS IAM Identity Center
- Authentication Protocol: SAML 2.0
- Diagnostic Tools: AWS CLI and AWS CloudShell

## Issue 1: Identity Lookup Failure

### Symptoms

AWS returned a ResourceNotFoundException when attempting to retrieve a user through the DescribeUser operation.

### Investigation

- Examined user records in the AWS identity store.
- Compared user identifiers and username attributes.
- Used AWS CLI to retrieve the correct user identifier.
- Identified inconsistencies between the supplied identifier and the existing identity record.

### Diagnostic Commands

The following commands illustrate the troubleshooting method. Environment-specific identifiers have been removed.

List IAM Identity Center instances:

```bash
aws sso-admin list-instances
```

Retrieve identity store users:

```bash
aws identitystore list-users \
  --identity-store-id IDENTITY_STORE_ID
```

Validate an individual user record:

```bash
aws identitystore describe-user \
  --identity-store-id IDENTITY_STORE_ID \
  --user-id USER_ID
```

### Resolution

Retrieved the valid user identifier and verified the corresponding identity record.

## Issue 2: Username Mapping Inconsistency

### Symptoms

Federated authentication encountered difficulties identifying the corresponding AWS user.

### Investigation

- Compared Microsoft Entra ID user attributes with AWS identity store records.
- Reviewed username formatting across both platforms.
- Investigated inconsistencies in identity mapping.

### Resolution

Updated usernames to align with email-based identities and verified the updated AWS user records.

## Issue 3: Authentication and Redirect Issues

### Symptoms

Users encountered sign-in failures and redirect behavior during authentication testing.

### Troubleshooting Approach

- Reviewed the federated authentication workflow.
- Investigated identity configuration across both platforms.
- Validated user records following configuration changes.
- Retested the authentication process.

## Final Outcome

Successfully established federated SSO between Microsoft Entra ID and AWS IAM Identity Center.

## Skills Demonstrated

- Root cause analysis
- Identity mapping and validation
- Authentication troubleshooting
- AWS CLI administration
- Cloud identity management
- System integration
- Technical problem-solving
- Configuration testing
- Technical documentation

## Lessons Learned

- User identifiers and usernames serve different purposes.
- Consistent identity attributes are essential for federation.
- Authentication failures require investigation across both platforms.
- Configuration changes should be followed by verification and end-to-end testing.

## Security and Privacy

All organization-specific identifiers, user records, credentials and sensitive configuration details have been excluded from this public documentation.
