# Account Lifecycle Management Overview

## Introduction
Account lifecycle management (ALM) is a critical process for maintaining secure and efficient user access within a network. It involves managing user accounts throughout their entire association with an organization. The lifecycle consists of four key stages:

1. **Creation**
2. **Provisioning**
3. **Review**
4. **Deactivation**

Each stage plays a crucial role in ensuring security, compliance, and operational efficiency.

---

## Stages of Account Lifecycle Management

### 1. Account Creation
- Initiated based on HR system events (e.g., new hire, role change).
- Sets up user accounts and assigns initial access rights.
- Requires collection of user details such as:
  - Name
  - Email address
  - Contact information
- Follows **Role-Based Access Control (RBAC)** to assign permissions based on predefined roles.

### 2. Account Provisioning
- Automates account creation and access assignment.
- Uses tools such as:
  - **Microsoft Identity Manager** (on-premises environments)
  - **AWS Identity and Access Management (IAM)** (cloud-based environments)
- Enhances efficiency and minimizes errors by reducing manual intervention.

### 3. Regular Access Review
- Ensures access rights align with current job roles and organizational policies.
- Conducted **semi-annually or annually**.
- Involves:
  - **IT and Security Teams**
  - **Departmental Managers**
- Maintains **principle of least privilege (PoLP)** by minimizing unnecessary access.
- Identifies outdated or excessive permissions to mitigate security risks.
- Supports compliance with internal policies and external regulations.

### 4. Account Modification
- Adjusts access rights when a user’s role changes (e.g., promotion, transfer, department shift).
- Involves:
  - Revoking outdated permissions.
  - Assigning new permissions based on updated roles.
- Maintains **audit trails** to document changes for compliance and accountability.
- Supports security by enforcing least privilege while ensuring operational continuity.

### 5. Account Deactivation and Offboarding
- Initiated when an employee resigns or is terminated.
- Immediate actions:
  - **Revoke access** to prevent unauthorized usage.
  - **Remove access rights** from all systems.
- Ensures compliance with:
  - **Data retention policies**
  - **Legal requirements**
- Security best practices:
  - Conduct exit interviews to ensure security policies are followed.
  - Apply data archiving processes where necessary.
  - Disable login access while retention policies are being enforced.

---

## Best Practices for Account Lifecycle Management

- **Timely Deactivation**: Reduces the risk of unauthorized access during employee turnover or role changes.
- **Audit Trails & Monitoring**: Tracks account usage patterns and potential security breaches.
- **Identity Federation & Single Sign-On (SSO)**:
  - Streamlines access management across systems.
  - Reduces password fatigue.
  - Enhances security and user experience.
- **Compliance & Regulatory Adherence**: Ensures organizational security posture aligns with legal requirements.
- **Automation Tools**: Utilizes provisioning and deprovisioning tools to enhance efficiency and security.

---

## Conclusion
Effective Account Lifecycle Management strengthens security, ensures compliance, and improves operational efficiency. Organizations should integrate automated solutions and best practices to manage user accounts securely and efficiently throughout their lifecycle.
