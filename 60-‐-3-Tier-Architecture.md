# OCI Application Deployment

## ✅ Completed: 2-Tier Architecture
We successfully created a **2-Tier application** where the **App VM** inserts and reads data from **Oracle Autonomous DB** securely over **OCI networking**.

---

## 🚀 Next Step: 3-Tier Architecture
We need to create a **3-Tier application** with three subnets (**Web, App & DB**).

- The **application** in the **App Instance (App Subnet)** is accessible through a **Load Balancer** in the **Web Subnet**.  
- The **App** is able to **insert and read data** from **Oracle Autonomous DB (DB Subnet)** securely over **OCI networking**.

---

## 🔹 Planned Setup

### VCN
- **Spoke_VCN**: `10.1.0.0/16`

### Subnets
- **Spoke_Web_Subnet (10.1.1.0/24)** → Internet Gateway attached  
- **Spoke_App_Subnet (10.1.2.0/24)**  
- **Spoke_DB_Subnet (10.1.3.0/24)**  

Each subnet will have its own **custom Security List** and **Route Table**.

---

## 🔹 Components

- **Autonomous Database** → Created earlier as part of 2-Tier Architecture  
- **Bastion Server** → In Web Subnet (from custom image, wallet configured in `/var/www/html`)  
- **App Server** → In App Subnet (from the same custom image)  
- **Load Balancer** → In Web Subnet


<img width="515" height="338" alt="3_Tier_Load_Balancer1_9" src="https://github.com/user-attachments/assets/7b25bd64-cc7c-4acf-a136-95e50e6ddc61" /><BR>
<img width="668" height="323" alt="3_Tier_Load_Balancer2_3" src="https://github.com/user-attachments/assets/a033497f-06e0-412d-b94d-4c65bd0d7106" /><BR>
<img width="963" height="369" alt="3_Tier_Load_Balancer2_4" src="https://github.com/user-attachments/assets/ce359118-83ca-43e7-8d9a-5f5075ed843b" /><BR>
<img width="494" height="164" alt="3_Tier_Load_Balancer2_5" src="https://github.com/user-attachments/assets/68ce9a5d-88d2-4647-a959-df2be5a768b3" /><BR>
<img width="491" height="320" alt="3_Tier_Load_Balancer2_6" src="https://github.com/user-attachments/assets/932a5153-83ac-4346-9ae6-6a7b7e2a1ad9" /><BR>
<img width="943" height="384" alt="3_Tier_Load_Balancer2_7" src="https://github.com/user-attachments/assets/b981f143-a727-4d38-b8ba-446213ff4c50" /><BR>
<img width="943" height="382" alt="3_Tier_Load_Balancer2_8" src="https://github.com/user-attachments/assets/7df144da-31d1-4df6-9315-414d3751aa98" /><BR>
<img width="943" height="380" alt="3_Tier_Load_Balancer2_9" src="https://github.com/user-attachments/assets/f9e807a7-91b2-4538-a39c-14cf548859b9" /><BR>
<img width="345" height="176" alt="3_Tier_Load_Balancer2_10" src="https://github.com/user-attachments/assets/993691ec-d5d2-4705-a1af-de63029d7b5d" /><BR>
<img width="933" height="348" alt="3_Tier_Load_Balancer2_11" src="https://github.com/user-attachments/assets/595d2607-8b16-4e95-aec7-4e408564f059" /><BR>
<img width="942" height="381" alt="3_Tier_Load_Balancer2_12" src="https://github.com/user-attachments/assets/b5543a88-ccd0-459b-9d8e-031b0deaa1df" /><BR>
<img width="701" height="204" alt="3_Tier_Load_Balancer_Up" src="https://github.com/user-attachments/assets/86335cc4-00f2-46ca-a00c-6073016c9b47" /><BR>


**All 3 Subnets have dedicated Security List rules**

<img width="698" height="347" alt="3_Tier_Web_Subnet_Security_List_34" src="https://github.com/user-attachments/assets/d7d45993-6be1-4210-979a-ed3438239cd3" /><BR>
<img width="755" height="338" alt="3_Tier_DB_Subnet_Security_List_34" src="https://github.com/user-attachments/assets/78158f69-2be3-4722-9f68-ef28fe67bc11" /><BR>
<img width="768" height="315" alt="3_Tier_App_Subnet_Security_List_34" src="https://github.com/user-attachments/assets/060e7f33-9888-4384-ab40-7b812cac8054" /><BR>
<img width="686" height="233" alt="3_Tier_IGW Rule Web Subnet_6" src="https://github.com/user-attachments/assets/d9dc4c82-b92f-424d-9889-1949fa44daf4" /><BR>

**Login to Bastion server and then SSH to the Application Server. Run the App.py script in /var/www/html **

<BR><img width="752" height="253" alt="3_Tier_app script run in app server" src="https://github.com/user-attachments/assets/e9b5d9ef-77f6-4504-b92d-694700939447" /><BR>
<img width="262" height="190" alt="3_Tier_data insert1" src="https://github.com/user-attachments/assets/4d847cbd-7e97-47b8-a374-dac4fe9f5729" /><BR>
<img width="276" height="214" alt="3_Tier_data insert2" src="https://github.com/user-attachments/assets/bf2a9658-b5d9-4bd4-836c-795c8781f078" /><BR>
<img width="293" height="206" alt="3_Tier_data insert3" src="https://github.com/user-attachments/assets/ed8e03f5-d28e-471a-bcb1-50fa5551efe2" />


## ✅ Summary

We created a **3‑Tier application** where the **App VM** inserts and reads data from **Oracle Autonomous DB** securely over OCI networking. 

