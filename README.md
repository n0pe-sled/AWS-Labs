# Specter AWS Lab - AWS Attack Paths Learning Environment

A modular AWS-native infrastructure-as-code project designed to create hands-on labs for learning AWS privilege escalation techniques and attack paths. Each module demonstrates a specific vulnerability or misconfiguration that can be exploited to escalate privileges and retrieve a flag.

## Disclaimer

This tool creates intentionally vulnerable infrastructure for educational purposes. The maintainers are not responsible for misuse or damage caused by this tool. Always obtain proper authorization before conducting security testing.


## Overview

This lab environment is designed for security researchers, cloud security professionals, and students to practice identifying and exploiting AWS IAM privilege escalation vulnerabilities in a safe, controlled environment.

### Features

- **Modular Design**: Enable/disable specific lab exercises independently
- **GitHub Actions Integration**: Stage-based deployment and teardown from repository workflows
- **AWS Native Deployment**: AWS Organizations, CloudFormation, StackSets, and SSM Parameter Store
- **Educational Focus**: Detailed documentation with learning objectives and mitigation strategies
- **Realistic Scenarios**: IAM principals have only the exact permissions needed for the attack
- **Capture-the-Flag**: Successfully exploiting vulnerabilities reveals flags stored as SSM SecureString parameters
- **Cost Effective**: Labs use only IAM resources (no EC2, RDS, etc.) and can be destroyed when not in use

## Prerequisites

- AWS management account with permissions to create AWS Organizations accounts, StackSets, IAM resources, Lambda functions, S3 buckets, and SSM parameters
- AWS IAM user with programmatic access (access key and secret key)
- GitHub account (for forking and running GitHub Actions)

## Current Deployment Model

The supported deployment path is now CloudFormation-only:

1. Run `.github/workflows/deploy-stage1.yml` in a brand-new management account to create the AWS Organization, the `Workshop` OU, and the `Dev`, `Staging`, and `Production` member accounts.
2. Run `.github/workflows/deploy-stage2.yml` to deploy either one lab module or the full lab suite across the three member accounts with CloudFormation StackSets.
3. Run `.github/workflows/destroy-stage2.yml` to tear down an individual Stage 2 deployment or the full suite.

Flags are stored in SSM Parameter Store as SecureString parameters under `/aws-labs/<lab-prefix>/<lab-name>/flag`.

## AWS CLI Cheatsheet

New to AWS CLI or need a quick reference? Check out the [AWS CLI Cheatsheet](docs/cheatsheet.md) for comprehensive examples of:
- AWS configuration and credential management
- IAM user, role, and policy commands
- STS operations and role assumption
- CloudTrail detection queries
- Common workflows and jq tips

## Quick Start

### Recommended: GitHub Actions Deployment

The easiest way to use this lab is to fork the repository and deploy labs using GitHub Actions:

<img src="./docs/Setup/setup.gif" width="100%">

#### 1. Fork this Repository

Click the "Fork" button at the top right of this repository to create your own copy.

#### 2. Create an AWS User or Role for the Management Account

Use a principal in the brand-new management account that can:
- create and manage AWS Organizations accounts and OUs
- create CloudFormation stacks and StackSets
- create IAM roles, policies, Lambda functions, and SSM parameters
- manage the Stage 1 artifact S3 bucket

For workshop setup, the simplest option is to use an isolated management account admin role rather than trying to trim this to a narrow policy before the initial bootstrap is stable.

#### 3. Create AWS Access Keys for the newly created AWS User:
1. Log into AWS Console
2. Go to IAM -> Users -> Your User -> Security credentials
3. Click "Create access key"
4. Choose "Command Line Interface (CLI)"
5. Copy both the Access Key ID and Secret Access Key

#### 4. Configure AWS Credentials as Secrets

In your forked repository, go to **Settings** -> **Secrets and variables** -> **Actions**, then click **New repository secret** and add:

- **Name**: `AWS_ACCESS_KEY_ID`
  - **Value**: Your AWS access key ID

- **Name**: `AWS_SECRET_ACCESS_KEY`
  - **Value**: Your AWS secret access key

#### 5. Deploy Labs using GitHub Actions

1. Go to the **Actions** tab in your forked repository
2. Run **Stage 1 Bootstrap Organization**
3. Provide three unique email addresses for the `Dev`, `Staging`, and `Production` member accounts
4. Wait for Stage 1 to complete and note the `WorkshopOuId` and artifact bucket in the workflow summary
5. Run **Stage 2 Deploy Labs**
6. Choose either:
   - `suite` to deploy every lab across the workshop OU
   - a single lab name such as `createpolicyversion` to deploy one lab module
7. Leave `lab_prefix` as `aws-lab` unless you need a different naming prefix
8. Set the flag values for the lab or suite deployment and start the workflow

The Stage 2 workflow uploads the CloudFormation templates to the artifact bucket and creates the required StackSets. The workflow summary includes the entry role names and flag parameter paths for each deployed lab.

#### 6. Retrieve Lab Credentials

After Stage 2 completes, use the entry role name from the workflow summary and assume that role in the target member account:

```bash
ROLE_ARN="arn:aws:iam::ACCOUNT_ID:role/aws-lab-<labname>-entry"
CREDS=$(aws sts assume-role --role-arn "$ROLE_ARN" --role-session-name lab-session --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' --output text)
export AWS_ACCESS_KEY_ID=$(echo "$CREDS" | awk '{print $1}')
export AWS_SECRET_ACCESS_KEY=$(echo "$CREDS" | awk '{print $2}')
export AWS_SESSION_TOKEN=$(echo "$CREDS" | awk '{print $3}')
export AWS_DEFAULT_REGION="us-east-1"
```

#### 7. Complete the Labs

Use the assumed-role credentials to complete the exercises. See [Available Labs](#lab-modules) below for instructions and walkthroughs.

#### 6. Destroy Labs When Done

To avoid AWS costs, destroy the labs when you're finished:

1. Go to **Actions** tab in your repository
2. Select **Stage 2 Destroy Labs** (on the left sidebar)
3. Choose either `suite` or the single lab deployment you want to remove
4. Click **Run workflow**

### Alternative: Local Deployment

If you prefer to deploy locally, use the same two CloudFormation stages from the management account:

```bash
aws cloudformation deploy \
  --stack-name aws-labs-stage1-org-bootstrap \
  --template-file cloudformation/stage1/org-bootstrap.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    WorkshopOuName=Workshop \
    AccountNamePrefix=AWS-Labs \
    DevAccountEmail=dev@example.com \
    StagingAccountEmail=staging@example.com \
    ProductionAccountEmail=prod@example.com

aws s3 cp cloudformation/stage2/ s3://YOUR_ARTIFACT_BUCKET/cloudformation/stage2/ --recursive

aws cloudformation deploy \
  --stack-name aws-labs-stage2-suite \
  --template-file cloudformation/stage2/management/suite-stacksets.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    WorkshopOuId=ou-xxxx-yyyyyyyy \
    TemplateBaseUrl=https://YOUR_ARTIFACT_BUCKET.s3.us-east-1.amazonaws.com/cloudformation/stage2 \
    DeploymentRegion=us-east-1 \
    LabPrefix=aws-lab \
    CreatePolicyVersionFlagValue=SPECTER:cr34t3_p0l1cy_v3rs10n_pwn3d \
    AssumeRoleFlagValue=SPECTER:4ssum3_r0l3_trust_p0l1cy_pwn3d \
    PutUserPolicyFlagValue=SPECTER:put_us3r_p0l1cy_3sc4l4t10n \
    AttachRolePolicyFlagValue=SPECTER:4tt4ch_r0l3_p0l1cy_3xpl01t \
    CreateCredentialsFlagValue=SPECTER:cr34t3_cr3d3nt14ls_h4ck3d \
    UpdateAssumeRolePolicyFlagValue=SPECTER:upd4t3_trust_p0l1cy_pwn3d
```

## Lab Modules

### Available Labs

| # | Lab Name | IAM Permission | Lab Instructions | Walkthrough |
|---|----------|----------------|------------------|-------------|
| 1 | **CreatePolicyVersion** | `iam:CreatePolicyVersion` | [Instructions](docs/Labs/IAM-CreatePolicyVersion.md) | [Walkthrough](docs/Walkthroughs/IAM-CreatePolicyVersion.md) |
| 2 | **AssumeRole** | `sts:AssumeRole` | [Instructions](docs/Labs/IAM-AssumeRole.md) | [Walkthrough](docs/Walkthroughs/IAM-AssumeRole.md) |
| 3 | **PutUserPolicy** | `iam:PutRolePolicy` | [Instructions](docs/Labs/IAM-PutUserPolicy.md) | [Walkthrough](docs/Walkthroughs/IAM-PutUserPolicy.md) |
| 4 | **AttachRolePolicy** | `iam:AttachRolePolicy` | [Instructions](docs/Labs/IAM-AttachRolePolicy.md) | [Walkthrough](docs/Walkthroughs/IAM-AttachRolePolicy.md) |
| 5 | **CreateCredentials** | `iam:CreateAccessKey`<br>`iam:CreateLoginProfile` | [Instructions](docs/Labs/IAM-CreateCredentials.md) | [Walkthrough](docs/Walkthroughs/IAM-CreateCredentials.md) |
| 6 | **UpdateAssumeRolePolicy** | `iam:UpdateAssumeRolePolicy` | [Instructions](docs/Labs/IAM-UpdateAssumeRolePolicy.md) | [Walkthrough](docs/Walkthroughs/IAM-UpdateAssumeRolePolicy.md) |

### Lab Descriptions

#### 1. CreatePolicyVersion
Exploit `iam:CreatePolicyVersion` to modify a managed policy and grant yourself additional permissions.

#### 2. AssumeRole
Discover and assume an IAM role with overly permissive trust policies to escalate privileges.

#### 3. PutUserPolicy
Use `iam:PutRolePolicy` to attach a new inline policy to your own entry role, granting elevated permissions.

#### 4. AttachRolePolicy
Attach a managed policy to a role you can assume, escalating your privileges through role assumption.

#### 5. CreateCredentials
Create access keys or console passwords for privileged users using `iam:CreateAccessKey` and `iam:CreateLoginProfile`.

#### 6. UpdateAssumeRolePolicy
Modify a role's trust policy to allow yourself to assume it, gaining access to the role's permissions.

### Enabling Labs

**With GitHub Actions (Recommended):**

Run **Stage 2 Deploy Labs** and choose either `suite` or a single module name.

**For Local Deployment:**

Deploy either `cloudformation/stage2/management/single-lab-stackset.yaml` or `cloudformation/stage2/management/suite-stacksets.yaml` with the required flag parameters.

### Coming Soon

**Compute & Service Labs:**
- **EC2 Privilege Escalation** - Instance metadata service (IMDS) exploitation, user data abuse, SSM abuse, etc.
- **Lambda Privilege Escalation** - Function manipulation, `iam:PassRole` attacks, etc.
- **CloudFormation Privilege Escalation** - Stack template injection and resource manipulation

**Identity Federation Labs:**
- **OIDC Provider Privilege Escalation** - Federated identity trust relationship abuse
- **SAML Provider Privilege Escalation** - SAML assertion manipulation

## Working with Labs

### Retrieving Lab Credentials

After deploying with GitHub Actions or locally, retrieve the entry role details:

**Via GitHub Actions:**
- Check the deployment summary at the top of the workflow run page
- Use the listed entry role names and target member account IDs

**Via Local CloudFormation:**
```bash
# Inspect the Stage 2 management stack outputs
aws cloudformation describe-stacks \
  --stack-name aws-labs-stage2-suite \
  --query 'Stacks[0].Outputs'
```

**Lab-Specific Outputs:**

Each enabled lab provides outputs in this format: `<labname>_<output>`. For example:
- `createpolicyversion_entry_role_arn`
- `createpolicyversion_flag_parameter_name`
- `assumerole_entry_role_arn`
- `assumerole_privileged_role_arn`
- `createcredentials_privileged_user_name`
- `updateassumerolepolicy_privileged_role_name`

### Configuring AWS CLI for the Lab Entry Role

```bash
ROLE_ARN="arn:aws:iam::ACCOUNT_ID:role/aws-lab-<labname>-entry"
CREDS=$(aws sts assume-role --role-arn "$ROLE_ARN" --role-session-name lab-session --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' --output text)
export AWS_ACCESS_KEY_ID=$(echo "$CREDS" | awk '{print $1}')
export AWS_SECRET_ACCESS_KEY=$(echo "$CREDS" | awk '{print $2}')
export AWS_SESSION_TOKEN=$(echo "$CREDS" | awk '{print $3}')
export AWS_DEFAULT_REGION="us-east-1"

# Verify identity
aws sts get-caller-identity
```

### Retrieving the Flag

Each lab has its own unique flag stored in SSM Parameter Store. After successfully escalating privileges, retrieve the flag from the lab-specific SecureString parameter:

```bash
# Replace <lab-prefix> and <labname> with your deployment values
aws ssm get-parameter \
  --name /aws-labs/<lab-prefix>/<labname>/flag \
  --with-decryption \
  --output text
```

## Security Considerations

### For Lab Operators

- **This lab creates intentionally vulnerable IAM configurations**
- Only deploy in isolated AWS accounts dedicated to security training
- Regularly review CloudTrail logs for unexpected activity
- Set up billing alerts to prevent unexpected costs
- Use AWS Organizations SCPs to enforce account boundaries
- Destroy Stage 2 deployments when not in use

### For Lab Students

- Only use provided credentials in the designated lab environment
- Do not attempt these techniques in production environments
- Report any unintended access or issues to the lab operator
- Respect the scope of each lab exercise

## Monitoring and Logging

All lab activity is logged via AWS CloudTrail. To monitor lab usage:

```bash
# View recent IAM API calls
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=Username,AttributeValue=aws-lab-createpolicyversion-user \
  --max-results 50
```

## Cleanup

### Destroy Lab Infrastructure

**IMPORTANT:** Always destroy labs when not in use to avoid unnecessary AWS costs!

**Via GitHub Actions (Recommended):**
1. Go to **Actions** tab in your repository
2. Select **Stage 2 Destroy Labs** workflow (left sidebar)
3. Click **Run workflow**
4. Select either `suite` or the individual lab deployment you want to remove
5. Click **Run workflow** button to confirm

The destroy process deletes the Stage 2 CloudFormation management stack, which in turn removes the StackSets and the lab resources in the member accounts.

### State Management

This project uses an **artifact bucket plus CloudFormation StackSets** to distribute templates across the workshop OU. This ensures:

- **AWS-native orchestration**: The management account controls lab deployment through CloudFormation
- **Template distribution**: Stage 2 uploads the account-level templates to S3 before creating StackSets
- **Version history**: S3 versioning preserves the uploaded templates over time

**Artifact Bucket Details:**
- **Name**: Created by Stage 1 or supplied as `ArtifactBucketName`
- **Location**: Same region as labs (us-east-1)
- **Features**: Versioning enabled, encryption enabled, public access blocked
- **Lifecycle**: Created by Stage 1 and reused by Stage 2 deployments

**Important:** The artifact bucket is not deleted by Stage 2 teardown. Remove it only after you are done with the lab environment permanently.

Stage 1 is intended to be long-lived. Destroy Stage 2 stacks routinely, and remove Stage 1 only when you want to dismantle the entire workshop organization.

## Contributing

Contributions are welcome. To add a new lab module:

### 1. Create Account-Level CloudFormation Template

Create a new template in `cloudformation/stage2/account-templates/`.

Include:
- IAM resources for the lab
- a `FlagValue` parameter stored through the shared SecureString custom resource
- outputs for the entry role and any target principals

### 2. Add Management-Plane Deployment Wiring

- Add the new template to `cloudformation/stage2/management/single-lab-stackset.yaml`
- Add it to `cloudformation/stage2/management/suite-stacksets.yaml` with the required flag parameter
- Keep the provider export names aligned with the shared `common-resources.yaml` template

### 3. Create Documentation

Create lab documentation in the following locations:

**Instructions**: `docs/Labs/IAM-<Technique>.md`
- Describe the vulnerability
- List learning objectives
- Explain the attack scenario
- Document mitigation strategies

**Walkthrough**: `docs/Walkthroughs/IAM-<Technique>.md`
- Step-by-step exploitation guide
- CLI commands with expected outputs
- Flag retrieval instructions using `aws ssm get-parameter --with-decryption`

### 4. Update Workflows

- Add the new lab to `.github/workflows/deploy-stage2.yml`
- Add the corresponding suite flag input and single-lab mode support as needed
- Update the workflow summary output if the lab needs special operator guidance

### 5. Update README

Add the lab to the "Available Labs" table in `README.md` with links to instructions and walkthrough.

### 6. Submit Pull Request

Test your lab locally, then submit a pull request with:
- Description of the privilege escalation technique
- Any special considerations or dependencies
- Screenshots or examples (optional)

## Resources

- [AWS IAM Privilege Escalation Techniques](https://rhinosecuritylabs.com/aws/aws-privilege-escalation-methods-mitigation/)
- [AWS Security Documentation](https://docs.aws.amazon.com/security/)
- [AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)

## License

This project is for educational purposes only. Use responsibly and only in authorized environments.
