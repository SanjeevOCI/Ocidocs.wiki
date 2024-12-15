# Steps to detach Boot & Block Volume from existing Instance and attaching them to a different instance

## 1. Detach the Block Volume from the exiting Instance

1. Navigate to Burger Menu --> Compute --> Instances --> Select the Instance --> Click on "Attached Block Volumes" to see the Block Volume attached to the existing Instance

![Block_Volume_2](https://github.com/user-attachments/assets/3182e14c-e8ab-4aee-83fc-6a5e73a2f9f3)


2. Navigate to the three dots --> iSCSI commands & information and Copy the Disconnect command.

![iSCSI Disconnect Command](https://github.com/user-attachments/assets/c722b1f3-c6a6-4da5-9d07-5aa1ec2985db)


3. Execute the copied commands in the server


Enter the details - Block Volume Name, Compartment Name, Availability zone etc and click on "Create Block Volume".
   **Note** :- _Please ensure to create the Block volume in the same Compartment and Availability zone as the compute instance, so that it can be added to it._




3. New Block Volume has been created



-----------------------------------------------------------------------------------------------------------------

## 2. Delete the Compute Instance without deleting boot volume


1. Click on the newly created Block Volume --> Select "Attached Instance" option On the left side  --> Click on "Attach to Instance" --> Select Instance Name and click "Attach" --> Block volume is now attached to the Instance


-----------------------------------------------------------------------------------------------------------------

## 3. Create the New Compute Instance with New Shape


-----------------------------------------------------------------------------------------------------------------

## 4. Replace the Boot Volume


