# AWS IAM and Security — Roman Urdu Study Notes

## 1. Identity security ki bunyaad hai

AWS security mein teen basic sawal hote hain: request **kaun** kar raha hai, us ko **kya karne ki ijazat** hai, aur request ke baad **kya record** hua. Authentication identity verify karta hai. Authorization permission decide karta hai. Auditing baad mein evidence deta hai.

Shared Responsibility Model ke mutabiq AWS cloud facilities, hardware aur service infrastructure secure karta hai. Customer identities, data, permissions, workload configuration aur selected operating systems secure karta hai.

## 2. AWS account aur root user

AWS account security, ownership aur billing boundary hai. Root user ke paas complete access hota hai aur kuch tasks sirf root kar sakta hai.

- Root ko daily work ke liye use na karein.
- Root access keys create na karein.
- Strong unique password securely store karein.
- MFA aur recovery options configure karein.
- Root sign-in aur API activity par alert banayein.
- Permission issue solve karne ke liye root ko shortcut na banayein.

## 3. Human aur workload identities

Human users ke liye federation aur temporary credentials recommended hain. **IAM Identity Center** multiple accounts ke access, permission sets aur workforce sign-in ko centralize karta hai.

Workloads ke liye:

- EC2 ko instance role dein.
- Lambda ko execution role dein.
- ECS task ko task role dein.
- EKS workload ko dedicated workload identity dein.
- GitHub Actions/CI/CD ke liye OIDC role use karein.

IAM user long-term password ya access keys rakh sakta hai, is liye sirf unsupported special cases mein use karein. IAM group sirf IAM users ka collection hai; role group ka member nahi ban sakta.

## 4. STS aur temporary credentials

AWS STS temporary session credentials issue karta hai: access key ID, secret key aur session token. Yeh expiry ke baad kaam nahi karte. `AssumeRole`, SAML aur OIDC common mechanisms hain.

Temporary credentials long-term keys se safer hain, magar un ko logs ya untrusted process mein expose nahi karna chahiye. Session duration required time tak limit rakhein.

## 5. IAM policy structure

IAM policy JSON document hoti hai:

- `Version`: policy language version.
- `Statement`: rules ki list.
- `Effect`: `Allow` ya `Deny`.
- `Action`: API operation.
- `Resource`: target ARN.
- `Condition`: request context ki optional restriction.
- `Principal`: kis identity/service ko trust kiya gaya; resource aur trust policy mein use hota hai, identity policy mein nahi.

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

Bucket list aur object read ke actions/resources alag ho sakte hain. ARN ko exact samajhna zaroori hai.

## 6. Policy types

- **Identity policy:** user, group ya role ke sath attach hoti hai.
- **Resource policy:** S3 bucket, KMS key, SQS queue ya doosre supported resource ke sath hoti hai.
- **Trust policy:** role ko kaun assume kar sakta hai.
- **Permissions boundary:** identity policy ki maximum permission limit; access grant nahi karti.
- **Session policy:** temporary session ko aur restrict karti hai.
- **SCP:** organisation/account ki maximum available permissions; grant nahi karta.
- **RCP:** organisation level par resource permissions limit karta hai.

Customer managed policy ko reuse aur version/govern kiya ja sakta hai. Inline policy sirf ek identity ke andar embedded hoti hai.

## 7. Policy evaluation

AWS default se request ko **implicitly deny** karta hai. Phir applicable policies evaluate hoti hain.

1. Agar kahin applicable explicit `Deny` ho to final result Deny.
2. Organisation guardrails request ko allow karni chahiye.
3. Boundary aur session policy required permission ko limit na karein.
4. Identity ya resource policy mein required `Allow` hona chahiye.
5. Sufficient Allow na mile to request deny ho jati hai.

`AdministratorAccess` bhi SCP, boundary, session policy, resource policy ya KMS key policy ko automatically bypass nahi karta.

## 8. Least privilege aur conditions

Least privilege ka matlab sirf required action, required resource aur required context mein permission dena hai. Broad `Action: "*"` aur `Resource: "*"` se bachain.

Conditions se Region, source IP, VPC endpoint, MFA, resource tags aur principal tags restrict kiye ja sakte hain. AWS service jab aap ke resource ko call kare to supported cases mein `aws:SourceArn` aur `aws:SourceAccount` confused-deputy risk kam karte hain.

## 9. IAM role aur trust

Role mein do alag policies samjhein:

- **Trust policy:** role ko kaun assume kar sakta hai?
- **Permission policy:** assume karne ke baad session kya kar sakta hai?

Caller ko aam tor par `sts:AssumeRole` permission bhi chahiye. Third-party vendor ke liye vendor ka unique `ExternalId` trust policy condition mein use karein. External ID secret nahi, confused-deputy problem ka control hai.

## 10. Federation aur Identity Center

Federation AWS ko existing identity provider ke sath connect karti hai. Workforce ke liye SAML aur CI/CD/web identity ke liye OIDC common hai. IAM Identity Center users ko central portal, account assignments, permission sets aur temporary role sessions deta hai.

Is se IAM users kam hote hain, MFA consistent hoti hai aur employee lifecycle central directory se manage hota hai.

## 11. Organizations aur multi-account security

AWS Organizations accounts ko OUs mein group karta hai. Production, development, security logs aur shared services ko separate accounts mein rakhna blast radius kam karta hai.

SCP permission grant nahi karta; maximum permissions limit karta hai. Misal ke taur par approved Regions ke bahar resource creation ya CloudTrail disable karna deny kiya ja sakta hai. Management account mein normal workloads na rakhein aur us ko tightly protect karein.

## 12. IAM Access Analyzer

IAM Access Analyzer:

- Supported resources ka external access identify karta hai.
- Unused roles, permissions, passwords aur keys ki findings de sakta hai.
- Policy syntax aur security warnings validate karta hai.
- CloudTrail activity se least-privilege policy generate karne mein madad karta hai.

External-access analyzer Regional hai, is liye har used Region mein enable karein. Finding ko bina review archive na karein.

## 13. Access key hygiene

Roles aur temporary credentials ko priority dein. Agar long-term key unavoidable ho:

- Dedicated identity aur documented purpose use karein.
- Policy ko minimum rakhein.
- Key secret system mein store karein, Git mein kabhi nahi.
- Last-used aur CloudTrail activity monitor karein.
- Retirement par pehle disable, test, phir delete karein.
- Exposure par foran revoke/disable aur complete investigation karein.

Secret key ko chat, email, ticket, shell history, screenshot ya build log mein paste na karein.

## 14. KMS aur encryption

AWS KMS encryption keys create aur control karta hai. AWS services aksar **envelope encryption** use karti hain: data key actual data encrypt karti hai aur KMS key data key ko protect karti hai.

AWS owned key complete AWS control mein hoti hai. AWS managed key AWS service manage karta hai. Customer managed key custom policy, lifecycle, rotation choices aur detailed audit control deti hai, lekin cost aur operational responsibility barhti hai.

KMS key policy important authorization control hai; sirf IAM Allow hamesha enough nahi hota. Key disable ya delete karne se encrypted data unreadable ho sakta hai. Is change ko high risk samjhein.

## 15. Secrets Manager aur Parameter Store

Secrets Manager credentials/API keys ko encrypt, retrieve aur rotate kar sakta hai. Systems Manager Parameter Store configuration values aur encrypted `SecureString` parameters rakhta hai.

Automatic rotation required ho to Secrets Manager strong choice hai. Dono services mein read aur KMS decrypt permission limit karein, secret logs mein na print karein, aur access monitor karein.

## 16. Network aur workload security

IAM ke sath layered controls bhi use karein:

- Private application/data subnets.
- Least-privilege security groups.
- Supported services ke liye VPC endpoints aur endpoint policies.
- Web attacks ke liye WAF aur DDoS resilience ke liye Shield.
- OS, AMI, dependencies aur container images patch/scan karein.
- EC2 metadata ke liye IMDSv2.
- Har workload ko sirf us ka apna role dein.

## 17. Logging aur threat detection

- **CloudTrail:** AWS API/account activity ka audit record.
- **CloudWatch:** logs, metrics aur alarms.
- **Config:** resource configuration history aur compliance.
- **GuardDuty:** supported data sources se threat detection.
- **Security Hub:** findings aggregate aur security controls evaluate karta hai.
- **Inspector:** supported vulnerabilities/exposure.
- **Macie:** S3 sensitive data discovery.
- **Detective:** investigation context.

Central logs ko workload admins ki reach se protect karein. Alert ka owner, severity aur response time pehle define karein.

## 18. Access key expose ho jaye to response

1. Incident open karke time, account aur identity record karein.
2. Exposed key disable karein ya identity ko targeted deny se contain karein.
3. CloudTrail, GuardDuty, network aur application evidence preserve karein.
4. Har Region mein attacker actions aur created persistence search karein.
5. Malicious resources, policies, users, roles aur backdoors remove karein.
6. Affected secrets rotate aur clean workload restore karein.
7. Monitoring se recurrence check karein.
8. Root cause document karke controls improve karein.

Evidence collect kiye baghair compromised identity delete karna useful context khatam kar sakta hai.

## 19. AccessDenied troubleshooting

1. `aws sts get-caller-identity` se actual caller verify karein.
2. Account, Region, action aur resource ARN check karein.
3. Identity policy aur resource policy review karein.
4. Role trust aur caller ki `sts:AssumeRole` permission dekhein.
5. SCP/RCP, boundary aur session policy check karein.
6. Encrypted resource ke liye KMS key policy/grant dekhein.
7. Conditions, tags, MFA aur source network values verify karein.
8. Controlled test aur CloudTrail se result confirm karein.

Unknown denial ko solve karne ke liye AdministratorAccess attach na karein.

## 20. Safe read-only lab

Temporary learner session use karein:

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

Commands mein credentials paste na karein. Unexpected identity nazar aaye to foran stop karein. Production par mutation practice na karein.

## Official references

- [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Root user best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html)
- [IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [Secrets Manager best practices](https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html)
