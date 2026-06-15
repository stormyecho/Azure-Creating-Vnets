# Azure Virtual Network Deployment via PowerShell

Provisioning a production-grade VNet topology using Azure Cloud Shell — no portal clicks required.

---

## Lab Objectives

- Deploy a Virtual Network with a /16 address space
- Create and associate a Network Security Group
- Configure a primary and secondary subnet within the VNet

---

## Architecture Overview

```
Azure Subscription
└── Resource Group (East US)
    ├── Virtual Network — 10.0.0.0/16
    │   ├── Primary Subnet   — 10.0.1.0/24  ← NSG attached
    │   └── Secondary Subnet — 10.0.2.0/24  ← NSG attached
    └── Network Security Group
```

> All resources are deployed programmatically via PowerShell cmdlets in Azure Cloud Shell, bypassing the portal UI entirely.

---

## Prerequisites

- An active Azure subscription
- Access to Azure Cloud Shell (PowerShell mode)
- A storage account and file share provisioned for Cloud Shell persistence

> **Cloud Shell setup:** On first launch, navigate to **Advanced Settings** in the Cloud Shell initialization prompt and create a new storage account and file share. This is required for Cloud Shell to persist sessions.

---

## Deployment Walkthrough

### 1. Create the Virtual Network

PowerShell hashtables are used throughout this lab to cleanly separate parameter definitions from cmdlet execution. A hashtable stores key-value pairs in an `@{ }` block, which is then splatted into a cmdlet using the `@variableName` syntax — keeping the code readable and easy to modify.

```powershell
# Define VNet parameters
$vnet = @{
    Name              = 'Lab-VNet'
    ResourceGroupName = 'Lab-RG'
    Location          = 'EastUS'
    AddressPrefix     = '10.0.0.0/16'
}

# Provision the VNet and capture the object for later use
$EVvnet = New-AzVirtualNetwork @vnet
```

Capturing the output in `$EVvnet` is intentional — this object reference is needed when attaching subnets in a later step.

---

### 2. Create and Associate the Network Security Group

The NSG is created using the same hashtable pattern. At this stage the NSG has no inbound or outbound rules defined — it acts as a policy container that will be associated to subnets.

```powershell
# Define NSG parameters
$nsg = @{
    Name              = 'Lab-NSG'
    ResourceGroupName = 'Lab-RG'
    Location          = 'EastUS'
}

# Provision the NSG
$EVnsg = New-AzNetworkSecurityGroup @nsg
```

---

### 3. Configure Primary and Secondary Subnets

Subnet creation introduces an important distinction between PowerShell Az module cmdlet prefixes:

| Prefix | Behavior |
|--------|----------|
| `New-` | Creates a standalone resource that doesn't yet exist in Azure |
| `Add-` | Appends a configuration to an existing resource object |
| `Set-` | Pushes an updated object state from memory into Azure |

Because the VNet already exists, subnets are appended to its configuration using `Add-AzVirtualNetworkSubnetConfig` rather than `New-`. This stages the changes in memory without immediately modifying the live environment.

```powershell
# Define subnet parameters
$subnet1 = @{
    Name             = 'Primary-Subnet'
    VirtualNetwork   = $EVvnet
    AddressPrefix    = '10.0.1.0/24'
    NetworkSecurityGroup = $EVnsg
}

$subnet2 = @{
    Name             = 'Secondary-Subnet'
    VirtualNetwork   = $EVvnet
    AddressPrefix    = '10.0.2.0/24'
    NetworkSecurityGroup = $EVnsg
}

# Stage subnet configs against the VNet object in memory
$SubnetConfig1 = Add-AzVirtualNetworkSubnetConfig @subnet1
$SubnetConfig2 = Add-AzVirtualNetworkSubnetConfig @subnet2
```

---

### 4. Commit Changes to Production

The staged subnet configurations exist only in the local `$EVvnet` object at this point. The pipeline below pushes the updated state into Azure:

```powershell
$EVvnet | Set-AzVirtualNetwork
```

**Why this two-phase approach matters:** Staging changes before committing them mirrors the workflow used in tools like Cisco FMC, where a policy is authored, reviewed, and then explicitly deployed — reducing the risk of pushing a misconfiguration directly to a live environment. Make the mistake in memory, not in production.

---

### 5. Verify in the Azure Portal

Navigate to **Resource Groups → Lab-RG** and confirm:

- `Lab-VNet` is present with address space `10.0.0.0/16`
- `Lab-NSG` is listed and associated with both subnets
- Both `Primary-Subnet` and `Secondary-Subnet` appear under the VNet's subnet blade

---

### 6. Cleanup

```powershell
Remove-AzVirtualNetwork        -Name 'Lab-VNet' -ResourceGroupName 'Lab-RG' -Force
Remove-AzNetworkSecurityGroup  -Name 'Lab-NSG'  -ResourceGroupName 'Lab-RG' -Force
```

---

## Key Takeaways

**Hashtable splatting** decouples parameter definition from cmdlet invocation, making PowerShell scripts far easier to read, reuse, and maintain than long single-line commands.

**`New-` vs `Add-` vs `Set-`** is not just syntax — it reflects the underlying Azure resource model. Understanding when a resource is standalone vs. a child configuration determines which prefix to reach for.

**Staged commits give you a review gate.** The `Add-` → `Set-` pattern is the PowerShell equivalent of a Terraform `plan` before `apply` — you control exactly when changes land in production.

---

## Resources

- [Az.Network PowerShell module reference](https://learn.microsoft.com/en-us/powershell/module/az.network/)
- [Azure VNet documentation](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [Network Security Groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

---

*Lab environment: Azure Cloud Shell · PowerShell · Az module*
