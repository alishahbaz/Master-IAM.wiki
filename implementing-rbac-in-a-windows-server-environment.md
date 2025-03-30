# Implementing RBAC in a Windows Server Environment

## Overview
Role-Based Access Control (RBAC) is an approach used to restrict system access to authorized users based on predefined roles. In a Windows Server environment, RBAC is implemented using security groups and delegation of control in Active Directory.

---

## Prerequisites
- Windows Server with Active Directory installed
- Domain Controller configured
- Administrative privileges to manage Active Directory

---

## Steps to Implement RBAC

### 1. Understanding Default Security Groups
- **Active Directory** comes with default security groups, including:
  - Domain Admins
  - Domain Users
  - Domain Computers
  - Enterprise Admins
  - Domain Guests
- However, these groups may not always be granular enough for RBAC implementation.

### 2. Creating Organizational Units (OUs)
- **Step 1:** Open **Active Directory Users and Computers (ADUC)**
- **Step 2:** Right-click on the domain → **New → Organizational Unit (OU)**
- **Step 3:** Uncheck **Protect container from accidental deletion**
- **Step 4:** Name the OU (e.g., `RBAC`)

### 3. Creating Security Groups
- **Step 1:** Right-click inside the newly created `RBAC` OU → **New → Group**
- **Step 2:** Choose **Security Group**
- **Step 3:** Create groups based on roles, such as:
  - `User Administrator`
  - `Helpdesk Administrator`
  - `Website Administrator`
  - `Password Administrator`

### 4. Assigning Users to Security Groups
- **Step 1:** Create test users
  - Right-click inside the `RBAC` OU → **New → User**
  - Example users: `TestUser1`, `TestUser2`
  - Set passwords and configure properties
- **Step 2:** Assign users to groups
  - Go to **Security Group → Properties → Members → Add**
  - Add `TestUser1` to `User Administrator`
  - Add `TestUser2` to `Helpdesk Administrator`

### 5. Delegating Control
- **Step 1:** Right-click on the **OU**
- **Step 2:** Select **Delegate Control**
- **Step 3:** Choose a security group (e.g., `User Administrator`)
- **Step 4:** Select specific tasks, such as:
  - Create/Delete/Manage User Accounts
  - Reset Passwords
  - Modify Account Properties
- **Step 5:** Click **Finish**

### 6. Assigning Advanced Permissions
- **Step 1:** Enable **Advanced Features** in ADUC
- **Step 2:** Right-click on the OU → **Properties → Security**
- **Step 3:** Click **Advanced** to view and edit special permissions
- **Step 4:** Define additional permissions as needed

### 7. Delegating Control at the Domain Level
- **Step 1:** Right-click the **Domain Root** → **Delegate Control**
- **Step 2:** Select a security group (e.g., `Helpdesk Administrator`)
- **Step 3:** Choose **Custom Task**
- **Step 4:** Apply delegation to:
  - The entire domain
  - Specific OUs or substructures
- **Step 5:** Define detailed permissions (e.g., create child objects, reset passwords, etc.)

---

## Summary
1. **Create OUs** to structure role-based access.
2. **Create Security Groups** for different administrator roles.
3. **Assign Users** to respective security groups.
4. **Use Delegation of Control** to assign permissions at OU or domain level.
5. **Review & Fine-tune Permissions** using advanced security settings.

---

## Benefits of RBAC in Windows Server
- **Granular Access Control:** Users receive permissions based on roles.
- **Improved Security:** Limits unnecessary access.
- **Simplified Administration:** Easy to manage permissions via groups.
- **Scalability:** Can be expanded with additional roles and groups.

By implementing RBAC properly, IT administrators can enforce least privilege access and streamline user management efficiently.
