# Azure Virtual Network Creation with PowerShell

Learn how to build an Azure Virtual Network from scratch using PowerShell in Azure Cloud Shell — no portal clicking required.

## What We're Building

- A Virtual Network with a /16 address space (`10.0.0.0/16`) — big enough to carve into multiple subnets as this environment grows
- A Network Security Group (NSG) to control inbound/outbound traffic at the subnet level
- A primary and a secondary subnet, both associated with the same NSG, so both share the same traffic rules

## Before You Start

- An active Azure subscription
- Azure Cloud Shell open in PowerShell mode
- A resource group to deploy into (this lab uses `azure-labs` — create one first if it doesn't exist, since every resource below needs a resource group and region to land in)

> **First time using Cloud Shell?** When it opens, click **Advanced Settings** and create a new storage account and file share. Azure needs this to persist your session — without it, Cloud Shell can't save files or command history between sessions.
<img width="795" height="265" alt="Screenshot 2026-07-01 at 18 11 47" src="https://github.com/user-attachments/assets/aaea3e73-f9f2-45ce-acc1-c8e805ee9f0d" />

## Step 1 — Create the Virtual Network

We use a hashtable to group all the settings together before running the command. Think of it as filling out a form first, then hitting submit.

<img width="344" height="118" alt="Screenshot 2026-07-09 at 20 18 31" src="https://github.com/user-attachments/assets/cce51e26-db76-40aa-8d25-eec1f383ecca" />

Create the VNet and save it to a variable for later. We save the result in `$vnet1` because we'll need to reference it when adding subnets.

<img width="494" height="39" alt="Screenshot 2026-07-09 at 20 23 14" src="https://github.com/user-attachments/assets/852062e4-f765-4a3f-a0f6-20fd97335d89" />

## Step 2 — Create the Network Security Group

Same approach — define the settings first, then create it.

An NSG is Azure's basic firewall: a set of allow/deny rules evaluated by priority, applied either to a subnet or directly to a network interface. At this stage the NSG only has Azure's default rules (allow traffic within the VNet, allow load balancer traffic, deny everything else inbound from the internet) — no custom rules have been added yet. That's a natural next step once this base network exists.

!<img width="341" height="113" alt="Screenshot 2026-07-09 at 20 25 24" src="https://github.com/user-attachments/assets/ce951ad5-ab95-4d7d-af30-534ccdcbd792" />

!<img width="532" height="35" alt="Screenshot 2026-07-09 at 20 26 42" src="https://github.com/user-attachments/assets/4893f6ef-49dc-4452-b291-f53cdb85bbe4" />

## Step 3 — Add the Subnets

Here's something that tripped me up at first — why do we use `Add-` instead of `New-`?

| Command prefix | When to use it |
|----------------|----------------|
| `New-` | Creating something that doesn't exist yet |
| `Add-` | Adding something onto a resource that already exists |
| `Set-` | Saving your changes to Azure |

The VNet already exists, so we're *adding* subnets onto it — not creating them from scratch.

Define the two subnets. Each one gets carved out of the VNet's /16 space — splitting the address range so each subnet has its own dedicated block of IPs while still living inside the same virtual network and sharing the same NSG.

!<img width="308" height="133" alt="Screenshot 2026-07-09 at 20 27 44" src="https://github.com/user-attachments/assets/fc38961d-ff5f-487f-9cd0-fd563f0c8561" />

!<img width="312" height="138" alt="Screenshot 2026-07-09 at 20 28 49" src="https://github.com/user-attachments/assets/8a8c0327-392e-43f9-989a-b0b85cb67457" />

Stage the subnet configs (not live yet). At this point both subnets exist only inside the `$vnet1` PowerShell object on your local session — nothing has changed in Azure.

<img width="713" height="61" alt="Screenshot 2026-07-09 at 20 30 59" src="https://github.com/user-attachments/assets/6d1334f2-091a-437d-bae9-ee25173979a6" />


## Step 4 — Push the Changes to Azure

At this point the subnets only exist in memory. This command saves everything to Azure:

<img width="921" height="134" alt="Screenshot 2026-07-09 at 20 31 45" src="https://github.com/user-attachments/assets/62cee6de-2a16-462b-a1d6-d561e23118c2" />

This two-step process — stage first, save second — is intentional. It gives you a chance to review before anything goes live. Same idea as Terraform's `plan` before `apply`, or Cisco FMC where you save a policy before you deploy it.

## Step 5 — Verify in the Portal

Reproducing the same result through the CLI is good, but confirming it visually in the portal closes the loop and builds trust that the automation actually did what you expected.

Go to **Resource Groups → azure-labs** and confirm:

- `vnet-1` shows address space `10.0.0.0/16`
- `nsg-1` is associated with both subnets
- Both subnets appear under the VNet, each with its own address range carved from the /16

<img width="1172" height="331" alt="Screenshot 2026-07-09 at 20 33 27" src="https://github.com/user-attachments/assets/91e7a128-3797-4798-b093-56c485e7ab13" />

## Cleanup

Removing the resource group deletes everything created in this lab in one shot — the VNet, NSG, and both subnets all live inside it, so there's nothing left over to accumulate cost or clutter the subscription.

<img width="649" height="332" alt="Screenshot 2026-07-09 at 20 34 50" src="https://github.com/user-attachments/assets/75857f6f-630d-40f5-ba8c-f3817e380bc6" />


## What I Learned

- **Hashtable splatting** keeps PowerShell commands clean and easy to read
- **`New-` vs `Add-` vs `Set-`** each serve a different purpose depending on whether the resource exists yet
- Staging changes before saving them gives you more control — make the mistake in memory, not in production


## Resources

- [Az.Network PowerShell reference](https://learn.microsoft.com/en-us/powershell/module/az.network/)
- [Azure Virtual Network docs](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [Network Security Groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)



*Tools used: Azure Cloud Shell · PowerShell · Az module*
