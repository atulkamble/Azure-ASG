# Azure Application Security Group (ASG)

**Definition:** An ASG logically groups network interface IP configurations by application role.

**Purpose:** Use group names instead of individual IP addresses in NSG rules.

- ASG: Groups VM network interfaces.
- NSG: Allows or denies network traffic.

## Architecture

Both VMs are in the same subnet. The NSG is attached to the subnet, and each VM's NIC belongs to its own ASG.

```mermaid
flowchart TD
  subgraph VNET["demo-vnet (10.0.0.0/16)"]
    subgraph SUB["demo-subnet (10.0.1.0/24)"]
      WEB["web-vm — web-asg"]
      APP["app-vm — app-asg"]
      WEB -->|"HTTP: port 8080"| APP
    end
  end
  NSG["demo-nsg"] -.->|"Protects subnet"| SUB
```

## Traffic flow

**Before adding the allow rule:**

```mermaid
flowchart LR
  W[web-vm] -->|"TCP 8080"| D["Denied: priority 200"]
  D -.-> A[app-vm]
```

**After adding the allow rule:**

```mermaid
flowchart LR
  W[web-vm] -->|"TCP 8080"| P["Allowed: priority 100"]
  P --> A[app-vm]
```

The rule boxes represent NSG decisions, not separate network devices.

## Resource names

| Resource | Name |
| --- | --- |
| Resource group | asg-rg |
| Virtual network | demo-vnet |
| Subnet | demo-subnet |
| Network security group | demo-nsg |
| Application security groups | web-asg, app-asg |
| Virtual machines | web-vm, app-vm |
| Network interfaces | web-nic, app-nic |
| Public IPs | web-ip, app-ip |

## Step 1: Create resource group and network

Use an active Azure subscription with permission to create networking resources and VMs. Open Azure Cloud Shell (**Bash**). Run commands in order in the same shell. Stop if a command fails.

```bash
az account show -o table
RG=asg-rg
az group exists -n $RG
```

Continue only if the group does not exist (`false`). Otherwise choose a new name.

```bash
az group create -n $RG -l eastus

az network vnet create -g $RG -n demo-vnet \
  --address-prefixes 10.0.0.0/16 \
  --subnet-name demo-subnet --subnet-prefixes 10.0.1.0/24
```

## Step 2: Create ASGs and NSG

```bash
az network asg create -g $RG -n web-asg
az network asg create -g $RG -n app-asg
az network nsg create -g $RG -n demo-nsg

az network vnet subnet update -g $RG \
  --vnet-name demo-vnet -n demo-subnet \
  --network-security-group demo-nsg
```

## Step 3: Create two virtual machines

Create public IPs for outbound connectivity (no public inbound access is needed). The HTTP test uses only private IPs.

```bash
az network public-ip create -g $RG -n web-ip --sku Standard --allocation-method Static
az network public-ip create -g $RG -n app-ip --sku Standard --allocation-method Static
```

Create NICs and assign them to ASGs.

```bash
az network nic create -g $RG -n web-nic \
  --vnet-name demo-vnet --subnet demo-subnet \
  --public-ip-address web-ip \
  --application-security-groups web-asg

az network nic create -g $RG -n app-nic \
  --vnet-name demo-vnet --subnet demo-subnet \
  --public-ip-address app-ip \
  --application-security-groups app-asg
```

Create Ubuntu VMs.

```bash
az vm create -g $RG -n web-vm --nics web-nic \
  --image Ubuntu2204 --size Standard_B1s \
  --admin-username azureuser --generate-ssh-keys

az vm create -g $RG -n app-vm --nics app-nic \
  --image Ubuntu2204 --size Standard_B1s \
  --admin-username azureuser --generate-ssh-keys
```

If the VM size is unavailable, choose another supported x64 size.

## Step 4: Start and verify application on app-vm

In Azure Portal, open **app-vm → Run command → RunShellScript** and run:

```bash
mkdir -p /var/tmp/asg-demo
echo "Hello from app-vm" > /var/tmp/asg-demo/index.html
sudo systemctl stop asg-demo.service 2>/dev/null || true
sudo systemd-run --unit=asg-demo --collect /usr/bin/python3 -m http.server 8080 --directory /var/tmp/asg-demo
```

Verify using Run Command:

```bash
sudo ss -lntp | grep ':8080'
curl --retry 5 --retry-connrefused http://127.0.0.1:8080
```

Expected: `Hello from app-vm`.

## Step 5: Get private IP and block traffic

In Cloud Shell, get the private IP of app-vm:

```bash
az network nic show -g $RG -n app-nic \
  --query 'ipConfigurations[0].privateIPAddress' -o tsv
```

Create the deny rule:

```bash
az network nsg rule create -g $RG --nsg-name demo-nsg \
  -n Deny-App --priority 200 --direction Inbound \
  --access Deny --protocol Tcp \
  --source-address-prefixes '*' --source-port-ranges '*' \
  --destination-asgs app-asg --destination-port-ranges 8080
```

## Step 6: Test blocked traffic

Open **web-vm → Run command → RunShellScript**. Replace APP_PRIVATE_IP with the actual private IP in the commands below.

```bash
curl -v --connect-timeout 5 --max-time 10 http://APP_PRIVATE_IP:8080
nc -vz -w 5 APP_PRIVATE_IP 8080
ping -c 4 APP_PRIVATE_IP
```

Expected: curl and nc time out. Ping may succeed because the rule blocks only TCP 8080. If curl succeeds, wait for NSG propagation and retry. If it reports connection refused, verify the server in Step 4.

## Step 7: Allow web-asg to app-asg

In Cloud Shell:

```bash
az network nsg rule create -g $RG --nsg-name demo-nsg \
  -n Allow-Web-App --priority 100 --direction Inbound \
  --access Allow --protocol Tcp \
  --source-asgs web-asg --source-port-ranges '*' \
  --destination-asgs app-asg --destination-port-ranges 8080
```

| Priority | Source | Destination | Port | Action |
| --- | --- | --- | --- | --- |
| 100 | web-asg | app-asg | TCP 8080 | Allow |
| 200 | Any | app-asg | TCP 8080 | Deny |

## Step 8: Retest allowed traffic

On **web-vm**, repeat the commands from Step 6 using the same private IP:

```bash
curl -v --connect-timeout 5 --max-time 10 http://APP_PRIVATE_IP:8080
nc -vz -w 5 APP_PRIVATE_IP 8080
ping -c 4 APP_PRIVATE_IP
```

Expected: curl returns `Hello from app-vm` and nc connects successfully.

| Test | Before allow | After allow |
| --- | --- | --- |
| curl | Timeout | Hello from app-vm |
| nc | Timeout | Connected |
| ping | May succeed | May succeed |

If nc is unavailable, install it on web-vm using Run Command: `sudo apt-get update && sudo apt-get install -y netcat-openbsd`. The curl test alone is sufficient for the basic lab.

## Step 9: Verify NSG and monitor traffic

In Cloud Shell:

```bash
az network nsg rule list -g $RG --nsg-name demo-nsg -o table
az network nic list-effective-nsg -g $RG -n app-nic -o jsonc
```

Optional packet capture: on **app-vm**, run the following using Run Command, then run curl from **web-vm** while capture is active.

```bash
sudo timeout 60 tcpdump -nn -i any tcp port 8080
```

If tcpdump is unavailable, install it on app-vm first: `sudo apt-get update && sudo apt-get install -y tcpdump`.

Allowed traffic shows TCP packets. To compare blocked traffic, capture during Step 6 as well; denied test packets do not reach app-vm.

If the allowed test fails, check the application listening port, both NIC ASG memberships, subnet NSG association and rule propagation.

## Step 10: Cleanup

```bash
az resource list -g $RG -o table
az group delete -n $RG
az group exists -n $RG
```

Confirm deletion only if the group contains lab resources. The final command should return `false` after deletion completes. VMs, disks and public IPs may incur charges.

## Points to remember

- ASG groups NIC IP configurations, not IP addresses manually.
- NSG filters traffic; ASG alone does not allow or deny traffic.
- Lower NSG priority number wins (100 before 200).
- Azure allows VNet traffic by default; the custom deny overrides it for app port 8080.
- Source and destination ASGs must use the same VNet when both are referenced in a rule.
- Use private IPs for internal communication.
- Use case: Web → App → Database security using application roles.

[Microsoft Learn — Application security groups](https://learn.microsoft.com/en-us/azure/virtual-network/application-security-groups)
