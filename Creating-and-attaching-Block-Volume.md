# Steps to create a Block Volume & attach to a Compute Instance

## 1. Creating a Block Volume

1. Navigate to Burger Menu --> Storage --> Block Volumes --> Create Block Volume

![Block_Volume_Creation_1](https://github.com/user-attachments/assets/113a5fa4-3001-4079-a884-1f0c76f9dd3b)
![Block_Volume_Creation_2](https://github.com/user-attachments/assets/fb658ca1-189a-4df4-8586-ff8a9172f6d0)



2. Enter the details - Block Volume Name, Compartment Name, Availability zone etc and click on "Create Block Volume".
   **Note** :- _Please ensure to create the Block volume in the same Compartment and Availability zone as the compute instance, so that it can be added to it._

![Block_Volume_Creation_3](https://github.com/user-attachments/assets/5a060da8-10f4-4a28-a9e8-44a6b19f3eca)
![Block_Volume_Creation_4](https://github.com/user-attachments/assets/576738de-2e58-4e0e-aca3-dd7b5faac062)
![Block_Volume_Creation_5](https://github.com/user-attachments/assets/1b82a84f-3e0b-4f76-a8a9-c594848ae457)
![Block_Volume_Creation_6](https://github.com/user-attachments/assets/6cc2095f-bf7f-438c-b6b5-796204d48401)



3. New Block Volume has been created

![Block_Volume_Creation_7](https://github.com/user-attachments/assets/7e168cff-95ed-4728-9014-cc0bc8cbca1e)

-----------------------------------------------------------------------------------------------------------------

## 2. Attaching a Block Volume to a Compute Instance


1. Click on the newly created Block Volume --> Select "Attached Instance" option On the left side  --> Click on "Attach to Instance" --> Select Instance Name and click "Attach" --> Block volume is now attached to the Instance
 
![Block volume creation successful_1](https://github.com/user-attachments/assets/68694bfd-44df-4d18-bc7d-56c54d75154e)
![Block volume creation successful_2](https://github.com/user-attachments/assets/1433752c-f63b-49a2-80b0-5a7d8a351f08)
![Block volume creation successful_3](https://github.com/user-attachments/assets/8bd27598-fbbc-40da-86c5-426e3625e93a)



2. Navigate to Burger Menu --> Compute --> Instances --> Click on the Instance where the Block Volume was attached --> Go to "Attached Block Volumes" --> The added Block volume can be seen

![Block volume creation successful_4](https://github.com/user-attachments/assets/91bf2c19-a491-4628-b808-b2df4ea910c2)




