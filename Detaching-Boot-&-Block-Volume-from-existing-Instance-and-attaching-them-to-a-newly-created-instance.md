# Steps to Detach and Reattach Boot & Block Volumes to Another Instance

## 1. Detach the Block Volume from the exiting Instance

1. Navigate to Burger Menu --> Compute --> Instances --> Select "computecompartment" in Compartment section --> Select the Instance --> Click on "Attached Block Volumes" to see the Block Volume attached to the existing Instance

![Block_Volume_2](https://github.com/user-attachments/assets/3182e14c-e8ab-4aee-83fc-6a5e73a2f9f3)


2. Navigate to the three dots --> iSCSI commands & information and Copy the Disconnect command.

![View iSCSI Commands](https://github.com/user-attachments/assets/ccecb05f-bf99-41d7-abbf-69ad2da8915a)

![iSCSI Disconnect Command](https://github.com/user-attachments/assets/c722b1f3-c6a6-4da5-9d07-5aa1ec2985db)


3. Login to the Existing Instance through Putty and unmount the Block Volume drive

![Block volume drive before unmounting](https://github.com/user-attachments/assets/c21a68d7-4695-471c-b60b-45ee72fe7668)

![Block volume drive after unmounting](https://github.com/user-attachments/assets/1db94204-7a07-4720-98c1-45b24493eaef)


4. Execute the copied iSCSI DISCONNECT commands in the server

![Detach_Volume_4](https://github.com/user-attachments/assets/9731c458-33d3-46fa-989d-bfbd02b6a0f4)

![Detach_Volume_5](https://github.com/user-attachments/assets/fc079381-7c7d-4ce1-a1e9-b043eb150f95)


5. Remove the volume from the instance's etc/fstab

Attach the snapshot


6. Navigate to the three dots --> Detach the Block Volume
 
![Detach_Volume_1](https://github.com/user-attachments/assets/83fe37fd-fa7f-417f-87ab-85cee3949dcc)

![Detach_Volume_6](https://github.com/user-attachments/assets/306961df-0887-40c3-9b12-1f108b9a2503)


-----------------------------------------------------------------------------------------------------------------

## 2. Delete the Compute Instance without deleting boot volume


1. Navigate to Burger Menu --> Compute --> Instances --> Select "computecompartment" in Compartment section --> Select the Instance --> Click on "Terminate" to delete the existing instance.

2. Deselect "Permanently delete the attached boot volume" --> Click on "terminate Instance"

![Detach_Volume_7](https://github.com/user-attachments/assets/bb65e995-7213-4dfa-8c90-99382b55322f)


-----------------------------------------------------------------------------------------------------------------

## 3. Create the New Compute Instance with mentioned requirements (Example - New Shape)

1. Follow the Compute Instance creation steps to create a new Instance with the mentioned requirements --> 
 https://github.com/SanjeevOCI/Ocidocs/wiki/Creating-a-Compute-Instance

![Detach_Volume_8](https://github.com/user-attachments/assets/500bbb2a-9846-4ff9-8796-61fd322fee07)


-----------------------------------------------------------------------------------------------------------------

## 4. Stop the New Compute Instance


![Detach_Volume_14](https://github.com/user-attachments/assets/e0bd4b7c-22a8-4000-8589-8dd6625a4d12)

![Detach_Volume_15](https://github.com/user-attachments/assets/d0b90960-5831-4901-8ea8-c6effc7b0f47)


-----------------------------------------------------------------------------------------------------------------

## 5. Replace the Boot Volume in the New Instance with Boot Volume of Old Instance

1. In the New Instance, Click on Boot Volume --> It will display the Boot Volume of the New Instance --> Click on "Replace Boot Volume"


![Boot Volume of New Instance](https://github.com/user-attachments/assets/1a9a57aa-f1b9-4705-bc88-d7b79ae93000)




2. Select the Boot Volume of the deleted instance --> Click on "Save" --> The Old Boot Volume will get attached to the New Instance


![Detach_Volume_10](https://github.com/user-attachments/assets/0b18bba9-c416-4416-9696-f7f8bd57ffc4)

![Detach_Volume_19](https://github.com/user-attachments/assets/c8cb1d8a-c4cf-4610-b8d8-818d4a074e2a)



-----------------------------------------------------------------------------------------------------------------

## 6. Start the New Compute Instance


![Detach_Volume_20](https://github.com/user-attachments/assets/2e52d0d6-cdeb-4e43-a57f-0c59b6c90958)


-----------------------------------------------------------------------------------------------------------------


## 7. Login to the New Instance and sudo to Root

![Detach_Volume_21](https://github.com/user-attachments/assets/5c21dc80-233e-49e5-ae02-5aa4b42f9ee0)



-----------------------------------------------------------------------------------------------------------------

Login to the New Instance and sudo to Root



