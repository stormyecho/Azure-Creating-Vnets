# Azure Virtual Network Setup with PowerShell

Learn how to build an Azure Virtual Network from scratch using PowerShell in Azure Cloud Shell — no portal clicking required.

---

## 📹 Video Walkthrough

▶️ [Watch on Loom](https://your-loom-link-here.com)

> Replace the link above with your actual Loom URL after recording.

---

## Architecture

> *(Paste the architecture diagram image here — export it as a PNG and drag it into your GitHub repo, then reference it like this:)*

```
![Azure VNet Architecture](./diagram.png)
```

```
Azure Subscription
└── Resource Group (East US)
    ├── Virtual Network — 10.0.0.0/16
    │   ├── Primary Subnet   — 10.0.1.0/24  ← NSG attached
    │   └── Secondary Subnet — 10.0.2.0/24  ← NSG attached
    └── Network Security Group
```

---

## What We're Building

- A Virtual Network with a /16 address space
- A Network Security Group (NSG)
- A primary and a secondary subnet, both protected by the NSG

---

## Before You Start

- An active Azure subscription
- Azure Cloud Shell open in PowerShell mode

> **First time using Cloud Shell?** When it opens, click **Advanced Settings** and create a new storage account and file share. Azure needs this to save your session.

---

## Step 1 — Create the Virtual Network

We use a hashtable to group all the settings together before running the command. Think of it as filling out a form first, then hitting submit.

```powershell
# Set the VNet settings
$vnet = @{
    Name              = 'Lab-VNet'
    ResourceGroupName = 'Lab-RG'
    Location          = 'EastUS'
    AddressPrefix     = '10.0.0.0/16'
}

# Create the VNet and save it to a variable for later
$EVvnet = New-AzVirtualNetwork @vnet
```

We save the result in `$EVvnet` because we'll need to reference it when adding subnets.

---

## Step 2 — Create the Network Security Group

Same approach — define the settings first, then create it.

```powershell
# Set the NSG settings
$nsg = @{
    Name              = 'Lab-NSG'
    ResourceGroupName = 'Lab-RG'
    Location          = 'EastUS'
}

# Create the NSG
$EVnsg = New-AzNetworkSecurityGroup @nsg
```

---

## Step 3 — Add the Subnets

Here's something that tripped me up at first — why do we use `Add-` instead of `New-`?

| Command prefix | When to use it |
|----------------|----------------|
| `New-` | Creating something that doesn't exist yet |
| `Add-` | Adding something onto a resource that already exists |
| `Set-` | Saving your changes to Azure |

The VNet already exists, so we're *adding* subnets onto it — not creating them from scratch.

```powershell
# Define the two subnets
$subnet1 = @{
    Name                 = 'Primary-Subnet'
    VirtualNetwork       = $EVvnet
    AddressPrefix        = '10.0.1.0/24'
    NetworkSecurityGroup = $EVnsg
}

$subnet2 = @{
    Name                 = 'Secondary-Subnet'
    VirtualNetwork       = $EVvnet
    AddressPrefix        = '10.0.2.0/24'
    NetworkSecurityGroup = $EVnsg
}

# Stage the subnet configs (not live yet)
$SubnetConfig1 = Add-AzVirtualNetworkSubnetConfig @subnet1
$SubnetConfig2 = Add-AzVirtualNetworkSubnetConfig @subnet2
```

---

## Step 4 — Push the Changes to Azure

At this point the subnets only exist in memory. This command saves everything to Azure:

```powershell
$EVvnet | Set-AzVirtualNetwork
```

This two-step process — stage first, save second — is intentional. It gives you a chance to review before anything goes live. Same idea as Terraform's `plan` before `apply`, or Cisco FMC where you save a policy before you deploy it.

---

## Step 5 — Verify in the Portal

Go to **Resource Groups → Lab-RG** and confirm:

- `Lab-VNet` shows address space `10.0.0.0/16`
- `Lab-NSG` is associated with both subnets
- Both subnets appear under the VNet

---

## Cleanup

```powershell
Remove-AzVirtualNetwork       -Name 'Lab-VNet' -ResourceGroupName 'Lab-RG' -Force
Remove-AzNetworkSecurityGroup -Name 'Lab-NSG'  -ResourceGroupName 'Lab-RG' -Force
```

---

## What I Learned

- **Hashtable splatting** keeps PowerShell commands clean and easy to read
- **`New-` vs `Add-` vs `Set-`** each serve a different purpose depending on whether the resource exists yet
- Staging changes before saving them gives you more control — make the mistake in memory, not in production

---

## Resources

- [Az.Network PowerShell reference](https://learn.microsoft.com/en-us/powershell/module/az.network/)
- [Azure Virtual Network docs](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [Network Security Groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

---

*Tools used: Azure Cloud Shell · PowerShell · Az module*
