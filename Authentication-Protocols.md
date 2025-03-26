# Authentication Protocols

## Overview
- **Authentication Protocols**: Rules that verify the identity of users or devices, ensuring secure access to networks and systems.
- **Techniques**: Password-based, biometric, token-based, cryptographic.
- **Examples**: NTLM, Kerberos, LDAP, RADIUS, TACACS+.
- **Importance**: Protecting data from unauthorized access, forming the first line of defense in cybersecurity frameworks.

## Authentication Methods
- **Passwords**: Most commonly used method.
- **Biometrics**: Increasingly popular due to higher security.
- **One-Time Passwords**: Provides additional security.

## Purpose of Authentication
- **Identity Verification**: Confirms the user's identity before granting access.
- **Prevention**: Prevents unauthorized access, reducing risk of data breaches.

## Authorization
- **Definition**: Controlling the actions of authenticated users.
- **Access Control Lists**: Determine who can access specific resources.
- **Role-Based Access Control**: Defines permissions according to user roles.
- **Role-Based Scope**: Restricts resource access to user roles.
- **Permission Levels**: Determines the extent of user's access (e.g., read-only, full access).

## NTLM (New Technology LAN Manager)
- **Usage**: Windows authentication protocol.
- **Mechanism**: Uses hashing algorithm to secure passwords.
- **Limitations**: Less secure, vulnerable to replay attacks, man-in-the-middle attacks, brute force attacks.
- **Recommendation**: Migrate to more secure protocols like Kerberos or OAuth.

## Kerberos
- **Mechanism**: Utilizes tickets for authentication.
- **Advantages**: Mutual authentication, single sign-on capabilities.
- **Usage**: Popular in security environments where access control is crucial.

## LDAP (Lightweight Directory Access Protocol)
- **Functionality**: Accessing and managing distributed directory information services over an IP network.
- **Design**: Focuses on ease of implementation and use.
- **Usage**: Managing user information on various platforms, including usernames, passwords, email addresses, phone numbers.
- **Applications**: Email systems, network authentication, web applications, enterprise systems.

## RADIUS (Remote Authentication Dial-In User Service)
- **Functionality**: Centralizes network access by combining authentication and authorization.
- **Features**: Allows network administrators to manage access from a single location.
- **Usage**: Commonly used in VPNs and wireless networks.
- **Benefits**: Powerful tool for centralizing and managing network access securely and efficiently.

## TACACS+ (Terminal Access Controller Access Control System Plus)
- **Functionality**: Provides comprehensive and secure way to handle authentication, authorization, and accounting.
- **Advantages**: Added flexibility and security, preferred over RADIUS.
- **Features**: Separates authentication, authorization, and accounting functions, extensive logging capabilities.
- **Usage**: Ideal for device management in networks with multiple users requiring varying access levels.

## Multi-Factor Authentication
- **Concept**: Enhancing security against unauthorized access.
- **Importance**: Essential for improving security measures.