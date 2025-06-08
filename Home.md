## Microsoft Entra ID (Formerly Azure AD / AAD, Azure AD)

**What is Microsoft Entra ID?**

* A cloud-based Identity & Access Management (IAM) service.
* Excellent at handling the complexity of modern computing environments, including hybrid (cloud and on-premise) solutions.
* It centralizes access management, providing a single control point for users to access the services they need.

**How Entra ID Works:**

* **Single ID for Everything:** Entra ID provides a single identity for users to access all resources and services. This simplifies access, especially for legacy systems and cloud applications.
* **Hybrid Identities:** It supports hybrid environments by combining on-premise identities with cloud identities, ensuring a smooth transition and unified access across both.
* **Extra Capabilities:** Entra ID offers advanced features required in modern corporate environments.

**Key Capabilities & Use Cases:**

* **Internal Employees:** Manages access for your internal workforce.
* **External Partners/Customers:** Facilitates Business-to-Business (B2B) partnerships, allowing external users to access your resources using their own company's IDs.
* **Apps (Legacy & Custom):** Provides identity and access management for various applications, including older legacy apps and custom-built solutions.
* **Cloud Services:** Integrates seamlessly with other cloud services.
* **BYOD (Bring Your Own Device) Support:** Enables employees to securely connect to work resources from their personal devices. This is achieved through collaboration with device management solutions like Intune, which applies access policies to ensure device compliance.
* **Developers:** Developers can integrate their applications with Entra ID, leveraging its built-in features for user experience and single sign-on (SSO).
* **Microsoft 365 Users:** Entra ID serves as the fundamental authentication service for all Microsoft 365 applications.

**Implementation & Security:**

* **Easy to Implement:** Entra ID is designed for easy implementation, even for complex corporate structures.
* **Security Score (Identity Secure Score):**
    * A built-in feature in the Entra ID portal.
    * Acts as a security advisor, constantly analyzing your organization's security posture.
    * Reflects the configured state of your Entra ID environment and its alignment with Microsoft's best practices.
    * Provides actionable recommendations for security improvements relevant to your current configuration.
    * Allows you to track and review the impact of your security improvements on the score.

**Terminology:**

* **Tenant:**
    * An instance of Microsoft Entra ID.
    * Contains all information related to users, configuration, devices, app registrations, and compliance policies.
    * Each tenant is unique, with a unique ID and domain name.
    * Administrators within the tenant have full control.
* **Directory:**
    * A logical container within an Entra ID tenant.
    * Helps organize all data stored within the tenant.
    * Each tenant has one directory.
* **Multi-tenant:**
    * An organization can have multiple instances of Microsoft Entra ID.
    * This implies having multiple tenant administrators and managing multiple sub-organizations (e.g., acquisitions or different geographical regions).
    * Compliance policies can be specific to each tenant.

**Key Roles in Entra ID Portal:**

* **IT Admin:** Gathers feedback, defines access management policies, and sets up security features like Multi-Factor Authentication (MFA).
* **Real-time Supervisor (Login Throttler):** Monitors and identifies suspicious logins, such as impossible travel or unusual locations, and triggers MFA or blocks access.

**Premium Licenses for Microsoft Entra ID:**

* **P1/P2:** Offer more features, including:
    * Sophisticated access policies.
    * Granular controls over devices and users.
    * Location and risk-level based access.
    * ID protection and automation capabilities.

![NotebookLM Mind Map (2)](https://github.com/user-attachments/assets/d6325a7c-6d16-4311-8614-65865511cefd)

![image](https://github.com/user-attachments/assets/3ff6fdda-afe8-4b91-ad01-f83c237451fd)

![image](https://github.com/user-attachments/assets/c95e7335-2c40-4e32-888d-b238ebf47b38)

