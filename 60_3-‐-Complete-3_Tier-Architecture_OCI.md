# 3-Tier Architecture: Load Balancer (Web Tier) → App VM (App Tier) → Oracle Autonomous DB (DB Tier)

> 🎯 **Goal**: Build a **3-Tier Application Architecture** on OCI with:
>
> - Web Subnet (Load Balancer, Public)  
> - App Subnet (App VM, Private with NAT)  
> - DB Subnet (Autonomous DB, Private/Public with restricted ingress)  
> - Secure NSG/Security Lists, proper route tables, Bastion, and validation.

---

## ✅ Prerequisites

- OCI tenancy with privileges to create **VCNs**, **Subnets**, **Gateways**, **Load Balancers**, **Compute**, **ADB**.  
- Wallet already downloaded from ADB or provision ADB in this lab.  
- SSH key pair to access VMs through Bastion.  
- ADB TNS alias (e.g., `testdb_high`) and wallet path `/var/www/html/Wallet_testdb`.  
- Flask app + `oracledb` installed as per the [2-Tier lab](59_1-2-Tier-Architecture-…).

> **Naming used in this lab**
>
> - VCN: `Spoke_VCN` (CIDR: `10.1.0.0/16`)  
> - Web Subnet: `10.1.1.0/24`  
> - App Subnet: `10.1.2.0/24`  
> - DB Subnet: `10.1.3.0/24`  
> - Flask Port: `5000`

---

## 🧭 Architecture Diagram

**Tier 1 – Web** → **Tier 2 – App** → **Tier 3 – DB (ADB)**

- Web subnet contains **public Load Balancer** & Bastion  
- App subnet hosts **private App VM**  
- DB subnet hosts **Autonomous DB (Private Endpoint)**  
- Secure NSGs per tier  
- Tiered routing: IGW → Web | NAT → App | Isolated DB

![3_Tier_Architecture_Diagram](images/oci-3tier/00-architecture-diagram.png)

---

## 1️⃣ Create Compartment

☰ → **Identity & Security** → **Compartments** → **Create Compartment**  
- Name: `comp-3tier`  
- Description: For 3-tier lab  
- Parent: root

✅ **Expected Result**: Compartment `comp-3tier` created.

---

## 2️⃣ Create VCN and Subnets

☰ → **Networking** → **Virtual Cloud Networks** → **Start VCN Wizard**

- Choose **VCN with Internet Connectivity**  
- VCN Name: `Spoke_VCN`  
- CIDR: `10.1.0.0/16`  
- Compartment: `comp-3tier`

Subnets:

| Subnet        | CIDR          | Type    | Purpose        |
|---------------|---------------|---------|---------------|
| Web Subnet    | 10.1.1.0/24   | Public  | Load Balancer + Bastion |
| App Subnet    | 10.1.2.0/24   | Private | Application Server |
| DB Subnet     | 10.1.3.0/24   | Private | Autonomous DB |

✅ **Expected Result**: VCN with 3 subnets created.

---

## 3️⃣ Create Gateways (IGW + NAT)

### Internet Gateway
☰ → **Networking** → **VCN** → `Spoke_VCN` → **Internet Gateways** → **Create**

- Name: `igw-3tier`  
- Attach to Default Route Table → Add `0.0.0.0/0` via IGW

### NAT Gateway
☰ → **Networking** → **NAT Gateways** → **Create NAT Gateway**  
- Name: `nat-3tier`  
- Attach to VCN

✅ **Expected Result**: IGW routes for Web, NAT for App outbound, DB isolated.

---

## 4️⃣ Route Tables

Create separate route tables for App subnet:

- ☰ → **VCN** → **Route Tables** → **Create Route Table**
  - Name: `rt-app`
  - Add rule:
    - Destination: `0.0.0.0/0`
    - Target: NAT Gateway
- Associate `rt-app` with **App Subnet**

DB Subnet can keep default (no outbound).

✅ **Expected Result**: Proper routing between subnets and Internet.

---

## 5️⃣ NSGs / Security Lists

Use NSGs for clarity:

- Create `nsg-web`, `nsg-app`, `nsg-db`

### NSG Rules

**nsg-web**
- Ingress 80/443 from `0.0.0.0/0` (for LB)
- Ingress 22 (for Bastion admin IPs)
- Egress: Allow all

**nsg-app**
- Ingress from Web subnet CIDR (`10.1.1.0/24`) on port 5000 (Flask)  
- Egress: Allow DB subnet and NAT

**nsg-db**
- Ingress from App subnet (`10.1.2.0/24`) on TCP 1522 (ADB)  
- Egress: Internal only

Associate each NSG with corresponding subnet.

✅ **Expected Result**: Layered security per tier.

---

## 6️⃣ Bastion Host (Web Subnet)

☰ → **Bastion** → **Create Bastion**

- Name: `bastion-3tier`  
- Subnet: Web Subnet (public)  
- Allow your IP CIDR  
- Add SSH public key

✅ Bastion ready for SSH into App VM and DB subnet resources.

---

## 7️⃣ App VM (App Subnet)

☰ → **Compute** → **Instances** → **Create**

- Name: `vm-app`
- Subnet: App Subnet
- NSG: `nsg-app`
- Public IP: **No**
- Shape: `VM.Standard.E2.1.Micro`
- Image: Oracle Linux / Ubuntu
- SSH key

Once created:
- Use Bastion session to SSH into App VM
- Install Python, Flask, oracledb (same as 2-tier lab)
- Place Wallet at `/var/www/html/Wallet_testdb`
- Deploy `app.py` and `db_connection.py`

✅ **Expected Result**: App tier can reach DB privately.

---

## 8️⃣ Autonomous DB (DB Subnet)

If already created in 2-tier lab, reuse. Else:

☰ → **Autonomous Transaction Processing / Autonomous Data Warehouse** → **Create**  
- VCN: `Spoke_VCN`  
- Subnet: DB Subnet  
- Choose **Private Endpoint** if possible  
- Download Wallet after creation

In **DB NSG**, ensure port 1522 ingress from App Subnet.

✅ ADB reachable privately from App VM.

---

## 9️⃣ Load Balancer (Web Tier)

☰ → **Networking** → **Load Balancers** → **Create Load Balancer**

- Name: `lb-3tier`
- Public
- Subnet: Web Subnet
- Shape: Flexible
- Backend: App VM (private IP, port 5000)
- Listener: HTTP : 80 → backend set (App VM)

✅ LB routes external traffic → App tier.

---

## 🔟 Validation

1. From browser → LB Public IP → should load Flask form.  
2. Insert data → App writes to ADB.  
3. Use `/view` to see inserted rows.  
4. Check NSG logs if blocked.

![3_Tier_app script run](images/oci-3tier/10-app-run.png)
![3_Tier_data_insert](images/oci-3tier/11-data-insert.png)
![3_Tier_lb_success](images/oci-3tier/12-lb-success.png)

✅ **Expected Results**:
- Internet → LB → App works  
- App → DB works (port 1522)  
- DB isolated from Internet

---

## 🧹 Cleanup

1. Delete Load Balancer  
2. Terminate App VM  
3. Delete Bastion  
4. Delete NAT, IGW, Route Tables, NSGs  
5. Delete VCN  
6. Delete Compartment (if created)

---

## 🧰 Troubleshooting

- **LB 502/Timeout** → NSG missing port 5000 ingress, or backend health failed  
- **ADB unreachable** → Check NSG App→DB, wallet path, TNS alias  
- **Bastion SSH fails** → IP allowlist or subnet misconfiguration  
- **App crash** → Check Flask logs, Python dependencies

---

## ✅ Summary

You created a **3-Tier architecture** on OCI:

- Web Tier (Public LB + Bastion)  
- App Tier (Private VM, NAT outbound)  
- DB Tier (Autonomous DB, private endpoint)  
- Proper NSGs, route tables, gateways, and app deployment

The **Flask app** serves from App Tier, receives traffic through the **Load Balancer**, and writes to **ADB** over secure private networking.

