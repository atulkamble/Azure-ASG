# Azure Application Security Groups lab

Prove that an NSG rule lets **web-vm** reach **app-vm** on TCP 8080. First observe a timeout, then add one allow rule and repeat the same request.

```mermaid
flowchart TD
  subgraph VNet["asg-vnet · 10.0.0.0/16"]
    subgraph Subnet["default · 10.0.1.0/24 · asg-nsg"]
      W["web-vm · web-nic · web-asg"] -->|HTTP over private IP · TCP 8080| A["app-vm · app-nic · app-asg"]
    end
  end
```

An **application security group (ASG)** groups NIC IP configurations by role. A **network security group (NSG)** filters traffic. Both ASGs in this rule belong to the same VNet. Adding another web NIC to `web-asg` gives it the same access without changing the rule.

## 1. Prepare Azure CLI

Use **Azure Cloud Shell in Bash** or a local Bash terminal with a current Azure CLI. Run `az login` locally first. Keep the same shell throughout and stop if a command fails. You need permission to create resources and invoke VM Run Command.

**Cost** — Two VMs, disks and two Standard public IPv4 addresses incur charges. The addresses provide explicit outbound connectivity for Run Command. No Internet inbound rule or SSH session is needed. All test traffic uses the private address.

```bash
az account show --query '{Subscription:name,ID:id}' -o table
# If necessary, select the intended subscription before continuing
# az account set --subscription "YOUR-SUBSCRIPTION-ID"

RG="asg-rg-$RANDOM-$RANDOM"
LOCATION=eastus
SIZE=Standard_B1s
echo "$RG"
az group exists -n "$RG"
```

Continue only if the result is **false**. If the group exists, choose another name. Save the group name for cleanup.

## 2. Create the network and security groups

```bash
az group create -n "$RG" -l "$LOCATION" -o none
az network vnet create -g "$RG" -n asg-vnet \
  --address-prefixes 10.0.0.0/16 \
  --subnet-name default --subnet-prefixes 10.0.1.0/24 -o none

az network asg create -g "$RG" -n web-asg -o none
az network asg create -g "$RG" -n app-asg -o none
az network nsg create -g "$RG" -n asg-nsg -o none

az network nsg rule create -g "$RG" --nsg-name asg-nsg \
  -n Deny-Other-App-8080 --priority 200 \
  --direction Inbound --access Deny --protocol Tcp \
  --source-address-prefixes '*' --source-port-ranges '*' \
  --destination-asgs app-asg --destination-port-ranges 8080 -o none

az network vnet subnet update -g "$RG" --vnet-name asg-vnet \
  -n default --network-security-group asg-nsg -o none
```

Azure evaluates lower priority numbers first. The custom deny overrides the default VNet allow for this destination and port. Other ports retain their default behavior.

| Inbound rule | Priority | Source | Destination | Result |
|---|---:|---|---|---|
| Allow-Web-To-App (added in step 6) | 100 | web-asg | app-asg TCP 8080 | Allow |
| Deny-Other-App-8080 | 200 | Any | app-asg TCP 8080 | Deny |
| AllowVnetInBound (default) | 65000 | VirtualNetwork | VirtualNetwork, any port | Allow if unmatched above |

## 3. Create NICs with ASG membership and attach them to VMs

Creating the NICs explicitly avoids guessing the IP configuration names. Both NICs use the subnet NSG.

```bash
for role in web app; do
  az network public-ip create -g "$RG" -n "$role-pip" \
    --sku Standard --allocation-method Static -o none &&
  az network nic create -g "$RG" -n "$role-nic" \
    --vnet-name asg-vnet --subnet default \
    --public-ip-address "$role-pip" \
    --application-security-groups "$role-asg" -o none &&
  az vm create -g "$RG" -n "$role-vm" --nics "$role-nic" \
    --image Ubuntu2204 --size "$SIZE" \
    --admin-username azureuser --generate-ssh-keys -o table || break
done
```

Check that both VMs were created. If the size is unavailable, choose a supported x64 VM size in your region.

```bash
az vm list -g "$RG" -o table
az network nic list -g "$RG" \
  --query '[].{NIC:name,IP:ipConfigurations[0].privateIPAddress,ASG:ipConfigurations[0].applicationSecurityGroups[0].id}' -o yaml

APP_IP=$(az network nic show -g "$RG" -n app-nic \
  --query 'ipConfigurations[0].privateIPAddress' -o tsv)
echo "App private IP = $APP_IP"
```

Verify that the IDs end in `web-asg` and `app-asg` respectively and that the app IP is in `10.0.1.0/24`.

## 4. Start a test server on app-vm

Run Command executes the script inside the VM. A transient systemd service keeps Python running after the command returns. It serves only the lab directory and stops on reboot.

```bash
az vm run-command invoke -g "$RG" -n app-vm \
  --command-id RunShellScript --scripts '
    set -e
    mkdir -p /var/tmp/asg-demo
    echo "Hello from app-vm" > /var/tmp/asg-demo/index.html
    systemctl stop asg-demo.service 2>/dev/null || true
    systemd-run --unit=asg-demo --collect \
      /usr/bin/python3 -m http.server 8080 --directory /var/tmp/asg-demo
    curl -fsS --retry 5 --retry-connrefused --retry-delay 1 http://127.0.0.1:8080/
  ' --query 'value[].message' -o tsv
```

Confirm **Hello from app-vm** before testing the network. A failed local check means the server needs attention.

## 5. Verify that the connection is blocked

Define this function in your Bash session. Each call starts a fresh request from web-vm.

```bash
test_web_to_app() {
  az vm run-command invoke -g "$RG" -n web-vm \
    --command-id RunShellScript \
    --scripts "curl -fsS --connect-timeout 5 --max-time 10 http://${APP_IP:?Missing app IP}:8080/" \
    --query 'value[].message' -o tsv
}

test_web_to_app
```

Expect **curl error 28 (timeout)** in the guest output. An Azure command failure or connection refusal does not demonstrate filtering. If the page loads, check the subnet NSG association and app NIC membership before continuing.

## 6. Allow web-asg and repeat the test

```bash
az network nsg rule create -g "$RG" --nsg-name asg-nsg \
  -n Allow-Web-To-App --priority 100 \
  --direction Inbound --access Allow --protocol Tcp \
  --source-asgs web-asg --source-port-ranges '*' \
  --destination-asgs app-asg --destination-port-ranges 8080 -o none

az network nsg rule list -g "$RG" --nsg-name asg-nsg \
  --query 'sort_by(@, &priority)[].{Rule:name,Priority:priority,Action:access}' -o table

test_web_to_app
```

Expect **Hello from app-vm**. If the request still times out, allow time for rule propagation and run `test_web_to_app` again. Check both ASG memberships in step 3 and inspect the effective rules below.

```bash
az network nic list-effective-nsg -g "$RG" -n app-nic -o jsonc
```

If Run Command itself fails, check VM agent readiness, outbound HTTPS connectivity and your permissions.

## 7. Clean up

Review the list first. Confirm deletion only if every resource in this group belongs to the lab.

```bash
az resource list -g "$RG" -o table
az group delete -n "$RG"
az group exists -n "$RG"
```

The final command should return `false`.

## Microsoft Learn

- [Network interfaces](https://learn.microsoft.com/en-us/cli/azure/network/nic?view=azure-cli-latest)
- [NSG rules](https://learn.microsoft.com/en-us/cli/azure/network/nsg/rule?view=azure-cli-latest)
- [Virtual networks](https://learn.microsoft.com/en-us/cli/azure/network/vnet?view=azure-cli-latest)
- [Virtual machines](https://learn.microsoft.com/en-us/cli/azure/vm?view=azure-cli-latest)
- [VM Run Command](https://learn.microsoft.com/en-us/cli/azure/vm/run-command?view=azure-cli-latest)
- [Default NSG rules and priorities](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
