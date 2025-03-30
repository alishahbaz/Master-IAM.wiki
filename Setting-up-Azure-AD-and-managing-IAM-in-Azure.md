# Setting up Azure AD and Managing IAM in Azure

## Overview
- **Azure Active Directory (AAD)** is now called **Entra ID**.
- **Identity and Access Management (IAM)** is managed within Azure Active Directory/Entra ID and across Microsoft Azure resources.
- IAM roles and permissions can be set at multiple levels: subscription, resource group, and individual resource level.

---

## 1. Access Control at Subscription Level

### 1.1. **View My Access**
- Navigate to **Access Control (IAM)** in the Azure Subscription.
- **View My Access** shows your role assignments and any eligible assignments.
- **Check Access** allows you to review roles assigned to other users (e.g., Adele, who has no roles assigned).

### 1.2. **Add Role Assignment**
- To assign a new role, click **Add Role Assignment**.
- Role options (e.g., **Virtual Machine Contributor**, **Administrator**) are available.
- Select a role and choose **Next**.
- You can assign roles to **Users**, **Groups**, **Service Principals**, or **Managed Identities**.
- For example, assign **Virtual Machine Contributor** to **Adele** at the **subscription level**.

### 1.3. **Review and Assign**
- Review your role assignment and complete the action.
- Verify the assignment by checking access for **Adele** again after the role assignment.

---

## 2. Managing Access at Resource Group Level

### 2.1. **Access Control at Resource Group**
- Resource groups contain various Azure resources.
- IAM can also be configured at the **resource group level**.
- **View My Access** at this level shows inherited roles from the subscription scope.

### 2.2. **Role Assignment within Resource Group**
- Add role assignments for specific roles at the resource group level (e.g., **Virtual Machine Contributor**).
- For example, assign **Virtual Machine Contributor** to **Alex** at the resource group level.
- **Alex** will now have permissions at the **resource group level**, not at the subscription level.

---

## 3. Resource-Level Access Management

### 3.1. **Access Control at Resource Level**
- Access control can be configured at the **resource level** (e.g., **Log Analytics Workspace**).
- **Adele** can inherit access from the subscription → resource group → resource levels.

### 3.2. **Role Assignment for Specific Resources**
- Assign roles (e.g., **Log Analytics Contributor**) directly at the resource level.
- For example, assign **Log Analytics Contributor** to **Alan** for a specific resource (e.g., Log Analytics Workspace).
- **Alan** will now have permissions only at the **resource level**.

---

## 4. Role-based Access Control (RBAC)

### 4.1. **RBAC Configuration**
- Use **Role-based Access Control (RBAC)** to define permissions for roles within Azure.
- Administrators can configure constraints and select which roles can be assigned.
- Example: Allow users to assign specific roles, such as **Virtual Machine Administrator**.

### 4.2. **Administrator Permissions**
- As an administrator, you can define constraints on which roles users can assign to others.
- Administrators can review assignments and save configurations.
- This allows administrators to control the scope of role assignments for users and groups.

---

## 5. IAM Capabilities in Entra ID and Azure

### 5.1. **Azure AD / Entra ID Roles**
- **Azure AD / Entra ID** provides roles for managing IAM within Azure.
- Roles can be assigned across both **Azure AD / Entra ID** and **Azure resources**.
  
### 5.2. **Granular Access Control**
- IAM permissions can be assigned at multiple levels, from **subscription** down to **individual resources** for granular access control.

### 5.3. **Role Assignments Across Levels**
- IAM roles can be assigned at various levels (subscription, resource group, resource) for fine-grained control over access permissions.

---
