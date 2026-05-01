# IAM Privilege Escalation: PutUserPolicy

## Overview

This module demonstrates the self-policy privilege escalation pattern in AWS IAM. In the current lab implementation, the entry principal is an IAM role that has `iam:PutRolePolicy` on itself, allowing it to create or update inline policies attached to that role.

## Attack Path

1. **Initial State**: The IAM role has limited permissions:
   - Can view its own role information
   - Can list and read inline policies attached to itself
   - Can use `iam:PutRolePolicy` on its own role

2. **Exploitation**: The attacker creates or updates an inline policy to grant themselves elevated privileges:
   ```bash
   aws iam put-role-policy \
     --role-name <role-name> \
     --policy-name escalated-policy \
     --policy-document file://escalated-policy.json
   ```

3. **Post-Exploitation**: The new inline policy is immediately applied, granting the attacker elevated permissions to access sensitive resources.

## Lab Objectives

- Understand how self-policy write access can be abused for privilege escalation
- Learn to identify vulnerable IAM configurations
- Practice exploiting the vulnerability to escalate privileges
- Understand the difference between inline policies and managed policies
- Learn mitigation strategies

## Resources Created

- `aws_iam_role.entry_role`: An IAM role with inline-policy write access on itself
- `aws_iam_role_policy.initial_policy`: Initial inline policy with limited permissions

## Initial Permissions

The role starts with:
- `iam:GetRole` on itself
- `iam:ListRolePolicies`, `iam:GetRolePolicy`, `iam:ListAttachedRolePolicies` on itself
- `iam:PutRolePolicy` on itself (**the escalation vector**)

## Vulnerable Configuration

The role has an inline policy allowing:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EscalationVector",
      "Effect": "Allow",
      "Action": ["iam:PutRolePolicy"],
      "Resource": "arn:aws:iam::ACCOUNT_ID:role/aws-lab-putuserpolicy-entry"
    }
  ]
}
```

## Lab Goals

The goal is to:
1. Use `iam:PutRolePolicy` to create a new inline policy granting elevated permissions
2. Access resources that were previously denied
3. Demonstrate successful privilege escalation
