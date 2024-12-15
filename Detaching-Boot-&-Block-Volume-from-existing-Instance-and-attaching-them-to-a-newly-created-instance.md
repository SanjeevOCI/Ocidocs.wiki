# Steps to Detach and Reattach Boot & Block Volumes to Another Instance

## 1. Detach the Block Volume from the exiting Instance

1. Navigate to Burger Menu --> Compute --> Instances --> Select the Instance --> Click on "Attached Block Volumes" to see the Block Volume attached to the existing Instance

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


1. Click on the newly created Block Volume --> Select "Attached Instance" option On the left side  --> Click on "Attach to Instance" --> Select Instance Name and click "Attach" --> Block volume is now attached to the Instance


-----------------------------------------------------------------------------------------------------------------

## 3. Create the New Compute Instance with New Shape


-----------------------------------------------------------------------------------------------------------------

## 4. Replace the Boot Volume


