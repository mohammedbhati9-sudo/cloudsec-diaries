# cloudsec-diaries

AWS cloud security labs and learning notes: IAM privesc, SSRF, and misconfigs, from CloudGoat.

Each lab folder has a writeup in my own words: what I did, the commands I ran and why, and what went wrong. The learning log records what I studied each day.

## Labs

| # | Lab | Skill | Writeup |
|---|---|---|---|
| 1 | `iam_enum_basics` | IAM enumeration with leaked credentials | [Writeup](labs/iam_enum_basics/writeup.md) |
| 2 | `cloud_breach_s3` | SSRF to IMDS, credential theft, S3 exfiltration | [Writeup](labs/cloud_breach_s3/writeup.md) |
| 3 | `iam_privesc_by_attachment` | Privilege escalation via EC2 instance profile swap | Planned |
| 4 | `iam_privesc_by_ec2` | Privilege escalation via tag-based condition bypass | Planned |
| 5 | `lambda_privesc` | Privilege escalation via Lambda and PassRole | Planned |
| 6 | `codebuild_secrets` | Secrets exposure in CodeBuild | Planned |
| 7 | `iam_privesc_by_key_rotation` | Privilege escalation via MFA enrollment and key rotation | Planned |

## Learning log

Daily notes live in [`learning-log/`](learning-log/): what I learned, and one question I still have.

## Tools

AWS CLI, CloudGoat, Terraform, WSL (Kali Linux)
