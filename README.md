# Azure Application Security Group (ASG) — Practical with Architecture

## Architecture

```text
                    Internet
                       |
                       |
                 Public IP
                       |
                       v
                +-------------+
                |   web-vm    |
                | 10.0.1.4    |
                |             |
                |  web-asg    |
                +-------------+
                       |
                       | TCP 8080
                       |
                       v
                +-------------+
                |   app-vm    |
                | 10.0.1.5    |
                |             |
                |  app-asg    |
                +-------------+

                VNet: asg-vnet
                10.0.0.0/16

                Subnet: default
                10.0.1.0/24

                NSG: asg-nsg
```

## How ASG Works

```text
VM NIC
  |
  +---- web-vm NIC ----> web-asg

VM NIC
  |
  +---- app-vm NIC ----> app-asg
```

NSG rule:

```text
Source ASG        Destination ASG       Port
------------------------------------------------
web-asg     --->  app-asg              8080
```

Meaning:

> Any VM inside `web-asg` can connect to any VM inside `app-asg` on TCP port `8080`.

---

# 1. Create Resource Group

```bash
az group create \
  -n asg-rg \
  -l eastus
```

---

# 2. Create VNet

```bash
az network vnet create \
  -g asg-rg \
  -n asg-vnet \
  --address-prefix 10.0.0.0/16 \
  --subnet-name default \
  --subnet-prefix 10.0.1.0/24
```

Architecture now:

```text
asg-vnet
10.0.0.0/16
     |
     +---- default subnet
           10.0.1.0/24
```

---

# 3. Create ASGs

```bash
az network asg create \
  -g asg-rg \
  -n web-asg \
  -l eastus
```

```bash
az network asg create \
  -g asg-rg \
  -n app-asg \
  -l eastus
```

Check:

```bash
az network asg list \
  -g asg-rg \
  -o table
```

---

# 4. Create NSG

```bash
az network nsg create \
  -g asg-rg \
  -n asg-nsg
```

---

# 5. Create Web VM

```bash
az vm create \
  -g asg-rg \
  -n web-vm \
  --image Ubuntu2204 \
  --vnet-name asg-vnet \
  --subnet default \
  --admin-username azureuser \
  --generate-ssh-keys
```

---

# 6. Create App VM

```bash
az vm create \
  -g asg-rg \
  -n app-vm \
  --image Ubuntu2204 \
  --vnet-name asg-vnet \
  --subnet default \
  --admin-username azureuser \
  --generate-ssh-keys
```

Now:

```text
asg-vnet
10.0.0.0/16
     |
     +---- default subnet 10.0.1.0/24
             |
             +---- web-vm
             |
             +---- app-vm
```

---

# 7. Get NIC Names

```bash
WEBNIC=$(az vm show \
  -g asg-rg \
  -n web-vm \
  --query "networkProfile.networkInterfaces[0].id" \
  -o tsv | awk -F/ '{print $NF}')
```

```bash
APPNIC=$(az vm show \
  -g asg-rg \
  -n app-vm \
  --query "networkProfile.networkInterfaces[0].id" \
  -o tsv | awk -F/ '{print $NF}')
```

Check:

```bash
echo $WEBNIC
echo $APPNIC
```

---

# 8. Add Web VM to Web ASG

```bash
az network nic ip-config update \
  -g asg-rg \
  --nic-name $WEBNIC \
  -n ipconfig1 \
  --application-security-groups web-asg
```

Architecture:

```text
web-vm
   |
   v
Network Interface
   |
   v
web-asg
```

---

# 9. Add App VM to App ASG

```bash
az network nic ip-config update \
  -g asg-rg \
  --nic-name $APPNIC \
  -n ipconfig1 \
  --application-security-groups app-asg
```

Architecture:

```text
app-vm
   |
   v
Network Interface
   |
   v
app-asg
```

---

# 10. Create ASG Rule

Allow:

```text
web-asg → app-asg
```

on port:

```text
8080
```

Command:

```bash
az network nsg rule create \
  -g asg-rg \
  --nsg-name asg-nsg \
  -n Allow-Web-To-App \
  --priority 100 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --source-asgs web-asg \
  --destination-asgs app-asg \
  --destination-port-ranges 8080
```

Rule diagram:

```text
+-------------+                   +-------------+
|   web-asg   |                   |   app-asg   |
|             | ----------------> |             |
|   web-vm    |     TCP 8080      |   app-vm    |
+-------------+                   +-------------+
```

---

# 11. Attach NSG to Subnet

```bash
az network vnet subnet update \
  -g asg-rg \
  --vnet-name asg-vnet \
  -n default \
  --network-security-group asg-nsg
```

Final architecture:

```text
                         Internet
                            |
                            |
                     +-------------+
                     |   web-vm    |
                     |             |
                     |  web-asg    |
                     +-------------+
                            |
                            |
                         TCP 8080
                            |
                            v
                     +-------------+
                     |   app-vm    |
                     |             |
                     |  app-asg    |
                     +-------------+

               +-------------------------+
               |       asg-vnet          |
               |       10.0.0.0/16       |
               |                         |
               | default: 10.0.1.0/24   |
               |                         |
               | NSG: asg-nsg            |
               +-------------------------+
```

---

# 12. Run Application on App VM

Get public IP:

```bash
az vm show -d \
  -g asg-rg \
  -n app-vm \
  --query publicIps \
  -o tsv
```

SSH:

```bash
ssh azureuser@<APP-PUBLIC-IP>
```

Start web server:

```bash
python3 -m http.server 8080
```

Now App VM is listening:

```text
app-vm
   |
   +---- TCP 8080
```

---

# 13. Get App Private IP

From your local terminal:

```bash
az vm show -d \
  -g asg-rg \
  -n app-vm \
  --query privateIps \
  -o tsv
```

Example:

```text
10.0.1.5
```

---

# 14. Connect to Web VM

```bash
az vm show -d \
  -g asg-rg \
  -n web-vm \
  --query publicIps \
  -o tsv
```

SSH:

```bash
ssh azureuser@<WEB-PUBLIC-IP>
```

---

# 15. Test ASG Communication

From `web-vm`:

```bash
curl http://10.0.1.5:8080
```

Expected result:

```text
Directory listing for /
```

or HTML output from the Python HTTP server.

This confirms:

```text
web-vm
   |
web-asg
   |
   | NSG Allow TCP 8080
   |
app-asg
   |
app-vm
```

---

# Simple Concept Diagram

```text
VM
 |
NIC
 |
ASG
 |
NSG Rule
 |
ASG
 |
NIC
 |
VM
```

Example:

```text
web-vm
   |
 web NIC
   |
web-asg
   |
   | Allow TCP 8080
   |
app-asg
   |
 app NIC
   |
app-vm
```

## Remember

```text
ASG = Logical grouping of VMs/NICs

NSG = Traffic filtering rules
```

So:

```text
web-asg → app-asg : TCP 8080
```

is much easier to manage than:

```text
10.0.1.4 → 10.0.1.5 : TCP 8080
```

because if you later add:

```text
web-vm2
web-vm3
```

you only add their NICs to `web-asg`; the same NSG rule continues to work.
