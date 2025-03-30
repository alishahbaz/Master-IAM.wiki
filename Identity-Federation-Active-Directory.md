# Identity Federation in Active Directory

## Installation and Prerequisites

- **Add Active Directory Federated Services (ADFS) Role**
  - Open **Server Manager**
  - Click **Manage** → **Add Roles and Features**
  - Select **Active Directory Federated Services (ADFS)**
  - Click **Next** and install the role

- **Prerequisites**
  - DNS entry for `adfs.training.int`
  - SSL Certificates for `adfs.training.int`
  - ADFS service account created in Active Directory

## Configuring ADFS

1. **Start ADFS Configuration**
   - Click **Configure the Federation Services**
   - Choose **Create the first federation service**
   - Provide a **Domain Administrator Account**

2. **SSL Certificate Configuration**
   - Select the **SSL certificate** (`adfs.training.int`)
   - Ensure the certificate contains the correct information

3. **Service Account Configuration**
   - Select **ADFS service account**
   - Enter the **password**

4. **Database Selection**
   - Choose **Windows Internal Database (WID)** (for small-scale setups) or **SQL Server** (for large-scale)

5. **Review and Configure**
   - Review the configuration settings
   - Click **Configure** or use **PowerShell script** for execution

## Post-Installation Steps

- **Restart Services**
  - Open **Services**
  - Restart **Active Directory Federated Services**
  - Restart the server if necessary

## Testing ADFS

- Open **PowerShell**
  - Verify ADFS response:
    ```powershell
    Test-NetConnection adfs.training.int -Port 443
    ```
  - Check ADFS properties:
    ```powershell
    Get-ADFSProperties
    ```

- **Enable IDP Initiated Sign-On**
  ```powershell
  Set-ADFSProperties -EnableIDPInitiatedSignon $true
  ```
  - Verify:
    ```powershell
    Get-ADFSProperties | Select-Object EnableIDPInitiatedSignon
    ```

- **Access ADFS Sign-On Page**
  - Navigate to: `https://adfs.training.int/adfs/ls/idpinitiatedsignon`
  - Login using **Active Directory credentials**

## Configuring Relying Party Trusts

1. **Open ADFS Management Console**
   - Go to **Administrative Tools → ADFS Management**

2. **Create Relying Party Trust**
   - Click **Add Relying Party Trust**
   - Choose **Manual Configuration**
   - Set **Identifier**: `https://adfs.training.int/adfs/ls`

3. **Add Claim Rules**
   - Select **Send LDAP Attributes as Claims**
   - Choose **Active Directory as Attribute Store**
   - Map attributes:
     - `User Principal Name` → `UPN`
     - `Email Address` → `Email`

## Authentication Methods

- **Default Authentication Methods**
  - Forms Authentication
  - Microsoft Passport Authentication

- **Customizing Authentication**
  - Edit **Authentication Policies**
  - Options include:
    - **Certificate Authentication**
    - **Windows Authentication**
  - Configure **Root Certificate Authority** for certificate authentication

## Summary

This setup allows for identity federation within Active Directory using ADFS. It provides authentication capabilities for federated users and integrates with applications via relying party trusts. Further configuration can enable additional security policies and authentication methods.
