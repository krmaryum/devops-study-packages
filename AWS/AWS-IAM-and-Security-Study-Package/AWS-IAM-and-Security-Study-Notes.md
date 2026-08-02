# AWS IAM and Security — Study Notes

## 1. Security starts with identity

AWS security is based on knowing **who or what** is making a request, deciding **what it may do**, and recording **what happened**. Authentication verifies identity. Authorization evaluates whether the request is allowed. Auditing supplies evidence after the request.

AWS follows a shared-responsibility model. AWS secures the facilities, hardware, networks, and managed-service infrastructure. Customers secure their identities, data, workload configuration, operating systems where applicable, network paths, and permissions. The exact boundary changes with the service, but the customer always owns access decisions and data classification.

## 2. The AWS account and root user

The account is a security, ownership, and billing boundary. The **root user** is created with the account and has unrestricted access, including certain tasks that no IAM identity can perform.

Protect root access:

- Do not use root for daily administration.
- Do not create root access keys.
- Use a strong unique password stored securely.
- Register MFA and recovery options; multiple MFA devices improve resilience.
- Restrict and monitor account recovery channels.
- Alert on root sign-in or root API activity.
- In suitable AWS Organizations environments, centrally manage and remove member-account root credentials.

Root is not an emergency shortcut for routine permission errors. Troubleshoot the permission model instead.

## 3. Human and workload identities

AWS recommends federation and temporary credentials for workforce users. **IAM Identity Center** can connect to its own identity store or an external identity provider and assign permission sets across AWS accounts. Users sign in once and receive role-based temporary sessions.

For workloads:

- EC2 uses an instance profile containing an IAM role.
- Lambda uses an execution role.
- ECS tasks use task roles.
- EKS workloads can use dedicated workload identities rather than node credentials.
- CI/CD should use OIDC federation or another short-lived role mechanism.
- External workloads can use supported federation mechanisms or IAM Roles Anywhere.

An **IAM user** has long-term credentials and should be used only when federation or roles cannot support the use case. An IAM group is a collection of IAM users; roles cannot be members of groups.

## 4. Temporary credentials and AWS STS

AWS Security Token Service (STS) issues temporary credentials. A role session normally contains an access key ID, secret access key, and session token that expire. `AssumeRole`, `AssumeRoleWithSAML`, and `AssumeRoleWithWebIdentity` are common ways to obtain sessions.

Temporary credentials reduce exposure time, but they still require protection. Never log them, expose them to untrusted processes, or grant an unnecessarily long session. Use Regional STS endpoints where appropriate for resilience. A role session has the role's allowed permissions further limited by session policies and other applicable guardrails.

## 5. IAM policy anatomy

IAM policies are JSON documents. A policy normally contains:

- `Version`: policy-language version, commonly `2012-10-17`.
- `Statement`: one or more rules.
- `Effect`: `Allow` or `Deny`.
- `Action` or `NotAction`: API operations.
- `Resource` or `NotResource`: target ARNs.
- `Condition`: optional request-context tests.
- `Principal` or `NotPrincipal`: who is trusted; used in resource-based and trust policies, not identity-based policies.

Example identity policy permitting read access to one bucket's objects:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::example-training-bucket/*"
  }]
}
```

Listing a bucket uses the bucket ARN, while reading an object uses the object ARN. Correct actions and precise resources both matter.

## 6. Policy types

- **Identity-based policy:** attached to an IAM user, group, or role.
- **Resource-based policy:** attached to a resource, such as an S3 bucket, KMS key, SQS queue, or role trust policy.
- **Permissions boundary:** maximum permissions an IAM user or role may receive from identity policies; it does not grant permissions.
- **Session policy:** further restricts a temporary session.
- **Service control policy (SCP):** sets maximum available permissions for accounts or organisational units; it does not grant access.
- **Resource control policy (RCP):** centrally limits permissions available to resources in an organisation.
- **ACL:** a legacy resource-access mechanism supported by selected services.

AWS managed policies are maintained by AWS and convenient for starting, but customer managed policies offer tighter control. Inline policies have a one-to-one relationship with an identity and are harder to reuse and govern.

## 7. How AWS evaluates access

AWS begins with an **implicit deny**. It builds request context containing the principal, action, resource, environment, and session information, then evaluates all applicable policies.

The practical model is:

1. Is there an applicable explicit `Deny` anywhere? If yes, deny.
2. Do applicable organisation guardrails allow the request?
3. Do the permissions boundary and session policy allow the request where relevant?
4. Is there an applicable `Allow` from an identity-based or resource-based policy?
5. If no sufficient allow exists, deny.

Effective permissions are generally the intersection of the grants and limiting controls. Resource-based policy behaviour has important principal-specific details, so inspect the exact principal ARN and policy type when troubleshooting. Never assume that attaching `AdministratorAccess` bypasses an SCP, boundary, session policy, resource policy, or KMS key policy.

## 8. Least privilege and conditions

Least privilege means granting only required actions on required resources under required conditions. Start from the workload task, not from broad service access.

Useful condition keys include:

- `aws:PrincipalArn` or principal tags for identity context.
- `aws:RequestedRegion` for regional restrictions.
- `aws:SourceIp`, `aws:VpcSourceIp`, or VPC endpoint keys for network context.
- `aws:MultiFactorAuthPresent` for supported MFA conditions.
- `aws:ResourceTag/...` and `aws:PrincipalTag/...` for attribute-based access control (ABAC).
- `aws:SourceArn` and `aws:SourceAccount` to limit calls made by AWS services and reduce confused-deputy risk.

Use wildcards only when necessary. `Action: "*"` and `Resource: "*"` together are extremely powerful. Some actions cannot be resource-scoped, but conditions may still reduce risk.

## 9. Roles and trust policies

An IAM role separates two questions:

- **Who may assume the role?** The role's trust policy answers this.
- **What may the role session do?** Permission policies answer this.

The calling principal usually also needs permission to call `sts:AssumeRole`. Trusting an entire external account does not automatically identify which principal in that account should assume the role; the trusted account must grant that permission appropriately.

For third-party vendors, require a unique `ExternalId` supplied by the vendor to help prevent the cross-account confused-deputy problem. An external ID is a condition value, not a secret. For AWS service principals, use `aws:SourceArn` and/or `aws:SourceAccount` where the service supports them.

## 10. Federation and IAM Identity Center

Federation connects AWS access to an existing identity provider. SAML is common for enterprise workforce access, while OIDC is common for web identity and CI/CD. IAM Identity Center centralizes workforce access, account assignments, permission sets, and an AWS access portal.

Benefits include central lifecycle management, temporary credentials, consistent MFA, fewer standalone IAM users, and easier multi-account access. Removing a person from the source directory should revoke future access; existing sessions remain relevant until expiry or explicit revocation mechanisms apply.

## 11. Multi-account governance

AWS Organizations groups accounts into organisational units (OUs). Use separate accounts for production, development, security logging, and shared services to reduce blast radius.

SCPs are guardrails, not grants. For example, an SCP can deny leaving approved Regions or disabling security services. The management account should be tightly protected and kept free of normal workloads. Delegate supported security administration to dedicated accounts and centralize logs where workload administrators cannot alter them.

## 12. IAM Access Analyzer and permission review

IAM Access Analyzer can:

- Identify supported resources shared outside a zone of trust.
- Generate findings for unused roles, permissions, passwords, and access keys.
- Validate policies for syntax, security warnings, and best practices.
- Generate policies from access activity recorded in CloudTrail.

External-access analyzers are Regional for supported resources, so enable them in every used Region. Findings require investigation; archive only when access is confirmed as intended.

Use access-last-used data, credential reports, CloudTrail, and Access Analyzer to remove obsolete access. Permission reviews should be recurring, not a one-time setup task.

## 13. Access keys and credential hygiene

Prefer roles and temporary sessions. If a long-term access key is unavoidable:

- Create it for one dedicated identity and one documented purpose.
- Restrict its policy and, where useful, source conditions.
- Store it in an approved secrets system, never source control.
- Maintain at most the keys needed for controlled rotation.
- Monitor last-used information and CloudTrail activity.
- Disable first, verify, then delete when retiring it.
- Revoke immediately if exposed and investigate all activity since exposure.

Never send secret keys through chat, tickets, email, command history, build logs, or screenshots.

## 14. Data protection with KMS

AWS Key Management Service (KMS) creates and controls cryptographic keys. AWS services commonly use **envelope encryption**: a data key encrypts the data, and a KMS key protects the data key.

Important ideas:

- AWS owned keys are controlled entirely by AWS.
- AWS managed keys are visible in the account and managed by AWS for a service.
- Customer managed keys provide custom policies, lifecycle control, rotation choices, grants, and audit visibility, with added operational responsibility and cost.
- A KMS key policy is a primary authorisation control; IAM permission alone may not be sufficient.
- Encryption context can add authenticated context and policy conditions.
- Disabling or scheduling deletion of a key can make data unreadable. Treat key lifecycle changes as high risk.

Use TLS for data in transit and encryption at rest, but remember that encryption does not repair excessive identity permissions.

## 15. Secrets and parameters

AWS Secrets Manager stores, encrypts, retrieves, and can rotate credentials and API keys. Systems Manager Parameter Store stores configuration values and supports encrypted `SecureString` parameters.

Use Secrets Manager when managed rotation and secret lifecycle features are required. Use Parameter Store for hierarchical configuration and suitable secrets where its capabilities meet the requirement. In both cases, limit read and KMS decrypt permissions, use private network paths where practical, cache sensibly, monitor access, and never print secret values in logs.

## 16. Network and workload security

Identity controls do not replace network or workload controls.

- Keep application and data tiers in private subnets where appropriate.
- Use security groups as stateful least-privilege network controls.
- Use VPC endpoints to access supported AWS APIs privately and apply endpoint policies.
- Use WAF for web-request filtering and Shield capabilities for DDoS resilience.
- Patch operating systems, dependencies, AMIs, images, and functions.
- Use Inspector for supported vulnerability management.
- Use ECR scanning and signed/reviewed build pipelines.
- Protect EC2 metadata with IMDSv2 and block workloads from reaching credentials they do not need.

## 17. Logging, detection, and posture management

- **CloudTrail:** records management events and configured data events/API activity. Use a multi-Region trail or suitable organisation trail, log-file validation, protected central storage, and alerts for high-risk activity.
- **CloudWatch:** stores operational logs and metrics and triggers alarms.
- **AWS Config:** records resource configuration and evaluates compliance rules.
- **GuardDuty:** analyses supported AWS data sources to detect threats.
- **Security Hub:** aggregates and prioritises security findings and evaluates controls.
- **Detective:** supports security investigation using linked activity.
- **Macie:** discovers sensitive data in S3.
- **Inspector:** finds supported software vulnerabilities and exposure.

A finding is evidence to investigate, not automatic proof of compromise. Define ownership, severity, triage time, and remediation workflow before alerts arrive.

## 18. Incident response for suspected credential exposure

Do not destroy evidence or rotate blindly before understanding dependencies. A practical sequence is:

1. Open an incident, record time, account, identity, and source of discovery.
2. Contain the identity: disable exposed access keys, revoke sessions where supported, or apply a targeted deny.
3. Preserve CloudTrail, GuardDuty, application, and network evidence.
4. Determine actions, resources, Regions, source addresses, and persistence created by the attacker.
5. Remove malicious resources, policies, keys, users, roles, access paths, and backdoors.
6. Rotate affected secrets and restore clean workloads.
7. Validate account controls and monitor for recurrence.
8. Document root cause and improve preventive and detective controls.

Avoid deleting a compromised identity before collecting its policies and activity; deletion can remove useful context.

## 19. Common AccessDenied troubleshooting

1. Confirm the caller with `aws sts get-caller-identity`.
2. Confirm account, partition, Region, resource ARN, and API action.
3. Read the complete error, including encoded authorisation context when available.
4. Check identity policy and resource policy.
5. Check role trust policy and the caller's `sts:AssumeRole` permission.
6. Check SCP/RCP, permissions boundary, and session policy.
7. Check KMS key policy or grant if encrypted data is involved.
8. Check relevant condition values, tags, source network, and MFA context.
9. Use policy simulation carefully, then confirm with a controlled test and CloudTrail.

Do not solve an unknown denial by attaching administrator permissions.

## 20. Safe read-only lab

Use a learner account with a temporary session. These commands inspect identity and IAM metadata; exact access depends on your lab permissions.

```bash
aws sts get-caller-identity
aws configure list
aws iam get-account-summary
aws iam list-roles --max-items 10
aws iam list-policies --scope Local --max-items 10
aws iam get-account-authorization-details --max-items 10
aws accessanalyzer list-analyzers
aws cloudtrail describe-trails
```

Do not paste credentials into commands. Do not run mutation commands against production. If the CLI shows an unexpected identity, stop immediately.

## 21. Interview quick review

Be ready to explain:

- Authentication versus authorization.
- IAM user versus role versus group.
- Identity policy versus resource policy versus trust policy.
- Implicit deny versus explicit deny.
- Permissions boundary and SCP as limits, not grants.
- Federation, Identity Center, STS, and temporary credentials.
- Cross-account role flow and `ExternalId`.
- KMS key policy versus IAM policy.
- CloudTrail versus CloudWatch versus Config.
- GuardDuty versus Security Hub versus Inspector.
- Safe response to an exposed access key.

Strong answers include the trust boundary, applicable policy types, least-privilege design, audit evidence, and recovery plan.

## Official references

- [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Root user best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html)
- [IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [AWS Secrets Manager best practices](https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html)
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
