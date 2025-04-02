# Setting Up Logging in Azure AD

## Overview
Azure AD (Entra ID) provides various logging capabilities that allow administrators to monitor and analyze activity within their Microsoft Azure tenant. Logs can be stored, queried, and exported to different services like Log Analytics, Event Hub, or third-party applications.

## Logging Features in Azure AD
### 1. Types of Logs
- **Sign-in Logs**: Provides details on sign-in attempts.
- **Audit Logs**: Records changes made in Azure AD.
- **Provisioning Logs**: Tracks provisioning activities.
- **Health Logs**: Displays health status and diagnostics.

### 2. Log Analytics and Diagnostic Settings
- **Diagnostic Settings**:
  - Configures where logs are stored.
  - Can be sent to:
    - **Log Analytics Workspace** (for querying and analysis)
    - **Storage Account** (for long-term archival)
    - **Event Hub** (for real-time streaming)
    - **Third-party applications**
- **Log Analytics**:
  - Allows querying of logs using Kusto Query Language (KQL).
  - Provides predefined queries for various Azure resources.

## Configuring Diagnostic Settings
### 1. Accessing Diagnostic Settings
- Navigate to **Microsoft Entra ID (Azure AD)**.
- Go to **Monitoring > Diagnostic Settings**.

### 2. Adding a Diagnostic Setting
- Click **Add Diagnostic Setting**.
- Select the types of logs to send:
  - **Audit logs**
  - **Sign-in logs**
  - **Provisioning logs**
  - **Health logs**
- Choose a destination:
  - **Log Analytics Workspace**
  - **Storage Account**
  - **Event Hub**
  - **Third-party application**
- Click **Save**.

### 3. Editing an Existing Diagnostic Setting
- Navigate to **Diagnostic Settings**.
- Click **Edit Settings**.
- Modify the log types and destinations as needed.
- Click **Save**.

## Creating a Log Analytics Workspace
### 1. Steps to Create a Log Analytics Workspace
- Navigate to **Log Analytics Workspaces**.
- Click **Create**.
- Select a **Resource Group**.
- Enter a unique name for the workspace.
- Click **Review + Create**.
- Once created, logs can be directed to this workspace.

### 2. Querying Logs in Log Analytics
- Navigate to **Log Analytics**.
- Use KQL queries to filter logs:
  ```kql
  SigninLogs
  | where ResultType == 0
  ```
- Run the query to retrieve sign-in logs.

## Logging Configuration for Other Azure Resources
### 1. Resource Group Logging
- Navigate to a **Resource Group**.
- Scroll down to **Diagnostic Settings**.
- Configure logs similarly to Azure AD.

### 2. Public IP Address Logging
- Navigate to **Public IP Address**.
- Click **Diagnostic Settings**.
- Select **Audit logs, all logs, and all metrics**.
- Choose a **destination** and click **Save**.

### 3. Logic Apps Logging
- Navigate to **Logic Apps**.
- Scroll down to **Diagnostic Settings**.
- Click **Add Diagnostic Setting**.
- Choose **All logs, all metrics**.
- Select a **Log Analytics Workspace** or other destination.
- Click **Save**.

## Exporting Logs
- Navigate to **Sign-in Logs** or **Audit Logs**.
- Click **Export Data**.
- Choose a **destination** (e.g., Azure Sentinel, Storage Account).
- Logs are automatically audited and can be exported for further analysis.

## Summary
- Azure AD (Entra ID) has built-in logging for sign-ins, audits, provisioning, and health.
- Logs can be stored in Log Analytics, Storage Accounts, Event Hubs, or third-party apps.
- Diagnostic settings allow administrators to configure where logs are sent.
- Log Analytics enables querying and visualization of logs.
- Microsoft Sentinel can be integrated for advanced security monitoring.
