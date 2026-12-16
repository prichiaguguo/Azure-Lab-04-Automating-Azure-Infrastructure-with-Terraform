# Lab 04: Automating Azure Infrastructure with Terraform

This lab replaces clicking through the Azure portal with a single text file. I describe a small network in Terraform code, let Terraform work out what has to be built, apply it, prove it exists, and then tear all of it down again with one command.

The point isn't the network itself. The point is the workflow: write the desired state, preview the change, apply it, verify it, destroy it. That loop is the foundation for everything else in infrastructure as code.

## What this builds

Four resources in East US, all inside one resource group:

| Resource | Name | Purpose |
|---|---|---|
| Resource group | `rg-lab04-tf-prince` | The container that holds everything, and the unit I delete at the end |
| Virtual network | `vnet-terraform` | The private network, address space `10.0.0.0/16` |
| Subnet | `snet-backend` | A slice of the VNet, `10.0.1.0/24` |
| Network security group | `nsg-web` | A firewall rule set. Created, but deliberately not attached to the subnet yet |

```mermaid
flowchart TB
  subgraph az["Azure subscription"]
    subgraph rg["Resource group: rg-lab04-tf-prince (East US)"]
      subgraph vnet["Virtual network: vnet-terraform (10.0.0.0/16)"]
        subnet["Subnet: snet-backend (10.0.1.0/24)"]
      end
      nsg["Network security group: nsg-web"]
    end
  end
  nsg -.->|not attached yet| subnet
```

An NSG that isn't associated with a subnet or network interface doesn't filter any traffic, so the dotted line is a reminder that this lab creates the firewall but doesn't turn it on.

## The workflow

Every Terraform project runs through the same loop. Each step in the build below maps to one box here.

```mermaid
flowchart LR
  A["main.tf<br/>desired state"] --> B["terraform init<br/>download the azurerm provider"]
  B --> C["terraform plan<br/>compare file, state and Azure"]
  C --> D{"Plan look right?"}
  D -- no --> A
  D -- yes --> E["terraform apply<br/>type yes"]
  E --> F["Azure resources created<br/>terraform.tfstate updated"]
  F --> G["terraform destroy<br/>type yes"]
  G --> H["Azure empty<br/>az group exists = false"]
```

## Prerequisites

An Azure subscription where I can create resources, and access to Azure Cloud Shell in Bash mode. Cloud Shell already has Terraform and the Azure CLI installed and is already signed in as me, which is why I used it: there was nothing to install and no credentials to configure. The trade-off is that my Cloud Shell was ephemeral, and I ran into that more than once. It's covered in the troubleshooting section below.

Everything in this lab is free to run. A resource group, VNet, subnet, and an NSG with no rules carry no charge. I still tear it down at the end, because cleaning up after myself is part of the job.

## Step 1: Create the project folder

```bash
mkdir ~/terraform-lab && cd ~/terraform-lab
```

Terraform treats a folder as one project and reads every `.tf` file in it. I keep each lab in its own folder so each lab has its own state file, and one lab can never accidentally manage another lab's resources.

## Step 2: Write the configuration

I create `main.tf` with a heredoc rather than pasting into an editor:

```bash
cat > main.tf <<'EOF'
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = "rg-lab04-tf-prince"
  location = "East US"
}

resource "azurerm_virtual_network" "vnet" {
  name                = "vnet-terraform"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = ["10.0.0.0/16"]
}

resource "azurerm_subnet" "subnet" {
  name                 = "snet-backend"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}
EOF
```

A few things in this file are worth understanding rather than just copying.

The `terraform` block pins the Azure provider to the 3.x line (`~> 3.0`). A provider is the plugin that knows how to talk to Azure's API. Pinning it means a future major release can't silently change how my code behaves.

The resources reference each other instead of repeating values. The VNet says `azurerm_resource_group.rg.name` instead of typing the group name again. That reference does two jobs: it avoids typos, and it tells Terraform that the VNet depends on the resource group. Terraform builds a dependency graph from these references and uses it to decide the order, so I never have to say "create the group first."

```mermaid
flowchart LR
  rg["resource group"] --> vnet["virtual network"]
  vnet --> subnet["subnet"]
  rg --> nsg["network security group"]
```

The quoted `'EOF'` matters. It tells the shell to treat everything up to the closing `EOF` as plain text. Without the quotes, the shell tries to interpret characters inside the file.

## Step 3: Initialize

```bash
terraform init
```

The output ended with `Terraform has been successfully initialized!`

`init` downloads the azurerm provider plugin into a hidden `.terraform` folder and writes a `.terraform.lock.hcl` file recording the exact provider version. Nothing is created in Azure yet. It only needs to be run again when the provider setup changes.

## Step 4: Plan

```bash
terraform plan
```

The output ended with:

```
Plan: 3 to add, 0 to change, 0 to destroy.
```

`plan` is read-only. Terraform compares three things: what the code says I want, what its state file says it built before, and what actually exists in Azure. It prints the difference. Values it can't know yet, such as the generated resource ID, show as `(known after apply)`. This is the safety step: I read the plan before anything changes.

My first plan sat silent for a few minutes with no output. Terraform was registering Azure resource providers in the background. I interrupted it with Ctrl+C, which is a mistake, and I explain why in the troubleshooting section.

## Step 5: Apply

```bash
terraform apply
```

I read the plan once more, then typed `yes` at the prompt. It only accepts the full word `yes`. The output ended with:

```
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
```

This is the only step that changes Azure. Terraform makes the API calls in dependency order, waits for Azure to confirm each one, and writes the results, including IDs, into `terraform.tfstate`. That state file is how Terraform remembers what it owns, and it's what makes a later `destroy` possible.

## Step 6: Verify in the portal

In the Azure portal I opened `rg-lab04-tf-prince`. The portal lists the VNet and the NSG, and the subnet lives inside the VNet.

![Resource group overview in the Azure portal](docs/images/01-portal-resources.png)

Opening `vnet-terraform`, then Subnets, shows `snet-backend` with the `10.0.1.0/24` range that I defined in code.

![The subnet inside the VNet, 10.0.1.0/24](docs/images/02-subnet.png)

Checking the portal matters because it's independent proof. Terraform saying it succeeded is one thing. Seeing the resources in Azure's own console is another.

## Step 7: Change the infrastructure incrementally

To see how Terraform handles change, I appended a fourth resource:

```bash
cat >> main.tf <<'EOF'

resource "azurerm_network_security_group" "nsg" {
  name                = "nsg-web"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}
EOF
```

Then I ran `terraform plan` again:

```
Plan: 1 to add, 0 to change, 0 to destroy.
```

This is the most important result in the lab. Terraform refreshed its view of the three existing resources, saw that they already match the code, and planned to create only the new NSG. It didn't rebuild anything. Declarative infrastructure means I describe the end state and Terraform computes the smallest set of changes to get there.

`terraform apply` and `yes` then created it:

```
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

To see everything Terraform now tracks:

```bash
terraform state list
```

![terraform state list showing four tracked resources](docs/images/03-state-list.png)

Terraform tracks the subnet as its own resource even though the portal shows it nested under the VNet. Terraform's view is more granular than the portal's.

## Step 8: Destroy

```bash
terraform destroy
```

I typed `yes`. Terraform planned `0 to add, 0 to change, 4 to destroy`, then removed the resources in reverse dependency order: the NSG and subnet first, then the VNet, and the resource group last, because a group can't be deleted while it still has things inside. It knows this from the same references that determined the build order.

![Destroy complete, 4 destroyed](docs/images/04-destroy-complete.png)

Then I confirmed from Azure's side that nothing was left:

```bash
az group exists --name rg-lab04-tf-prince
```

```
false
```

Terraform reporting success is useful. Azure confirming the group is gone is the real proof, and it's what stops a forgotten resource from billing me later.

## Troubleshooting

These are the problems I actually hit.

**`terraform plan` looked frozen, and I got `Planning failed ... context canceled` after pressing Ctrl+C.** On a first run in a subscription, the azurerm provider registers Azure resource providers (like `Microsoft.Network`) automatically, and that can take several minutes with no output. Interrupting it cancels the registration and produces the `context canceled` error. I reran the command and let it finish, and the plan came back normally. In the 3.x provider, setting `skip_provider_registration = true` in the `provider "azurerm"` block skips that step if the providers are already registered. I didn't need to use it.

**Pasting the HCL into the terminal gave `command not found` errors.** The Cloud Shell terminal is a shell, not an editor, so it tried to run every line of my Terraform code as a command. The fix was to write the file with a heredoc, as in Step 2. Pasting into the built-in editor from the Cloud Shell toolbar works too.

**Cloud Shell timed out and my `terraform-lab` folder was gone.** My Cloud Shell was running in ephemeral mode with no storage mounted, so when a session timed out, the files in it, including `terraform.tfstate`, were wiped while the Azure resources kept existing. That left Terraform with no memory of what it had built and a resource group already sitting in Azure. I deleted the leftovers directly and started clean:

```bash
az group delete --name rg-lab04-tf-prince --yes
az group exists --name rg-lab04-tf-prince
```

I waited for the second command to print `false` before rebuilding. The lasting fix is to keep state somewhere durable, either by running Terraform on a local machine or by using a remote backend, which is in the next steps below.

## Cost and cleanup

Every resource in this lab is free to create and hold, but the cleanup step is still the last step of the lab, not an optional extra. After `terraform destroy`, `az group exists` returned `false`, so nothing from this lab remains in my subscription.

## What I'd do next

The NSG exists but isn't doing anything. The natural next step is an `azurerm_subnet_network_security_group_association` resource to attach it to `snet-backend`, plus a security rule or two. After that, moving the state file to a remote backend in an Azure Storage account would fix the Cloud Shell state-loss problem for good, and pulling the hard-coded names into variables would make the same code reusable across labs.

## Repository layout

```
.
├── main.tf
├── README.md
└── docs/
    └── images/
        ├── 01-portal-resources.png
        ├── 02-subnet.png
        ├── 03-state-list.png
        └── 04-destroy-complete.png
```

`terraform.tfstate`, the `.terraform` folder, and any `.tfvars` files are deliberately not committed. State files can contain resource IDs and, in other projects, secrets.
