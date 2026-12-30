# Lab 097 — Secure Windows Virtual Machine Deployment in Azure

**Domain:** Azure Compute (AZ-104)  
**Status:** Completed  
**Date:** 30 December 2026  
**Environment:** Shared cloud security training subscription

## Overview

In this lab, I deployed a Windows Server virtual machine in an existing Azure virtual network and subnet. I configured a private network interface, Trusted Launch, managed disk storage and boot diagnostics. The goal was to understand the security, operational and cost considerations involved in provisioning a virtual machine.

## Objectives

- Deploy a Windows Server 2022 VM using the Azure portal.
- Reuse an existing resource group, virtual network and subnet.
- Avoid direct public exposure by omitting a public IP and public inbound port rules.
- Enable Trusted Launch, Secure Boot and vTPM.
- Configure a managed OS disk and boot diagnostics.
- Validate the deployment and deallocate the VM after the exercise.

## Architecture

```mermaid
flowchart TB
    subgraph RG[Resource group: rg-az104-d3]
        subgraph VNET[Virtual network: vnet-d3]
            subgraph SUBNET[Subnet: snet-vm / 10.0.1.0/24]
                NIC[Private network interface] --> VM[Windows Server 2022 VM]
            end
        end
        VM --- DISK[Standard SSD managed OS disk]
        VM -.-> BOOT[Boot diagnostics / managed storage]
    end
```

The VM has no public IP address. Private connectivity and effective security rules still determine its reachability from other resources.

## Configuration

| Component | Configuration |
|---|---|
| Resource group | `rg-az104-d3` (existing) |
| VM | `sj-vm-win-01` |
| Region | West US 2 |
| Operating system | Windows Server 2022 Datacenter: Azure Edition, Gen2 |
| Architecture | x64 |
| VM size | `Standard_B2as_v2` — 2 vCPUs, 8 GiB RAM |
| Availability | Single VM; no infrastructure redundancy selected |
| Security type | Trusted Launch |
| Secure Boot | Enabled |
| vTPM | Enabled |
| OS disk | Standard SSD LRS; image default size (127 GiB) |
| Data disks | None |
| VNet / subnet | `vnet-d3` / `snet-vm` |
| Public IP / public inbound ports | None / None |
| Boot diagnostics | Enabled using managed storage |
| Tags | Owner, Environment, Lab |

The actual environment differs from the training exercise's suggested VM SKU and subnet range. I used the existing shared subnet and the selected `Standard_B2as_v2` SKU rather than creating a new network.

## Implementation

1. Opened Azure Portal → Virtual machines → Create.
2. Selected the existing resource group, configured the VM name, region, Windows image, size and a local administrator account. No public inbound ports were selected.
3. Selected Trusted Launch and verified Secure Boot and vTPM were enabled.
4. Selected a Standard SSD managed OS disk with no additional data disks. Retained platform-managed storage encryption; deferred encryption at host to Lab 102 and customer-managed keys to Lab 103.
5. Reused the class VNet and subnet and selected **None** for public IP.
6. Left backup and disaster recovery disabled for the temporary practice environment. Enabled managed boot diagnostics and added identifying resource tags.
7. Reviewed the configuration, deployed the VM and checked its overview properties.
8. Verified boot diagnostics and deallocated the VM after the lab.

## Validation

| Check | Result |
|---|---|
| VM provisioned | Passed |
| VM power state during validation | Running |
| VM agent status | Ready |
| Correct VNet and subnet | Passed |
| Private IP allocated | Passed |
| Public IP absent | Passed |
| Managed OS disk provisioned | Passed |
| Secure Boot and vTPM | Enabled |
| Boot diagnostics | Verified after deployment |
| Final cleanup | VM deallocated, not deleted |

**Additional follow-up:** the deployment overview showed auto-shutdown disabled. Manual deallocation was completed; auto-shutdown can be configured later if permitted. The final NIC-level NSG association was not established by the screenshots, so effective subnet/NIC security rules should be reviewed before claiming network isolation. No RDP connectivity or guest login was tested as part of this exercise.

## Evidence

Add the sanitized screenshots to the adjacent `screenshots/` directory with the following names. The relative links will work once those files are added.

- [Disk configuration](screenshots/01-disk-configuration.png)
- [Network configuration](screenshots/02-network-configuration.png)
- [Boot diagnostics](screenshots/03-boot-diagnostics.png)

## Optional Azure CLI validation

The portal was used for the actual implementation. The following commands are examples for independently reproducing the validation; they were not executed during this documented lab.

```bash
RG=rg-az104-d3
VM=sj-vm-win-01

az vm show -g "$RG" -n "$VM" --show-details \
  --query '{name:name,location:location,size:hardwareProfile.vmSize,powerState:powerState,publicIps:publicIps,securityType:securityProfile.securityType}' \
  -o table

az vm show -g "$RG" -n "$VM" \
  --query '{osDisk:storageProfile.osDisk.name,bootDiagnostics:diagnosticsProfile.bootDiagnostics.enabled,secureBoot:securityProfile.uefiSettings.secureBootEnabled,vTPM:securityProfile.uefiSettings.vTpmEnabled}' \
  -o json
```

Run commands only against your own VM in the authorized training subscription.

## Security and operational lessons

- **Reduce exposure:** omitting a public IP avoids assigning a directly public address to the VM. NSGs, routing and controlled private access are still needed for defense in depth.
- **Protect the boot chain:** Secure Boot validates trusted boot components; vTPM supports key protection and boot integrity measurements.
- **Distinguish encryption layers:** managed disks have server-side encryption at rest; encryption at host adds protection for host-side temporary storage and disk caches. Azure Disk Encryption is a separate feature.
- **Design for operability:** boot diagnostics supports troubleshooting even when interactive access to the VM is unavailable.
- **Manage costs and ownership:** deallocate idle VMs, use tags, and avoid modifying or deleting resources belonging to classmates. Managed disks can still incur storage charges after deallocation.

## References

- [AZ-104 Lab Desk: Lab 097](https://az-104-lab-desk.pages.dev/#/lab/97)
- [Microsoft Learn: Trusted Launch](https://learn.microsoft.com/en-us/azure/virtual-machines/trusted-launch/)
- [Microsoft Learn: Managed disk server-side encryption](https://learn.microsoft.com/en-us/azure/virtual-machines/disk-encryption)
- [Microsoft Learn: Network security group traffic filtering](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works)

## Next lab

Lab 098 — Deploy a Linux VM and configure SSH key authentication.
