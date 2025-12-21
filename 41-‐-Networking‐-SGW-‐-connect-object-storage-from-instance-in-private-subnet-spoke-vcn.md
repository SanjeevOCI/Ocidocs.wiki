# Connect Object Storage from Instance in Private Subnet (Spoke VCN) Using Service Gateway

This guide walks you through granting an instance in a **private subnet** secure access to **OCI Object Storage** using a **Service Gateway** within a VCN. With this setup, your workload can access Object Storage without requiring public IPs or Internet access, keeping traffic private within OCI’s network. :contentReference[oaicite:0]{index=0}

---

## What Is a Service Gateway?

A **Service Gateway** enables traffic from resources without public IP addresses in your VCN to access supported Oracle services (such as Object Storage) **privately** without traversing the public internet. The traffic stays within the Oracle Services Network (OSN). :contentReference[oaicite:1]{index=1}

---

## Prerequisites

Before starting this guide, ensure you have:

- A **VCN with at least one private subnet**
- A **Compute Instance** deployed in the private subnet
- An **Object Storage bucket** created in the same region
- Appropriate **IAM policies** allowing your instance to access Object Storage

---

## Steps

### 1. Create or Validate the VCN and Subnets

Make sure your VCN has:

- A **private subnet** where your instance runs
- Optionally, a **public subnet** if you need public resources

**Screenshot — VCN and Subnets**  
![VCN and Subnets Overview](VCN_Subnets_Overview)  
*View of VCN with private and public subnet definitions.*

---

### 2. Create the Service Gateway

1. In the OCI Console, open the **Navigation Menu** and go to **Networking → Virtual Cloud Networks**.  
2. Select your **VCN**.  
3. Under the **Resources** section, choose **Service Gateways**.  
4. Click **Create Service Gateway**.  
5. Provide a **Name** and optionally a **Description**.  
6. Under **Services**, select either:
   - **OCI Object Storage** (for only Object Storage access), or
   - **All Services in Oracle Services Network** (for broader access).  
7. Click **Create Service Gateway**. :contentReference[oaicite:2]{index=2}

**Screenshot — Create Service Gateway**  
![Create Service Gateway](Create_Service_Gateway)  
*Configuring the Service Gateway and selecting supported services.*

---

### 3. Update Route Table for Private Subnet

1. Go to **Networking → Route Tables**.  
2. Locate the route table associated with your **private subnet**.  
3. Click **Edit Route Rules**.  
4. Add a new rule with:
   - **Destination Type:** Service CIDR Label
   - **Destination:** Object Storage (or OSN service CIDR label)
   - **Target Type:** Service Gateway
   - **Target:** The Service Gateway created in Step 2  
5. Save the route rules.

This ensures traffic from the private subnet destined for Object Storage uses the Service Gateway. :contentReference[oaicite:3]{index=3}

**Screenshot — Route Rule Update**  
![Route Rule Update](Route_Rule_Service_Gateway)  
*Configuring the private subnet route table to direct OS traffic to the Service Gateway.*

---

### 4. Configure Security Lists (If Needed)

Ensure the **security list / NSG** for the private subnet allows outbound traffic to Object Storage endpoints:

- **TCP** for required application ports (e.g., HTTPS 443)  
- Allow egress to 0.0.0.0/0 (or restricted CIDR blocks based on policy)

**Screenshot — Security List Rules**  
![Security List for Private Subnet](Security_List_Private)  
*Security list showing outbound rules for private subnet.*

---

### 5. Test Object Storage Access from the Private Instance

From your **private subnet instance**, test connectivity and access to your Object Storage bucket.

**Example (Linux compute using OCI CLI or curl):**
```bash
oci os bucket list --compartment-id $COMPARTMENT_OCID



![New_Server_1](https://github.com/user-attachments/assets/6a514453-eec3-4941-ab2e-6b78a86cc600)

![Successful_Ping_Telnet](https://github.com/user-attachments/assets/252ac7db-eaf9-4053-8f80-7ab20d00396c)

![Privkey_1](https://github.com/user-attachments/assets/ad001460-7a91-4cd0-8616-fde5b0ffb519)

![Privkey_2](https://github.com/user-attachments/assets/9ec46b82-14ff-49c6-8042-410037da3164)

![Successful_login_Application_Server](https://github.com/user-attachments/assets/ec7424e4-ce5f-422d-90f6-c64d819ddd24)

![Successful_Ping_Application_to_Bastion_server](https://github.com/user-attachments/assets/1b0de38d-da3c-4a08-9dca-86f471f9d94b)

![OCI CLI Install_1](https://github.com/user-attachments/assets/f2b41ba7-58c5-4d85-8399-bff4a16c7d8e)

![OCI CLI Install_2](https://github.com/user-attachments/assets/1ed9a88e-8f2c-4025-b8de-accf1952e90d)

![OCI CLI Install_3](https://github.com/user-attachments/assets/39f0e377-e3c4-402f-96d4-5ebfdac9f798)

![Create_Bucket_1](https://github.com/user-attachments/assets/0066a654-c884-4522-88f4-cbdb593455cf)

![Create_Bucket_2](https://github.com/user-attachments/assets/c098e551-52e6-462b-ba1f-bdd6160c4e20)

![Create_Bucket_3](https://github.com/user-attachments/assets/eb4c27d5-81a7-4564-874d-1483228ce50d)

![OCI CLI Install_4](https://github.com/user-attachments/assets/20b29aa0-d3d7-4dec-a3a0-324af9691230)

![OCI CLI Install_5](https://github.com/user-attachments/assets/c982ab5b-3588-4ee7-820c-9773cee5fb5d)

![API_Connectivity_12](https://github.com/user-attachments/assets/ace150f1-13d7-4dff-bb71-a7c684bd8872)

![API_Connectivity_12_1](https://github.com/user-attachments/assets/b88e5085-aaa9-461e-93f7-15a6b5578843)

![API_Connectivity_13](https://github.com/user-attachments/assets/6737ef3a-b673-4662-88ca-a0080324ace7)

![OCI CLI Install_6](https://github.com/user-attachments/assets/da55cd38-7c31-4193-8597-50d5921f9c8d)

![OCI CLI Install_7](https://github.com/user-attachments/assets/c866aa6e-4e15-46b2-8512-94fcd27946ec)

![Add_API_Key](https://github.com/user-attachments/assets/8ad1a4c2-baf5-42b7-b4e2-eaa9e9cb966c)

![Add_API_Key_2](https://github.com/user-attachments/assets/1ac0cd0b-e404-4377-981e-273321d3e60b)

![Add_API_Key_3](https://github.com/user-attachments/assets/54187050-8ac7-4dc7-ace8-67b5c50334f4)

![OCI CLI Install_8](https://github.com/user-attachments/assets/ff59a5be-b80d-4297-bd17-e8d68e99bd1c)

![Sample file uploaded to bucket](https://github.com/user-attachments/assets/219a9ffc-a130-4949-8c24-9ad9f8255f10)







