# Azure Application Security Groups (ASG) — Simple Hands-on Lab

## 1. Definition and purpose

**Application Security Group (ASG):** A logical group of Azure VM network interfaces (NICs) based on application role, such as web or app. Use ASGs as the **source** or **destination** of Network Security Group (NSG) rules instead of maintaining individual IP addresses.

**Network Security Group (NSG):** Controls inbound and outbound network traffic using allow/deny rules based on source, destination, protocol, port, and priority.

**Use case:** Allow only machines in `web-asg` to connect to machines in `app-asg` on TCP **8080**, without writing the VM private IPs into the NSG rules.

| Item | ASG | NSG |
| --- | --- | --- |
| Purpose | Groups VM NICs by role | Allows or denies network traffic |
| Contains | NIC IP configurations | Inbound and outbound security rules |
| Applied to | NIC IP configuration | Subnet and/or NIC |
| Example | `web-asg`, `app-asg` | Allow `web-asg` → `app-asg` on 8080 |

## 2. Architecture

```mermaid
flowchart LR
    subgraph VNET["asg-vnet (10.0.0.0/16)"]
        subgraph SUBNET["default subnet (10.0.1.0/24) — asg-nsg"]
            WEB["web-vm / web-nic<br/>web-asg"]
            APP["app-vm / app-nic<br/>app-asg<br/>HTTP server: 8080"]
            WEB -->|"Private IP • TCP 8080<br/>Allowed only after rule"| APP
        end
    end
```

**Demo goal:** First see traffic **blocked** by an NSG deny rule, then add an ASG-based allow rule and see the same request **succeed**.

## 3. Prerequisites and lab settings

- An active Azure subscription with permissions to create VMs and networking resources.
- **Azure Cloud Shell (Bash)** or Bash with Azure CLI installed (run `az login` locally).
- Two Ubuntu VMs generate compute/disk costs; two Standard public IPs can also incur charges. **Delete the lab resource group after the demo.**
- No SSH or inbound internet port is required. Azure **VM Run Command** executes the test commands remotely. Public IPs here provide outbound access for the lab; the web-to-app test uses **private IPs only**.

| Resource | Value |
| --- | --- |
| Resource group | `rg-azure-asg-lab` |
| Region | `eastus` (change if required) |
| VNet | `asg-vnet` — `10.0.0.0/16` |
| Subnet | `default` — `10.0.1.0/24` |
| ASGs | `web-asg`, `app-asg` |
| NSG | `asg-nsg` (subnet level) |
| VMs / NICs | `web-vm` / `web-nic`; `app-vm` / `app-nic` |
| Test application | HTTP on TCP `8080` |

> Use a dedicated, empty resource group. The cleanup command deletes **everything** in that group.

### Step 1 — Set variables and verify subscription

```bash
az account show -o table
# Optional: az account set --subscription "SUBSCRIPTION_ID"

RG=rg-azure-asg-lab
LOC=eastus
SIZE=Standard_B1s

az group exists -n "$RG"
```

Proceed only if the last command outputs `false`. If it is `true`, choose another empty resource group name.

### Step 2 — Create VNet, subnet, ASGs and NSG

```bash
az group create -n "$RG" -l "$LOC" -o none

az network vnet create -g "$RG" -n asg-vnet \
  --address-prefixes 10.0.0.0/16 \
  --subnet-name default --subnet-prefixes 10.0.1.0/24 -o none

az network asg create -g "$RG" -n web-asg -o none
az network asg create -g "$RG" -n app-asg -o none
az network nsg create -g "$RG" -n asg-nsg -o none
```

### Step 3 — Block access to the app on port 8080

Azure normally allows traffic within the VNet by default. Add an explicit deny rule first so the initial test demonstrates NSG filtering.

```bash
az network nsg rule create -g "$RG" --nsg-name asg-nsg \
  -n Deny-App-8080 --priority 200 \
  --direction Inbound --access Deny --protocol Tcp \
  --source-address-prefixes '*' --source-port-ranges '*' \
  --destination-asgs app-asg --destination-port-ranges 8080 -o none

az network vnet subnet update -g "$RG" --vnet-name asg-vnet \
  -n default --network-security-group asg-nsg -o none
```

### Step 4 — Create two VMs and attach their NICs to ASGs

```bash
for role in web app; do
  az network public-ip create -g "$RG" -n "$role-pip" \
    --sku Standard --allocation-method Static -o none || break

  az network nic create -g "$RG" -n "$role-nic" \
    --vnet-name asg-vnet --subnet default \
    --public-ip-address "$role-pip" \
    --application-security-groups "$role-asg" -o none || break

  az vm create -g "$RG" -n "$role-vm" --nics "$role-nic" \
    --image Ubuntu2204 --size "$SIZE" \
    --admin-username azureuser --generate-ssh-keys -o table || break
done
```

The VM size/region must support your subscription's quota. Both VMs must exist before continuing.

**Check the resources and obtain the app's private IP:**

```bash
az vm list -g "$RG" -o table

az network nic list -g "$RG" \
  --query '[].{NIC:name,IP:ipConfigurations[0].privateIPAddress,ASG:ipConfigurations[0].applicationSecurityGroups[0].id}' -o table

APP_IP=$(az network nic show -g "$RG" -n app-nic \
  --query 'ipConfigurations[0].privateIPAddress' -o tsv)
echo "$APP_IP"
```

Confirm `web-nic` belongs to `web-asg`, `app-nic` to `app-asg`, and `APP_IP` is not empty.

### Step 5 — Start a simple web server on app-vm

```bash
az vm run-command invoke -g "$RG" -n app-vm \
  --command-id RunShellScript --scripts '
    mkdir -p /var/tmp/asg-demo
    echo "Hello from app-vm" > /var/tmp/asg-demo/index.html
    systemctl stop asg-demo.service 2>/dev/null || true
    systemd-run --unit=asg-demo --collect \
      /usr/bin/python3 -m http.server 8080 --directory /var/tmp/asg-demo
    curl -fsS --retry 5 --retry-connrefused --retry-delay 1 http://127.0.0.1:8080/
  ' --query 'value[].message' -o tsv
```

**Expected on app-vm:** `Hello from app-vm`. Fix the server if this local check fails.

### Step 6 — Test before allowing traffic (expected: blocked)

```bash
az vm run-command invoke -g "$RG" -n web-vm \
  --command-id RunShellScript \
  --scripts "curl -fsS --connect-timeout 5 --max-time 10 http://$APP_IP:8080/" \
  --query 'value[].message' -o tsv
```

**Expected:** curl connection timeout (often error **28**). A connection refusal is **not** proof of an NSG deny; check that the server works on app-vm.

### Step 7 — Allow web-asg → app-asg on TCP 8080

```bash
az network nsg rule create -g "$RG" --nsg-name asg-nsg \
  -n Allow-Web-To-App --priority 100 \
  --direction Inbound --access Allow --protocol Tcp \
  --source-asgs web-asg --source-port-ranges '*' \
  --destination-asgs app-asg --destination-port-ranges 8080 -o none
```

**Rule summary:**

| Priority | NSG rule | Source | Destination | Port | Action |
| ---: | --- | --- | --- | --- | --- |
| 100 | Allow-Web-To-App | web-asg | app-asg | TCP 8080 | Allow |
| 200 | Deny-App-8080 | Any | app-asg | TCP 8080 | Deny |
| 65000 | AllowVnetInBound (default) | VirtualNetwork | VirtualNetwork | Any | Allow if no higher rule matches |

**Remember:** A lower priority **number** is evaluated **first**, so priority `100` wins for web-to-app traffic. Other sources remain blocked on app TCP 8080 by priority `200`.

### Step 8 — Retest (expected: allowed)

```bash
az vm run-command invoke -g "$RG" -n web-vm \
  --command-id RunShellScript \
  --scripts "curl -fsS --connect-timeout 5 --max-time 10 http://$APP_IP:8080/" \
  --query 'value[].message' -o tsv
```

**Expected:** `Hello from app-vm`.

**Useful verification commands:**

```bash
az network nsg rule list -g "$RG" --nsg-name asg-nsg \
  --query 'sort_by(@, &priority)[].{Name:name,Priority:priority,Access:access}' -o table

az network nic list-effective-nsg -g "$RG" -n app-nic -o jsonc
```

If the second test fails, check **(1)** VM status, **(2)** Python server, **(3)** both ASG memberships, **(4)** NSG attached to the subnet, and **(5)** effective security rules. Allow a little time for new NSG rules to propagate.

### Step 9 — Delete lab resources

```bash
az resource list -g "$RG" -o table
# Only run if this resource group contains lab resources:
az group delete -n "$RG" --yes
az group exists -n "$RG"
```

Wait for deletion to finish. The final command should print `false`. Avoid deleting a resource group used by other projects.

## 4. Points to remember (interview / exam)

1. **ASG = logical grouping**, not a firewall.
2. **NSG = actual allow/deny rules**; ASGs can be referenced in NSG rules.
3. ASG membership is configured on **NIC IP configurations**, not directly on a VM.
4. For rules with ASGs as both **source and destination**, both groups' NICs must be in the **same VNet**.
5. NSG rules use **priority 100–4096**; the **smallest number wins** among matching rules.
6. Azure has **default NSG rules** (including `AllowVnetInBound`), so create an explicit deny for a meaningful blocked-first demo.
7. Changing ASG membership can apply existing role-based NSG rules to a new VM **without changing IP-based rules**.
8. **ASG does not open ports by itself**. Verify NSG association, server listening port, and NIC membership.
9. **Use private IP** for communication inside this VNet; public IP is not needed for this test itself.
10. **Delete temporary VMs, disks and public IPs** to avoid ongoing charges.

## 5. Real-world use cases

| Scenario | ASG rule concept |
| --- | --- |
| Web → App | Allow `web-asg` → `app-asg` on TCP 8080 |
| App → Database | Allow `app-asg` → `db-asg` on TCP 3306 (MySQL), if applicable |
| Scale-out | Add new application NICs to existing ASGs; reuse existing NSG rules |
| Role separation | Deny all other inbound connections to a protected role on its application port |

## References

- [Microsoft Learn — Application security groups](https://learn.microsoft.com/en-us/azure/virtual-network/application-security-groups)
- [Microsoft Learn — NSG and ASG design guidance](https://learn.microsoft.com/en-us/azure/networking/design-guide/network-application-security-groups)
- [Microsoft Learn — Azure CLI NSG rule commands](https://learn.microsoft.com/en-us/cli/azure/network/nsg/rule)
- [Microsoft Learn — VM Run Command](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/run-command)
