# Configuring Azure AD (Entra ID) for SSO with SaaS Applications

## Overview
Azure Active Directory (now called Entra ID) allows configuring Single Sign-On (SSO) for various SaaS applications. This guide outlines the steps required to configure SSO using Entra ID.

---

## 1. Understanding Entra ID Applications

### **Enterprise Applications**
- Pre-registered applications
- Applications added manually
- Used for managing SSO and access controls

### **App Registrations**
- Backend configurations for enterprise applications
- Ties applications together within Entra ID

---

## 2. Adding a New Application for SSO

### **Steps to Add an Application**
1. Navigate to **Enterprise Applications** in Entra ID.
2. Click on **All Applications**.
3. Select **New Application**.
4. Search for the required application (e.g., `Microsoft Entra SAML Toolkit`).
5. Click **Create** to add the application to your environment.

### **Post-Application Creation**
- Application ID and Object ID are assigned.
- Various properties and configurations become available.
- Access permissions for users and groups can be managed.

---

## 3. Assigning Users and Groups

### **Steps to Assign Users/Groups**
1. Open the created application.
2. Click **Assign users and groups**.
3. Select **Add user or group**.
4. Pick a user or group (e.g., `Admin Account`).
5. Click **Assign**.

---

## 4. Configuring Single Sign-On (SSO)

### **Selecting SSO Method**
- Navigate to **Single Sign-On** settings.
- Choose one of the following options:
  - **Disabled** (No SSO setup)
  - **SAML** (Commonly used with federated authentication)
  - **Linked** (Third-party authentication providers)

### **Configuring SAML SSO**
1. Click **SAML**.
2. Provide required details:
   - **Identifier (Entity ID)**
   - **Reply URL (Assertion Consumer Service URL)**
   - **Sign-on URL** (if needed)
   - **Relay State** (if required)
3. Upload **logon certificates** if necessary.
4. Save the configuration.

---

## 5. Testing SSO Configuration

### **Steps to Test SAML Authentication**
1. Navigate to the **Single Sign-On** page.
2. Click **Test Sign-In**.
3. The system will:
   - Redirect to the login page.
   - Attempt authentication using SAML.
   - Automatically log in if credentials are valid.

---

## 6. Advanced Configurations

### **Using On-Premises AD FS for SSO**
- If integrating with an on-premises Active Directory Federated Services (AD FS), configure it under SSO settings.
- Use the provided **Metadata XML file** for configuration.

### **Conditional Access Policies**
1. Navigate to **Conditional Access**.
2. Click **New Policy**.
3. Assign users/groups (e.g., `Adele` and `Alex`).
4. Configure conditions such as:
   - Sign-in risk assessment.
   - Multi-Factor Authentication (MFA) requirements.
5. Enable the policy to enforce MFA during login.

---

## 7. Application-Specific Configurations

- Different applications have unique SSO requirements.
- Example: **Oracle** requires additional configurations compared to Microsoft Entra SAML Toolkit.
- Always refer to the application’s documentation for specific SSO setup details.

---

## Conclusion
- Entra ID (Azure AD) simplifies SSO integration with SaaS applications.
- Users and groups can be assigned appropriate permissions.
- Security can be enhanced using Conditional Access and MFA.
- Application-specific settings vary, requiring careful configuration.
