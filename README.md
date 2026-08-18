# Microsoft Entra ID and Intune Endpoint Management Lab

## Project Overview

This project simulates cloud-based identity and endpoint administration using Microsoft Entra ID, Microsoft Intune, Windows 11 Enterprise, and Oracle VirtualBox.

The lab demonstrates how an IT administrator can create a cloud user, assign a licence, join a Windows device to an organisation, enrol the device in mobile device management, and deploy a configuration policy.

## Lab Environment

- Microsoft Entra ID
- Microsoft Intune Plan 1
- Microsoft 365 Admin Center
- Windows 11 Enterprise
- Oracle VirtualBox
- Microsoft Authenticator

## Configuration Completed

### Cloud Identity Administration

- Created the user `John Tan` in Microsoft Entra ID.
- Added the user to the `IT Employees` security group.
- Configured job and department information.
- Registered Microsoft Authenticator for multifactor authentication.

### Licensing

- Assigned a Microsoft Intune Plan 1 licence to John Tan through the Microsoft 365 Admin Center.

### Device Join and Enrollment

- Prepared a Windows 11 Enterprise virtual machine named `CLOUDPC01`.
- Joined CLOUDPC01 to the `Brendan IT Lab` Microsoft Entra tenant.
- Signed in to Windows using John Tan's Entra account.
- Manually enrolled CLOUDPC01 in Microsoft Intune mobile device management.
- Verified that John Tan was recorded as the device's primary user.
- Confirmed that the device reported as compliant in Intune.

### Policy Deployment

- Created an Intune Settings Catalog policy named `IT - Prevent Desktop Background Changes`.
- Enabled the `Prevent changing desktop background` user setting.
- Assigned the policy to the `IT Employees` security group.
- Synchronized CLOUDPC01 with Intune.
- Verified that Windows disabled the background controls for John Tan.

## Verification Evidence

- [CLOUDPC01 Intune enrollment and compliance](screenshots/cloudpc01-intune-enrollment-compliant.png)
- [Microsoft Entra join and Intune MDM enrollment](screenshots/cloudpc01-entra-join-and-mdm-enrollment.png)
- [Intune background policy applied](screenshots/intune-background-policy-applied.png)

## What I Learned

- Microsoft Entra ID manages cloud identities, authentication, groups, and organisational access.
- Microsoft Intune manages enrolled devices, applications, security settings, and compliance.
- Joining a device to Entra ID and enrolling it in Intune are separate processes.
- Users require the appropriate Intune licence before their devices can be managed.
- Entra security groups can be used to target Intune policies.
- Cloud policy deployment may require device synchronization and time to process.

## Key Administration Flow

1. Create the user in Microsoft Entra ID.
2. Add the user to the relevant security group.
3. Assign the required licence.
4. Join the Windows device to Microsoft Entra ID.
5. Enrol the device in Microsoft Intune.
6. Create and assign an Intune configuration policy.
7. Synchronize the device and verify the result.

## Disclaimer

This is a personal home-lab project created for learning and portfolio purposes. It does not represent production Microsoft Entra ID or Intune administration experience.
