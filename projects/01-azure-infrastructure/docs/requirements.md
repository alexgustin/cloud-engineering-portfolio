
# Azure Infrastructure Project

## 1. Business Scenario

A hypothetical small healthcare organization needs a secure
internal application environment hosted in Microsoft Azure.

The application must be accessible to authorized internal users
without exposing its infrastructure directly to the public internet.

## 2. Functional Requirements

- Host an application on a Linux virtual machine.
- Allow authorized internal users to access the application.
- Provide Azure Storage for application files.
- Allow the application to access storage securely.
- Support administrative access for authorized IT personnel.

## 3. Security Requirements

- No public IP address on the application VM.
- SSH access restricted to an authorized administrative network.
- Application access restricted to internal users.
- Storage account must not allow public access.
- Use Microsoft Entra ID for identity and access management.
- Use managed identity rather than hardcoded application credentials.
- Apply least-privilege access permissions.
- Use Network Security Groups to control network traffic.

## 4. Availability and Recovery

- Document the application's backup requirements.
- Identify potential infrastructure failure points.
- Define an initial recovery strategy.
- Document proposed recovery objectives.

## 5. Constraints

- Personal Azure subscription.
- Limited development budget.
- No real patient information or organizational data.
- Infrastructure should be reproducible using Terraform.
- Avoid unnecessary billable resources.

## 6. Assumptions

- Internal users have an existing secure connection to Azure.
- The application is a small, single-VM workload.
- Application files are stored in Azure Blob Storage.
- This is a development environment, not production.
