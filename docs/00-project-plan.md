# AZ-001 — Project Implementation Plan

## 1. Project Information

| Attribute | Description |
|---|---|
| Project ID | AZ-001 |
| Project Name | Azure Cloud Infrastructure & Operations Lab |
| Environment | Microsoft Azure |
| Project Type | Personal hands-on infrastructure lab |
| Project Status | In Progress |
| Budget Strategy | Azure Free Account or eligible free services |
| Version Control | Git and GitHub |
| Implementation Method | Checkpoint-based deployment |

## 2. Business Scenario

A simulated organization requires a small cloud infrastructure
environment to support a Linux-based workload.

The infrastructure must provide secure network connectivity,
controlled administrative access, resource monitoring,
operational visibility, and cost governance.

The environment will also support controlled incident simulations
to demonstrate cloud troubleshooting and operational procedures.

## 3. Project Scope

### In Scope

- Azure subscription verification
- Resource group management
- Resource tagging
- Budget configuration and cost monitoring
- Virtual network deployment
- Subnet configuration
- Network security groups
- Linux virtual machine deployment
- SSH-based remote administration
- Azure Monitor and Activity Log
- Operational alerting
- Controlled incident simulations
- Technical documentation
- Git version control
- Resource cleanup and cost validation

### Out of Scope

- Production infrastructure deployment
- Enterprise-scale high availability
- Paid enterprise security services
- Azure Firewall
- Azure Bastion deployment
- Azure VPN Gateway deployment
- Unnecessary premium Azure services

Additional services may be considered only after reviewing
their technical requirements and cost implications.

## 4. Project Requirements

| ID | Requirement |
|---|---|
| REQ-001 | Azure subscription and billing status must be verified |
| REQ-002 | Resource costs must be reviewed before deployment |
| REQ-003 | Resources must follow consistent naming conventions |
| REQ-004 | Network address ranges must not overlap with connected networks |
| REQ-005 | Administrative access must be restricted |
| REQ-006 | SSH authentication must use secure methods |
| REQ-007 | Relevant resource operations must be observable |
| REQ-008 | Monitoring and alerting must be tested |
| REQ-009 | Incident simulations must include recovery validation |
| REQ-010 | Technical documentation must reflect actual results |
| REQ-011 | Sensitive information must not be published |
| REQ-012 | Unnecessary billable resources must be removed |

## 5. Proposed Resource Naming Convention

| Resource Type | Proposed Name |
|---|---|
| Resource Group | rg-az001-lab |
| Virtual Network | vnet-az001-lab |
| Management Subnet | snet-management |
| Workload Subnet | snet-workload |
| Network Security Group | nsg-az001-workload |
| Virtual Machine | vm-az001-linux |
| Network Interface | nic-az001-linux |
| Public IP | pip-az001-linux |
| Action Group | ag-az001-operations |
| Budget | budget-az001-lab |

Resource names remain subject to service-specific requirements
and deployment validation.

## 6. Proposed IP Addressing Plan

| Network | CIDR | Purpose |
|---|---|---|
| Azure Virtual Network | 10.30.0.0/16 | Cloud network address space |
| Management Subnet | 10.30.10.0/24 | Reserved management segment |
| Workload Subnet | 10.30.20.0/24 | Linux workload |

The management subnet will remain unused initially.

Address ranges will be reviewed before deployment.

## 7. Implementation Phases

| Phase | Description | Deliverable |
|---|---|---|
| P0 | Repository setup | Initialized documentation repository |
| P1 | Account and cost governance | Verified subscription and cost controls |
| P2 | Virtual networking | Validated VNet, subnets and security rules |
| P3 | Compute deployment | Operational Linux virtual machine |
| P4 | Monitoring | Verified monitoring and alerting |
| P5 | Incident simulation | Documented troubleshooting cases |
| P6 | Cleanup and review | Final documentation and cost validation |

## 8. Cost Governance Strategy

- Verify subscription eligibility before deployment.
- Review estimated resource costs.
- Prefer free services or eligible free allowances.
- Avoid unnecessary premium services.
- Configure budget notifications where supported.
- Monitor resource consumption.
- Deallocate virtual machines when appropriate.
- Remove unnecessary disks and public IP addresses.
- Validate remaining resources after cleanup.

Virtual machine deallocation does not necessarily eliminate
all associated resource charges.

Budget alerts do not automatically enforce spending limits.

## 9. Security Strategy

- Restrict inbound administrative connections.
- Prefer SSH key-based authentication.
- Apply least-privilege principles.
- Avoid unnecessary public exposure.
- Review network security group rules.
- Protect credentials and private keys.
- Sanitize screenshots and configuration exports.
- Review staged Git changes before publication.

## 10. Implementation Workflow

Every major implementation task follows this workflow:

1. Planning
2. Configuration
3. Verification
4. Troubleshooting, when required
5. Evidence collection
6. Documentation
7. Security review
8. Git commit
9. Git push

Related documentation changes may be grouped into a single
meaningful commit.

## 11. Project Success Criteria

The project will be considered successful when:

- Azure subscription and cost limitations are understood.
- The planned cloud network is deployed and verified.
- The Linux virtual machine is securely accessible.
- Network access restrictions are tested.
- Monitoring and alerting are demonstrated.
- Controlled incidents are investigated and resolved.
- Technical evidence supports documented results.
- Project documentation is published on GitHub.
- Unnecessary billable resources are removed.

## 12. Project Constraints

- Azure subscription eligibility is not yet verified.
- Free service availability may vary.
- Resource availability depends on region and subscription.
- Deployment decisions must account for potential charges.
- Planned configurations are not considered implemented
  until successfully verified.