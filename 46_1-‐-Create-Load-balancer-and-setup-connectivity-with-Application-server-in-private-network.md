# Lab 46 — Create Load Balancer and Setup Connectivity with Application Server in Private Network

## Objective
Create an **OCI Load Balancer** that fronts **application servers in a private subnet**, following best practices for **subnet design, routing, gateways, NSGs**, and **health checks**. Validate end-to-end connectivity from the internet (or private network) to the app servers.

> This lab assumes you already have a VCN and spoke VCN. If not, create them first. The steps below focus on the **Web Layer** using Load Balancer + private app servers.

---

## Reference Architecture
![3_Tier_Architecture](https://github.com/user-attachments/assets/7ed8ab51-177c-49a8-b1b0-820495bf67c8)

---

## Step 1 — Configure the Web Layer in the Spoke VCN
Since the spoke contains the Application Server, we front it with a **Load Balancer** in a dedicated web subnet.

### 1a) Create a Web Subnet
Define a subnet for the Load Balancer:

![46_Load balancer_setup connectivity_App_server_private_nw_1](https://github.com/user-attachments/assets/1f1fb54d-6086-452e-afb6-73983091bc57)  
![46_Load balancer_setup connectivity_App_server_private_nw_2](https://github.com/user-attachments/assets/2838c045-9b5b-43ff-a1bc-be87d2724a33)  
![46_Load balancer_setup connectivity_App_server_private_nw_3](https://github.com/user-attachments/assets/0a9beb7d-9aee-431d-938e-a224cf14457a)  
![46_Load balancer_setup connectivity_App_server_private_nw_4](https://github.com/user-attachments/assets/23755822-a841-4f28-8f3c-7d9dc1dff344)  
![46_Load balancer_setup connectivity_App_server_private_nw_5](https://github.com/user-attachments/assets/c0318428-edd3-485e-925a-49caa3f6f003)

---

### 1b) Create a Route Table & Security List for the Web Subnet
Best practice: each subnet should have its **own route table and security list** (or better, NSG).

![46_Load balancer_setup connectivity_App_server_private_nw_6](https://github.com/user-attachments/assets/a6fcd299-692b-4830-9b39-20e10cc3ac33)  
![46_Load balancer_setup connectivity_App_server_private_nw_7](https://github.com/user-attachments/assets/12a5192e-ce15-4949-918f-54c9ae73353e)  
![46_Load balancer_setup connectivity_App_server_private_nw_8](https://github.com/user-attachments/assets/7033e2f2-8900-42c2-9d38-1528e64c8a97)  
![46_Load balancer_setup connectivity_App_server_private_nw_9](https://github.com/user-attachments/assets/67c719d7-4aca-4f96-9ce1-b38bd60791b6)  
![46_Load balancer_setup connectivity_App_server_private_nw_10](https://github.com/user-attachments/assets/5b2bad19-8605-433f-b5db-2e9fd43fb7fa)  
![46_Load balancer_setup connectivity_App_server_private_nw_11](https://github.com/user-attachments/assets/76b1ea09-12df-4ed4-87b7-e1ae69d23324)  
![46_Load balancer_setup connectivity_App_server_private_nw_12](https://github.com/user-attachments/assets/96e814ec-20c9-49dc-8cc6-2b4f935ce330)

---

### 1c) Update Subnet Associations
Associate the new route table and security list with the web-subnet, and remove the default ones.

![46_Load balancer_setup connectivity_App_server_private_nw_13](https://github.com/user-attachments/assets/ad47a8db-b061-46be-8182-5112cbcfa5b9)  
![46_Load balancer_setup connectivity_App_server_private_nw_14](https://github.com/user-attachments/assets/88a4e023-e89f-4b24-ae5d-403c6cbeac51)  
![46_Load balancer_setup connectivity_App_server_private_nw_15](https://github.com/user-attachments/assets/2b9b0be6-f25d-43c4-9353-89d1f8ba507c)  
![46_Load balancer_setup connectivity_App_server_private_nw_16](https://github.com/user-attachments/assets/ffba89a8-7ea5-494c-b135-92f6361dff34)  
![46_Load balancer_setup connectivity_App_server_private_nw_17](https://github.com/user-attachments/assets/d6272202-9443-4234-887f-89b274584fd6)  
![46_Load balancer_setup connectivity_App_server_private_nw_18](https://github.com/user-attachments/assets/39bf1666-de8b-47db-8fdd-e802ab8f2491)  
![46_Load balancer_setup connectivity_App_server_private_nw_19](https://github.com/user-attachments/assets/17d8a49c-00c6-4d04-82c9-214ee343d724)  
![46_Load balancer_setup connectivity_App_server_private_nw_20](https://github.com/user-attachments/assets/7ef7f0b3-2bbc-4e90-9491-0b4c7cc1c934)

✅ Now we have a dedicated route table and security list for the **web-subnet**.

---

## Step 2 — Create the Load Balancer
Navigate: **Menu → Networking → Load Balancer** → Create Load Balancer for web traffic.

![46_Load balancer_setup connectivity_App_server_private_nw_21](https://github.com/user-attachments/assets/8b65b405-9244-4f37-9053-511f87b5e5fe)  
![46_Load balancer_setup connectivity_App_server_private_nw_22](https://github.com/user-attachments/assets/4b0f67e8-eff3-4d50-81fe-85af979a6c6c)  
![46_Load balancer_setup connectivity_App_server_private_nw_23](https://github.com/user-attachments/assets/6be29911-fffe-4dec-be18-771863dce10f)  
![46_Load balancer_setup connectivity_App_server_private_nw_24](https://github.com/user-attachments/assets/6976df43-0e04-47a8-8b60-f82be7aa537a)  
![46_Load balancer_setup connectivity_App_server_private_nw_25](https://github.com/user-attachments/assets/843c757f-09a6-483f-99f0-ac6fb1f3207e)  
![46_Load balancer_setup connectivity_App_server_private_nw_26](https://github.com/user-attachments/assets/d680bbad-e306-437f-931c-d87d842ece2f)  
![46_Load balancer_setup connectivity_App_server_private_nw_27](https://github.com/user-attachments/assets/d658250b-b88d-4c26-9557-d99bffedd3ea)  
![46_Load balancer_setup connectivity_App_server_private_nw_28](https://github.com/user-attachments/assets/864b0bfa-7a44-44a2-8636-3ca43332922b)  
![46_Load balancer_setup connectivity_App_server_private_nw_29](https://github.com/user-attachments/assets/0d8a8c23-c6ad-4d87-bdc1-eee8ac7c65f6)  
![46_Load balancer_setup connectivity_App_server_private_nw_30](https://github.com/user-attachments/assets/de462074-0475-437b-b054-c682203bbe25)  
![46_Load balancer_setup connectivity_App_server_private_nw_31](https://github.com/user-attachments/assets/6d89fa76-27be-4053-92f5-ee5081463f94)  
![46_Load balancer_setup connectivity_App_server_private_nw_32](https://github.com/user-attachments/assets/f989158e-d1a8-4b69-ba5d-9458197f0e35)  
![46_Load balancer_setup connectivity_App_server_private_nw_33](https://github.com/user-attachments/assets/91969c73-1906-40eb-9279-cf638870cdbb)  
![46_Load balancer_setup connectivity_App_server_private_nw_34](https://github.com/user-attachments/assets/34952909-0dad-4eae-aacd-64da579c7063)  
![46_Load balancer_setup connectivity_App_server_private_nw_35](https://github.com/user-attachments/assets/807453cb-2c94-43f6-a7dd-1e536ede9dfd)  
![46_Load balancer_setup connectivity_App_server_private_nw_36](https://github.com/user-attachments/assets/701e4047-ff56-4066-a4a3-ca3a02466055)  
![46_Load balancer_setup connectivity_App_server_private_nw_37](https://github.com/user-attachments/assets/b46584a9-39ae-477b-b524-075cce3e88a0)  
![46_Load balancer_setup connectivity_App_server_private_nw_38](https://github.com/user-attachments/assets/ea8b8b1d-766d-4fc7-8a76-061af680d6a6)

✅ Load Balancer is created.

---

## Step 3 — How Load Balancer Works
1. The Load Balancer has a **public IP**.  
2. The **Listener** is configured (HTTP/80).  
3. Requests → Listener → Backend Set → Backend Servers (port 80).  

![46_Load balancer_setup connectivity_App_server_private_nw_39](https://github.com/user-attachments/assets/f1868782-b8c9-491f-adb4-ebbbcfa3d351)  
![46_Load balancer_setup connectivity_App_server_private_nw_40](https://github.com/user-attachments/assets/dabd422f-f18e-4985-9448-89a6b1a8a48a)  
![46_Load balancer_setup connectivity_App_server_private_nw_38](https://github.com/user-attachments/assets/16cffeee-d919-4306-928a-0c6ad8741244)

---

## Step 4 — Security Rules for Connectivity
### 3a) Allow inbound Port 80 in Web Subnet
So LB can receive HTTP traffic:

![46_Load balancer_setup connectivity_App_server_private_nw_41](https://github.com/user-attachments/assets/86c9df49-298a-45c2-9c39-d39cddb943d1)

### 3b) Allow egress to App Subnet
Get CIDR of app subnet (e.g., `10.0.1.0/24`) and allow egress port 80:

![46_Load balancer_setup connectivity_App_server_private_nw_42](https://github.com/user-attachments/assets/04c4558a-32e0-44cf-aed9-70ab1570ac80)  
![46_Load balancer_setup connectivity_App_server_private_nw_43](https://github.com/user-attachments/assets/90866a76-ea16-4120-af8e-b6cf88a7fa67)  
![46_Load balancer_setup connectivity_App_server_private_nw_44](https://github.com/user-attachments/assets/227eb8cb-40d9-4556-ac1b-f41975b224d5)  
![46_Load balancer_setup connectivity_App_server_private_nw_45](https://github.com/user-attachments/assets/1ca083ea-25f4-4762-99a0-1721a6b0d630)  
![46_Load balancer_setup connectivity_App_server_private_nw_46](https://github.com/user-attachments/assets/20392f00-1876-4d82-94da-dc144198eb9a)  
![46_Load balancer_setup connectivity_App_server_private_nw_47](https://github.com/user-attachments/assets/402f2f61-3a21-42a0-af8c-b11b76e7638d)

---

## Final Outcome
- ✅ Web-subnet created with its own route table & security list  
- ✅ Public Load Balancer deployed in the web-subnet  
- ✅ Listener + Backend Set configured on port 80  
- ✅ Security list rules updated for HTTP ingress and egress to private app subnet  
- ✅ Traffic from internet → Load Balancer → App servers is validated  

---
