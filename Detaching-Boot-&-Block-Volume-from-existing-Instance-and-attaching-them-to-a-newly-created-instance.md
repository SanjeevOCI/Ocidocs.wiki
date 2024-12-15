# Steps to Detach and Reattach Boot & Block Volumes to Another Instance

## 1. Detach the Block Volume from the exiting Instance

**Note**:- Before detaching the Block volume, Please follow the below steps to ensure that the block volume data can be validated in the new instance

            1) Add a test file in the mounted folder /u01

            2) Take a count of the files in /u01 folder --> du -sh /u01



1. Navigate to Burger Menu --> Compute --> Instances --> Select "computecompartment" in Compartment section --> Select the Instance --> Click on "Attached Block Volumes" to see the Block Volume attached to the existing Instance

![Block_Volume_2](https://github.com/user-attachments/assets/3182e14c-e8ab-4aee-83fc-6a5e73a2f9f3)


2. Navigate to the three dots --> iSCSI commands & information and Copy the Disconnect command.

![View iSCSI Commands](https://github.com/user-attachments/assets/ccecb05f-bf99-41d7-abbf-69ad2da8915a)

![iSCSI Disconnect Command](https://github.com/user-attachments/assets/c722b1f3-c6a6-4da5-9d07-5aa1ec2985db)


3. Login to the Existing Instance through Putty and unmount the Block Volume drive

![Block volume drive before unmounting](https://github.com/user-attachments/assets/c21a68d7-4695-471c-b60b-45ee72fe7668)

![Block volume drive after unmounting](https://github.com/user-attachments/assets/1db94204-7a07-4720-98c1-45b24493eaef)

As per "df -h command", /u01 folder is no longer available. 
As per "lsblk" command, the Logical Volume is there, but it is not pointing to any folder. It has been unmounted. 


4. Execute the copied iSCSI DISCONNECT commands in the server

![Detach_Volume_4](https://github.com/user-attachments/assets/9731c458-33d3-46fa-989d-bfbd02b6a0f4)

![Detach_Volume_5](https://github.com/user-attachments/assets/fc079381-7c7d-4ce1-a1e9-b043eb150f95)



5. Remove the volume from the instance's etc/fstab


![Block_Volume_16](https://github.com/user-attachments/assets/fd0401b0-6074-4528-a684-61aee2b7191e)



6. Navigate to the three dots in "Attached Block Volumes" --> Detach the Block Volume 
 
![Detach_Volume_1](https://github.com/user-attachments/assets/83fe37fd-fa7f-417f-87ab-85cee3949dcc)

![Detach_Volume_2](https://github.com/user-attachments/assets/c4c3af08-9d94-493a-a566-a75828e8bdf0)


7. Block Volume is now removed


![Detach_Volume_6](https://github.com/user-attachments/assets/306961df-0887-40c3-9b12-1f108b9a2503)


-----------------------------------------------------------------------------------------------------------------

## 2. Delete the Compute Instance


1. Navigate to Burger Menu --> Compute --> Instances --> Select "computecompartment" in Compartment section --> Select the Instance --> Click on "Terminate" to delete the existing instance.

2. Deselect "Permanently delete the attached boot volume" --> Click on "terminate Instance"

![Detach_Volume_7](https://github.com/user-attachments/assets/bb65e995-7213-4dfa-8c90-99382b55322f)


-----------------------------------------------------------------------------------------------------------------

## 3. Create the New Compute Instance

1. Follow the Compute Instance creation steps to create a new Instance with the mentioned requirements (Example - New Shape) --> 
 https://github.com/SanjeevOCI/Ocidocs/wiki/Creating-a-Compute-Instance

![Detach_Volume_8](https://github.com/user-attachments/assets/500bbb2a-9846-4ff9-8796-61fd322fee07)


-----------------------------------------------------------------------------------------------------------------

## 4. Stop the New Compute Instance


![Detach_Volume_14](https://github.com/user-attachments/assets/e0bd4b7c-22a8-4000-8589-8dd6625a4d12)

![Detach_Volume_15](https://github.com/user-attachments/assets/d0b90960-5831-4901-8ea8-c6effc7b0f47)


-----------------------------------------------------------------------------------------------------------------

## 5. Replace the Boot Volume in the New Instance

1. In the New Instance, Click on Boot Volume --> It will display the Boot Volume of the New Instance --> Click on "Replace Boot Volume"


![Boot Volume of New Instance](https://github.com/user-attachments/assets/1a9a57aa-f1b9-4705-bc88-d7b79ae93000)




2. Select the Boot Volume of the deleted instance --> Click on "Save" --> The Old Boot Volume will get attached to the New Instance


![Detach_Volume_10](https://github.com/user-attachments/assets/0b18bba9-c416-4416-9696-f7f8bd57ffc4)

![Detach_Volume_19](https://github.com/user-attachments/assets/c8cb1d8a-c4cf-4610-b8d8-818d4a074e2a)



-----------------------------------------------------------------------------------------------------------------

## 6. Start the New Compute Instance


![Detach_Volume_20](https://github.com/user-attachments/assets/2e52d0d6-cdeb-4e43-a57f-0c59b6c90958)


-----------------------------------------------------------------------------------------------------------------


## 7. Attach the Block Volume

   1. Navigate to Burger Menu --> Storage --> Block Volumes --> Select the Block Volume to be attached --> Select "Attached Instance" option On the left side  --> Click on "Attach to Instance" --> Select New Instance Name and click "Attach" --> Block volume is now attached to the Instance
 

![Attach Block Volume to Instance_1](https://github.com/user-attachments/assets/52253e20-4504-45b0-a04b-21a11f11f6c3)

![Attaching_Block_Volume_12062024](https://github.com/user-attachments/assets/5f64f424-1777-48c4-ab69-15a3ed62fe61)

![Detach_Volume_22](https://github.com/user-attachments/assets/42c4a17e-d324-427a-8ce5-eb5c858125b9)

![Detach_Volume_23](https://github.com/user-attachments/assets/7de0ef56-714d-4152-a7af-28065d84a14b)


   2. Click on the newly created Block Volume --> Select "Attached Instance" option On the left side  --> Click on "Attach to Instance" --> Select Instance Name and click "Attach" --> Block volume is now attached to the Instance



-----------------------------------------------------------------------------------------------------------------

## 8. Login to the New Instance through Putty

     
   1. Login to the server through putty using opc and make appropriate changes for root login

   ![Post_Attachment_Server_Login_1](https://github.com/user-attachments/assets/979c74fa-8850-4bff-8363-e361ccc59bc4)
 
   ![Post_Attachment_Server_Login_2](https://github.com/user-attachments/assets/c169c04f-e136-4b66-bdb1-b72ca2d53713)

   
   2. Run lsblk command to check the existing volumes in the server.   

   ![Post_Attachment_Server_Login_3](https://github.com/user-attachments/assets/92c3cbea-0fe9-40ae-b241-2fdcac61a89c)


-----------------------------------------------------------------------------------------------------------------

## 9. Reflecting the Block Volume in the server

   1. Navigate to the three dots in "Attached Block Volumes" --> iSCSI commands & information and Copy the connect command.
  
   ![Post_Attachment_Server_Login_5](https://github.com/user-attachments/assets/f849c9a5-c2bd-4ea0-bce2-0341ec9c6804)

   ![Post_Attachment_Server_Login_6](https://github.com/user-attachments/assets/44fabba9-c673-4611-8204-4ca23708e3b2)


   
   2. Execute the copied commands in the server.
  
   ![Post_Attachment_Block_Volume_1](https://github.com/user-attachments/assets/f9bc33f1-a26c-4766-87b0-17695dc4de06)


   Running the "lsblk" command shows that the Block volume is now preserved.


-----------------------------------------------------------------------------------------------------------------

## 10. Mount the logical volume on the directory /u01

   1. Run the below command to mount the logical volume

   `mount -t ext4  /dev/mapper/vg_u01-lv_u01  /u01`


   2. Run "df -h" command to confirm that the logical volume is mounted.

   ![Post_Attachment_Block_Volume_4](https://github.com/user-attachments/assets/79d498de-0abf-493e-8869-765bbb7851db)

-----------------------------------------------------------------------------------------------------------------


## 11. Mount the volume permanently in /etc/fstab

   1. Add the line below in /etc/fstab & Run the command "mount -a" to mount this volume permanently

   `/dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2`

   ![mount volume permanently in etc fstab](https://github.com/user-attachments/assets/20c18262-02c6-4f09-8610-e9d967fdf03c)
   
   ![Post_Attachment_Block_Volume_5](https://github.com/user-attachments/assets/05806a0f-27f8-4834-8824-5ce00a8b3825)


   Check for the files created in previous instance to confirm all files in block volume have been copied to the new instance.

 ### #  This completes the steps to Detach and Reattach Boot & Block Volumes to Another Instance

   