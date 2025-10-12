# 16 – Object Storage to Instance Connectivity using OCI API & CLI

**Objective:** Establish API-based connectivity between **OCI Object Storage** and a **Compute instance**, configure OCI CLI, and perform file transfers securely.  

---

## 🧭 Architecture Overview

![Architecture Diagram](https://github.com/user-attachments/assets/d42f7497-b18a-4480-92ed-4eb1bb8c182f)  
*Figure 1. High-level architecture: Object Storage ↔ Instance API connectivity*

---

## ✅ Prerequisites

   - A **Bastion (public)** VM for access
   - A **Private Application VM** (target for API access)
   - Proper NSG/SecList rules between Bastion ↔ App VM


## Object storage_to_instance through API connectivity

Objective- API connectivity between Object Storage and a Compute instance in Oracle Cloud Infrastructure (OCI)

![16_Object storage_to_instance_API connectivity_1](https://github.com/user-attachments/assets/d42f7497-b18a-4480-92ed-4eb1bb8c182f)

![16_Object storage_to_instance_API connectivity_2](https://github.com/user-attachments/assets/240ad917-42e3-484f-81e5-a08ae1fcf5e8)

![16_Object storage_to_instance_API connectivity_3](https://github.com/user-attachments/assets/f308661f-9a6c-4609-9bc2-ab61a205d2c1)

![16_Object storage_to_instance_API connectivity_4](https://github.com/user-attachments/assets/d19e3226-18dd-4a57-9534-a35a2546c9ec)

![16_Object storage_to_instance_API connectivity_5](https://github.com/user-attachments/assets/41c3942b-1324-4c19-84fb-4a1b82d941bc)

![16_Object storage_to_instance_API connectivity_6](https://github.com/user-attachments/assets/8846c577-03a7-457b-90c9-a5951c16a07e)

![16_Object storage_to_instance_API connectivity_7](https://github.com/user-attachments/assets/763c601c-52e2-49c8-bd18-b194cf54d6fa)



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

## ✅ Summary

- Set up network connectivity between Bastion and Private App VM
- Installed and configured OCI CLI for API access
- Created API keys and configured user authentication
- Created an Object Storage bucket
- Uploaded and retrieved objects securely via CLI

This approach is ideal for private workloads, secure backups, or headless automation without exposing Object Storage via public endpoints.






