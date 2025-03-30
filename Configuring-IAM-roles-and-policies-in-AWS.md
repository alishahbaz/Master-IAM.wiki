# Configuring IAM Roles and Policies in AWS

## Overview
This guide walks through configuring IAM roles, policies, user groups, and users in AWS using the Amazon Web Console.

---

## IAM Console Overview
- Access the IAM console through **Security and Compliance** section in AWS Services.
- Options available:
  - **Users**
  - **User Groups**
  - **Roles**
  - **Policies**
  - **Security Recommendations**
  - **IAM Identity Center** (optional for managing accounts)

---

## Creating Users
- Navigate to **Users** and click **Create User**.
- **Naming**: Usernames should not have spaces. (Use specific account IDs)
- **Next Steps**:
  - Add users to a group.
  - Option to create a group or copy permissions from an existing one.
  - Click **Create User**.

### Example:
1. **Test User 1**:
   - Create user.
   - Add to a group.
2. **Test User 2**:
   - Create user.
   - Add to a group.

---

## Creating User Groups
- Navigate to **User Groups** and click **Create Group**.
- **Naming**: Name the group (e.g., `finance`, `engineering`).
- **Group Creation**: You can create multiple groups with no permissions assigned initially.

### Example:
1. **Finance Group**:
   - Create group.
2. **Engineering Group**:
   - Create group.

---

## Associating Users with Groups
- Navigate to **Users**.
- Select a user (e.g., **Test User 1**).
- Assign to a group (e.g., **Finance**).
- Repeat for other users (e.g., **Test User 2** → **Engineering**).

---

## Assigning Permissions to User Groups
- Navigate to **User Groups** and select a group.
- Add permissions by clicking **Add Permissions**.
- **Attach Policies**: Policies like `Administrator Access` or `EC2 Full Access` can be added to the group.

### Example:
1. **Finance Group**: Attach **EC2 Full Access**.
2. **Engineering Group**: Attach other relevant policies.

---

## Creating Custom Policies
- Navigate to **Policies** and click **Create Policy**.
- Use **Visual Editor** or **JSON Editor** to define permissions for services like EC2.
- **Defining Permissions**: Choose actions (e.g., `DescribeInstances`) and specify resources.
- **Save the Policy**: Give it a custom name (e.g., `Custom Policy 1`).
- Attach custom policies to groups or users as needed.

---

## Roles in AWS IAM
- **Creating Roles**: Go to **Roles** and click **Create Role**.
  - Select the **Use Case** (e.g., **EC2** for an EC2 instance role).
  - Assign policies and give the role a name (e.g., `Custom Role`).
- **Permissions**: Roles inherit permissions that allow them to interact with AWS resources.

### Example:
1. **EC2 Role**: Create role for EC2 with permissions for managing systems.
2. **Attach Role**: Assign roles to resources like EC2 instances.

---

## Using Roles with IAM Users
- Roles are typically for temporary access to perform specific tasks.
- To assign roles to a user, you need to:
  - Go to **Users** → Select a user.
  - Add permissions via **Security Credentials** → **Access Keys**.
  - If using **Roles**, ensure correct trust relationships are defined.

---

## Trust Policies and Role Permissions
- **Trust Relationship**: Modify the trust relationship to allow specific users or services to assume a role.
  - This can be done in the **Trust Relationships** section under the role settings.
  - Edit the policy to specify **Principal** (e.g., AWS account or IAM user) and their ARN.
  - Example syntax for ARN: `arn:aws:iam::account-id:user/username`.
- Modify **Trust Policy** carefully as incorrect configurations can lead to permission issues.

---

## Recap
- **User Groups**: Used to organize users and assign policies.
- **Users**: Individual accounts in AWS, which can be associated with user groups.
- **Policies**: Define permissions for users and groups.
- **Roles**: Assign temporary permissions for specific AWS resources or services.

---

## Final Notes
- Focus on creating **user groups** with predefined policies for easier management.
- **Roles** are better suited for temporary permissions and are often used for AWS services.
- **Trust Policies** should only be modified for advanced configurations.

---

This guide outlines the steps to configure IAM roles, policies, users, and groups in AWS. By following this process, you can ensure secure and efficient management of identities and access across AWS resources.
