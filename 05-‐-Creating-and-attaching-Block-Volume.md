# Steps to create a Block Volume & attach to a OCI Compute Instance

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

-----------------------------------------------------------------------------------------------------------------

## 3. Reflecting the Block Volume in the server


1. After the Block Volume had been attached, Login to the server through Putty, in order to update the new volume in the server.


2. Run lsblk command to check the existing volumes in the server.

![Exsiting volumes in the Server](https://github.com/user-attachments/assets/8d74e190-ae2c-4c54-8bb3-485f3e1305a3)


3. Go to three dots --> iSCSI commands & information and Copy the connect command.

![Attach Block Volume to Instance_5](https://github.com/user-attachments/assets/17de6573-ce4f-4f15-a95e-42fb9925bb73)

![Attach Block Volume to Instance_6](https://github.com/user-attachments/assets/85bd776d-af92-43d5-b708-97f3d3b36d6d)


4. Execute the copied commands in the server

![Attach Block Volume to Instance_7](https://github.com/user-attachments/assets/df82e4b2-d2a6-40e2-9b49-026afd94bff2)

 After this when we check, we see one new volume is created

![Attach Block Volume to Instance_8](https://github.com/user-attachments/assets/6231b243-eb56-4ac7-8449-27e18285be3a)

 Run “df –h” command to check if this volume is showing or not.

![Attach Block Volume to Instance_9](https://github.com/user-attachments/assets/fbfc6076-6812-4c90-9c23-b7be517195c1)

 As the volume is still not showing, we need to mount this volume to be ready to be used.


-----------------------------------------------------------------------------------------------------------------


## 4. Create a new partition

1. Formatting the Disk

Run “fdisk /dev/sdb” command , and type m for help

`fdisk /dev/sdb`

2. Type “n” to create a new partition. 


![Attach Block Volume to Instance_New Partition](https://github.com/user-attachments/assets/bc908a30-314d-4380-971e-3096b635db91)


-----------------------------------------------------------------------------------------------------------------


## 4. Create a Physical Volume

1. Run "pvcreate /dev/sdb1" to create the physical volume

`pvcreate /dev/sdb1`

2. Run "pvdisplay /dev/sdb1" to display the physical volume created

`pvdisplay /dev/sdb1`

![Create and Dispaly Physical Volume](https://github.com/user-attachments/assets/5f7af12c-5b05-498b-8af4-5991b4bd3581)


-----------------------------------------------------------------------------------------------------------------


## 5. Create a Volume Group

1. Run "vgcreate vg_u01 /dev/sdb1" to create the volume group

```
vgcreate vg_u01 /dev/sdb1
```

2. Run “vgdisplay vg_u01” to display the volume group created and to see the Number of Physical Extent.

`vgdisplay vg_u01`

![Create and Display Volume Group](https://github.com/user-attachments/assets/53247d26-c47e-417e-b73d-3149b65697a5)


-----------------------------------------------------------------------------------------------------------------


## 6. Create a logical volume and map it to our volume group

1. Run the below commands to create the logical volume

`lvcreate -l 12799 -n lv_u01 vg_u01`

`ls -l /dev/mapper/vg_u01-lv_u01`


2. Logical volume is now created inside our volume group

![Create a logical volume and map it to our volume group](https://github.com/user-attachments/assets/20ea35b9-b1b8-4e3a-b73c-bc411c336325)


-----------------------------------------------------------------------------------------------------------------


## 7. Format this logical volume using a file system

`mkfs.ext4 /dev/mapper/vg_u01-lv_u01`

![Format Logical Volume](https://github.com/user-attachments/assets/23ae9f7d-ad46-4d62-a185-ace89f0ab059)


-----------------------------------------------------------------------------------------------------------------


## 8. Create a Directory to mount the logical volume

1. Run the below commands to mount the logical volume

`mkdir /u01`

`mount -t ext4  /dev/mapper/vg_u01-lv_u01  /u01`


2. Now we are able to see that the logical volume is mounted.

![Create directory and mount the logical volume](https://github.com/user-attachments/assets/4a906080-f309-465f-ab78-a65a32ccc24a)





-----------------------------------------------------------------------------------------------------------------


## 9. Mount the volume permanently in /etc/fstab or else it will get removed after the server reboots.

1. Add the line below in /etc/fstab

`/dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2`

![mount volume permanently in etc fstab](https://github.com/user-attachments/assets/20c18262-02c6-4f09-8610-e9d967fdf03c)


2. Run the command "systemctl daemon-reload" to mount this volume premanently

`systemctl daemon-reload`

![Run mount command](https://github.com/user-attachments/assets/deb6e64b-8f57-4f1a-9923-aa10b2e0f8e9)









