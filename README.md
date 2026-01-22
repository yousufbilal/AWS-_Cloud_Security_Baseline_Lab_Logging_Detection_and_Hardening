# AWS Cloud Security Baseline Lab (Hardening + Audit Evidence)

This project demonstrates a practical AWS cloud security baseline by intentionally introducing common cloud misconfigurations and remediating them using AWS-native controls. Evidence is captured using AWS CloudTrail to support auditability and investigation.

---

## What this project demonstrates

- **Attack surface reduction** by hardening SSH access to an EC2 instance (0.0.0.0/0 → trusted admin IP /32)
- **Data exposure prevention** by remediating an intentionally misconfigured public S3 bucket policy
- **Identity hardening** using MFA and root minimisation (operational tasks moved to IAM users)
- **Least privilege enforcement** through IAM policy refinement using real AccessDenied errors
- **Audit & investigation capability** through CloudTrail event inspection (who/what/when/where)

---

## Cloud Environment Overview

- **AWS Region:** `eu-north-1` (Europe – Stockholm)
- **Services used:** EC2, IAM, S3, CloudTrail
- **Trail name:** `cloud-sec-trail`

---

## Architecture

Administrator workflow:
- Local laptop → Internet → EC2 instance via SSH (TCP/22)
- CloudTrail enabled to record security-relevant management actions
- CloudTrail logs delivered to an S3 log bucket

📌 Architecture diagram:
- `diagrams/`

---

## Findings & Remediation (Evidence-Based)

### Finding 1 — Public SSH Exposure (EC2 Security Group Misconfiguration)

**Before:** SSH (TCP/22) allowed from `0.0.0.0/0` (internet exposed)  
**Fix:** SSH restricted to trusted administrator IP only (e.g., `149.170.253.200/32`)  
**Why it matters:** prevents automated scanning and brute-force access attempts

**Evidence stored in:**
- `evidence/ec2/`
- `evidence/cloudtrail/`

---

### Finding 2 — Public S3 Object Exposure (Bucket Policy Misconfiguration)

**Before:** S3 bucket made public by disabling Block Public Access and applying a public-read bucket policy  
**Fix:** removed public bucket policy + re-enabled Block Public Access  
**Validation:** Object URL returns `AccessDenied`

**Evidence stored in:**
- `evidence/s3/`
- `evidence/cloudtrail/`

---

## Identity Governance & Least Privilege

### Root minimisation + MFA
Root account has unrestricted access and should not be used for day-to-day operational activity. This lab demonstrates improved governance by using IAM users with MFA instead of root.

- Admin IAM user: `admin_Muhammad_Bhatti` (AdministratorAccess + MFA)
- Least privilege user: `cloudsec_leastpriv` (restricted permissions + refinement)

Evidence stored in:
- `evidence/iam/`

---

### Least privilege enforcement (policy refinement)
A restricted IAM policy was applied to the least privilege user. Console usage produced AccessDenied errors, demonstrating enforcement of least privilege and the need to refine permissions based on required Describe* actions.

Evidence stored in:
- `evidence/iam/`
- `evidence/cloudtrail/`

---

## CloudTrail Audit Evidence

CloudTrail events were inspected to validate accountability and investigation capability, including:
- identity type (root vs IAM user)
- eventName and eventSource
- eventTime
- sourceIPAddress
- mfaAuthenticated flag (where applicable)

Evidence stored in:
- `evidence/cloudtrail/`

---

## Report

Full case study report (PDF):
- `report/`

---

## Policies

- S3 public policy (before remediation): `policies/`
- IAM least privilege policy (after refinement): `policies/`

---

## Lessons Learned

- Misconfiguration is one of the biggest sources of cloud security risk.
- Restricting admin ports drastically reduces attack surface.
- S3 security requires understanding multiple permission layers (BPA + policy + IAM + ACL).
- Least privilege policies often require iteration due to AWS Console background API calls.
- CloudTrail enables non-repudiation and supports incident investigation.

---

## Future Improvements

- Enable and document GuardDuty findings (threat detection)
- Enable VPC Flow Logs for network visibility
- Query CloudTrail logs using Athena for threat hunting detections
