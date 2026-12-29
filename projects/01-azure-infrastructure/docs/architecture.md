
# Architecture Design

## Network

- Virtual Network: 10.20.0.0/16
- Application subnet: 10.20.1.0/24
- Private endpoint subnet: 10.20.2.0/24

## Compute

- One Linux virtual machine.
- No public IP.
- Application hosted on the VM.
- Administrative access restricted to an authorized network.

## Storage

- Azure Storage Account.
- Blob Storage for application files.
- Secure transfer required.
- Public network access disabled.
- Private endpoint for network connectivity.

## Identity and Security

- Microsoft Entra ID for administrative identity.
- Managed identity assigned to the VM.
- Least-privilege RBAC permissions.
- Network Security Groups on relevant subnets.
- No hardcoded credentials.

## Traffic Rules

| Traffic | Decision |
|---|---|
| Internal users -> application | Allow HTTPS |
| Authorized admins -> VM | Allow SSH |
| Public internet -> VM | Deny |
| VM -> private storage | Allow |
| Unauthorized network -> application | Deny |

## Design Tradeoffs

- A single VM keeps development costs low but introduces
  a single point of failure.
- An existing VPN connection avoids the expense of an
  Azure VPN Gateway.
- Private endpoints improve isolation but introduce
  additional Azure costs.
- High availability and disaster recovery will be
  considered in a future production design.

## Future Improvements

- Availability Zones or multiple VM instances.
- Load balancing.
- Automated backups.
- Centralized monitoring.
- Infrastructure deployment through Terraform.
