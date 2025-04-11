
Here's a step-by-step guide to connect an App Server in VCN-A to a Database in VCN-B using Local Peering Gateway (LPG) in Oracle Cloud Infrastructure (OCI).

🧭 Assumptions:
Both VCNs are in the same OCI region.

You have proper permissions to create and modify networking components.

VCN-A contains the App Server.

VCN-B contains the Database.

🔹 Step 1: Create Local Peering Gateways (LPGs)
In VCN-A:

Go to Networking > VCN-A > Local Peering Gateways.

Click Create Local Peering Gateway.

Name: LPG-VCN-A.

In VCN-B:

Go to Networking > VCN-B > Local Peering Gateways.

Create another LPG named LPG-VCN-B.

🔹 Step 2: Establish Peering between LPGs
Go to LPG-VCN-A, click Establish Peering.

Select:

Peering Type: Local Peering

Target LPG: LPG-VCN-B

Accept the peering request from LPG-VCN-B.

✅ Now, both VCNs are peered via LPGs.

🔹 Step 3: Update Route Tables
You must update the route tables in both VCNs to route traffic via LPGs.

In VCN-A (for App Server Subnet):
Go to VCN-A > Route Tables.

Choose the route table associated with App Server subnet.

Add Route Rule:

Destination CIDR: CIDR block of VCN-B

Target Type: Local Peering Gateway

Target: LPG-VCN-A

In VCN-B (for DB Subnet):
Go to VCN-B > Route Tables.

Choose the route table associated with DB subnet.

Add Route Rule:

Destination CIDR: CIDR block of VCN-A

Target Type: Local Peering Gateway

Target: LPG-VCN-B

🔹 Step 4: Update Security Lists or NSGs
Ensure both VCNs allow traffic from each other’s CIDR blocks.

In VCN-B (Database Subnet Security List):
Ingress Rule:

Source CIDR: VCN-A CIDR

Protocol: TCP

Port Range: e.g., 1521 (for Oracle DB)

In VCN-A (App Server Subnet Security List):
Egress Rule:

Destination CIDR: VCN-B CIDR

Protocol: TCP

Port Range: Same as DB

✅ If you're using NSGs instead of security lists, update NSG rules accordingly.

🔹 Step 5: Test the Connection
From the App Server in VCN-A, try to:

bash
Copy
Edit
telnet <DB-IP> <Port>
# OR
nc -zv <DB-IP> <Port>
If everything is configured correctly, the connection should succeed.

