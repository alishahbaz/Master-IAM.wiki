
# Setting up Privileged Access Management (PAM) in Microsoft 365 and Azure

## Access Entra Admin Center
- Navigate to admin.microsoft.com or entra.microsoft.com.
- Go to **Identity Governance**.
- Select **Privileged Identity Management**.

## Manage Entra Roles
- Click on **Assign Eligibility**.
- Select the role you want to assign (e.g., User Administrator).
- Add an assignment to your account or another user.
- Set eligibility:
  - **Permanent**: Always have permission.
  - **Time-bound**: Specify start and end dates.

## Assign Roles
- Choose roles such as:
  - **Exchange Administrator**
  - **SharePoint Administrator**
- Add assignments and set eligibility.

## Activate Roles
- Go to **Privileged Identity Management**.
- Click **My Roles**.
- Activate the role when needed.
- Example: Activate **User Administrator** role for up to 8 hours.

## Approve Requests
- Administrators can approve requests for role activation.
- Go to **Approve Requests** in Privileged Identity Management.

## Manage Groups and Azure Resources
- Assign users to specific groups or Azure resources.
- Set eligibility for managing resources like virtual machines.
- Example steps:
  - Go to **Privileged Identity Management**.
  - Click on **Groups**.
  - Add users to specific groups.
  - Assign permissions for Azure resources.

## Additional Notes
- **Minimum Activation Time**: Users must wait at least 5 minutes before deactivating a role.
- **Flexibility**: PAM allows mixing manual assignments with eligibility-based assignments.
