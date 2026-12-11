# Azure Cloud Infrastructure & Operations Lab

![Project Status](https://img.shields.io/badge/Status-In%20Progress-orange)
![Platform](https://img.shields.io/badge/Platform-Microsoft%20Azure-0078D4)
![Focus](https://img.shields.io/badge/Focus-Cloud%20Operations-blue)
![Documentation](https://img.shields.io/badge/Documentation-Evidence%20Based-green)

## Project Overview

This project is a hands-on Microsoft Azure lab designed to
develop and demonstrate practical cloud infrastructure,
networking, security, monitoring, and troubleshooting skills.

The lab applies Microsoft Azure fundamentals to a simulated
enterprise cloud environment while introducing practical
Azure administration and cloud operations responsibilities.

The project emphasizes controlled resource deployment,
cost governance, technical validation, incident response,
and continuous documentation using Git and GitHub.

## Project Objectives

- Understand Azure subscription and resource management.
- Implement cloud cost governance and spending controls.
- Design and deploy Azure virtual networks and subnets.
- Configure network security groups and access restrictions.
- Deploy and administer a Linux virtual machine.
- Implement Azure monitoring and alerting.
- Perform controlled incident simulations.
- Investigate and resolve cloud connectivity issues.
- Maintain evidence-based technical documentation.
- Practice Git version control throughout implementation.

## Technologies and Tools

| Technology | Intended Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure platform |
| Azure Virtual Network | Cloud network segmentation |
| Network Security Groups | Network access control |
| Azure Virtual Machines | Cloud compute resources |
| Ubuntu Linux | Server operating system |
| Azure Monitor | Resource monitoring and alerting |
| Azure Activity Log | Resource operation auditing |
| Azure Cost Management | Cost monitoring and governance |
| SSH | Secure remote administration |
| PowerShell | Local command-line operations |
| Git | Version control |
| GitHub | Project documentation and portfolio |

## Project Roadmap

| Phase | Description | Status |
|---|---|---|
| Phase 0 | Repository and documentation setup | In Progress |
| Phase 1 | Azure account and cost governance | Pending |
| Phase 2 | Azure virtual networking | Pending |
| Phase 3 | Linux virtual machine deployment | Pending |
| Phase 4 | Monitoring and alerting | Pending |
| Phase 5 | Incident simulation and troubleshooting | Pending |
| Phase 6 | Final validation, cleanup, and review | Pending |

## Proposed Network Architecture

| Resource | Planned Configuration |
|---|---|
| Resource Group | rg-az001-lab |
| Virtual Network | vnet-az001-lab |
| VNet Address Space | 10.30.0.0/16 |
| Management Subnet | 10.30.10.0/24 |
| Workload Subnet | 10.30.20.0/24 |
| Virtual Machine | vm-az001-linux |
| Operating System | Ubuntu Linux |

The architecture is subject to validation before deployment.

## Planned Incident Simulations

| Incident ID | Scenario | Status |
|---|---|---|
| INC-001 | SSH connectivity failure | Planned |
| INC-002 | Virtual machine unavailable | Planned |
| INC-003 | Unexpected NSG rule modification | Planned |
| INC-004 | Unexpected Azure resource modification | Planned |
| INC-005 | Cloud resource consumption investigation | Planned |

Each incident will include investigation steps, root cause
analysis, remediation, and post-resolution verification.

## Documentation Methodology

The project follows a checkpoint-based implementation workflow:

1. Plan
2. Configure
3. Verify
4. Troubleshoot when necessary
5. Capture technical evidence
6. Document actual results
7. Commit changes
8. Push changes to GitHub

Configuration tasks will only be marked as completed after
successful verification.

## Cost Management

This lab is designed to use an eligible Azure Free Account
or available free service allowances where practical.

Resource eligibility and estimated costs will be reviewed
before deployment.

Billable resources will be monitored and removed when
they are no longer required.

Budget alerts are not treated as hard spending limits.

## Security Considerations

- Restrict unnecessary public network access.
- Use SSH key-based authentication where applicable.
- Apply least-privilege access principles.
- Review network security rules.
- Exclude credentials and private keys from version control.
- Sanitize screenshots before publishing.
- Avoid exposing sensitive Azure account information.

## Certification and Career Alignment

This project builds upon knowledge from:

- Microsoft Certified: Azure Fundamentals (AZ-900)
- Cisco Certified Network Associate (CCNA)

It also introduces practical skills relevant to:

- Microsoft Azure Administrator (AZ-104)
- Cloud Support Engineer
- Network Operations Center (NOC) Engineer
- Junior Cloud Administrator
- IT Infrastructure Support

## Project Documentation

| Document | Description |
|---|---|
| [Project Implementation Plan](docs/00-project-plan.md) | Project scope, requirements, architecture, and implementation strategy |
| [Implementation Checkpoint Tracker](docs/00-checkpoint-tracker.md) | Project progress, verification records, and outstanding tasks |

Additional technical documentation will be added as each
implementation phase is completed.

## Project Status

**Current phase:** Phase 0 - Repository and documentation setup

This repository is actively maintained as the lab progresses.
Planned configurations are distinguished from verified
implementation results.

## Author

Kenneth Labasan

Microsoft Certified: Azure Fundamentals (AZ-900)  
Cisco Certified Network Associate (CCNA)

## Disclaimer

This is a personal educational lab intended for practical
learning and professional portfolio development. It is not
a production infrastructure deployment.