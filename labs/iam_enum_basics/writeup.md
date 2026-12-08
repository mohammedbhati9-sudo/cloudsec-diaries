Lab : IAM Enumeration Writeup

Overview: IAM Enumeration is the process of discovering IAM Users, Roles, Groups, Policies within an aws account.

Purpose: To Understand who has access to aws resources and what permission they possess.

Tool: CloudGoat is an intentionally vulnerable AWS environment created by Rhino Security Labs. It allows security learners to practise identifying and exploiting misconfigurations in AWS infrastructure. CloudGoat uses Terraform to deploy the scenario into the AWS account. WSL provides the working environment, while AWS CLI is used to communicate with AWS and investigate the deployed IAM resources.

Attack Structure: CloudGoat handed me a starting set of IAM credentials with very limited permissions just enough to interact with IAM itself.

Scenario Objective: The goal is to manually enumerate IAM resources using AWS CLI and discover five hidden flags stored within different IAM resource metadata.

Enumeration Approach: Starting with the provided IAM credentials, I will investigate managed policies, inline policies, group memberships, IAM roles, and policy documents to uncover the hidden information.

Flag Discovery: Each flag is hidden in a different location, such as policy descriptions, Statement IDs (Sid), group paths, role tags, and target Resource ARNs.

Commands: 

1. Deployed the CloudGoat scenario: Runs CloudGoat through its Poetry-managed Python environment and deploys the iam_enum_basics scenario into my AWS account.

Command: poetry run cloudgoat create iam_enum_basics

2. Configure AWS Credentials

After creating the scenario, CloudGoat provides the starting IAM user's (Bob's) AWS Access Key and Secret Access Key. 
These credentials are configured as environment variables so that AWS CLI can authenticate using Bob's identity.

Commands:
export AWS_ACCESS_KEY_ID="ACCESS_KEY"
export AWS_SECRET_ACCESS_KEY="SECRET_ACCESS_KEY"

Result: The credentials are set for the current terminal session, allowing AWS CLI commands to execute using Bob's permissions.

3. Verify AWS Identity

Command:
aws sts get-caller-identity

Retrieves details of the currently authenticated AWS identity to verify which IAM user is being used.

Result: The output displays the AWS Account ID, User ID and ARN, confirming that the authenticated identity is Bob.

4. Enumerate Attached Managed Policies

Command:
aws iam list-attached-user-policies --user-name bob

Lists all customer-managed and AWS-managed policies directly attached to Bob's IAM user.

Result: A JSON response containing the attached policy names, ARNs and IDs.

What this tells us: Bob has a customer-managed IAM policy named cg-flag1-managed-policy-cgi-h-----vrscl attached to his account.

5. Inspect Managed Policy Metadata

Command:
aws iam get-policy --policy-arn <POLICY_ARN>

Retrieves the managed policy's metadata, including its description, which may contain Flag 1.

Result: A JSON response containing the policy name, ARN, description, attachment count and default version.

> The flag was hidden in the managed policy's Description field.

Flag 1: HSM{m4-----3d_p0l1cy_m------r}


6. Enumerate Inline User Policies

Command:
aws iam list-user-policies --user-name bob

Lists the names of all inline policies directly embedded in Bob's IAM user.

Finding: Discovered an inline policy named cg-flag2-inline-policy-cg----------l.

7. Inspect Inline Policy Document

aws iam get-user-policy --user-name bob --policy-name cg-flag2-inline-policy-c---------l

Retrieves the inline policy's JSON document to examine its permissions and statement details.

Finding: The Sid (Statement ID) field contained the second hidden flag.

Flag 2: H-M1------n--------y----------3d

Observation: The policy allows the action ec2:DescribeInstances on all resources (*).

8. Enumerate IAM Group Membership

Command:
aws iam list-groups-for-user --user-name bob

Lists the IAM groups that Bob belongs to, along with their metadata.

Finding: The group's Path field contained the third hidden flag.

Flag 3: H-M_--------_----------_f0und

Observation: Bob is a member of the group cg-flag3-group-cg---------l.

9. Enumerate IAM Roles

Command:
aws iam list-roles

Lists IAM roles in the AWS account along with their metadata and trust policies.

Finding: Discovered the target role cg-flag4-role-c------------l.

Observation: Its trust policy allows Bob to assume the role using sts:AssumeRole.

10. Inspect IAM Role Tags

Command:
aws iam list-role-tags --role-name cg-flag4-role-cg------------l

Retrieves the tags associated with an IAM role to identify additional metadata.

Finding: The Flag tag contained the fourth hidden flag.

Flag 4: H-M-r--3_-----_---und

11. Retrieve managed policy document

Command:
aws iam get-policy-version --policy-arn "<POLICY_ARN>" --version-id v1

Retrieves the JSON permission document of a specific managed policy version.

Finding: The policy allows s3:ListBucket and s3:GetObject actions. The Resource field contains the fifth flag.

What learned: IAM enumeration isn't just about listing users and permissions. 
Useful information can also be hidden in policy descriptions, inline policy statements, group paths, role tags, and resource ARNs.


Key Concepts:

1. IAM enumeration is the process of using whatever IAM permissions you have to map out an AWS account what users, roles, and policies exist. 

2. Inline policies are attached directly to a single user and exist only on that user they're not reusable. Managed policies are standalone, reusable policies (AWS-managed or customer-created) that can be attached to multiple users/roles/groups at once.

Misconfiguration: IAM permissions exposed resource metadata to a low-privileged user, and sensitive information was improperly stored within that metadata.

Prevention and Mitigation

To prevent this type of IAM information exposure, I would:

1. Follow Least Privilege: Give IAM users only the permissions they need to perform their tasks.

2. Secure IAM Policies: Avoid exposing sensitive information in policy descriptions, Statement IDs, paths, tags, or resource names.

3. Restrict Role Assumption: Allow only authorized users and services to assume IAM roles.

4. Review IAM Permissions: Regularly audit users, groups, roles, and attached policies to identify unnecessary access.

5. Monitor IAM Activity: Use AWS CloudTrail to track IAM-related API calls and detect suspicious enumeration activity.

6. Protect Sensitive Data: Never store secrets, passwords, or keys in IAM metadata or resource identifiers.

Key takeaway: IAM metadata should not contain secrets, and permissions should be restricted, regularly reviewed, and monitored.

One important point: hiding flags in metadata is the lab's teaching technique; the bigger real-world issue is excessive permissions and exposed sensitive information.
