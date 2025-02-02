Networking - Dynamic routing gateway(DRG) - How to validate the routes

1. Navigate to Burger Menu --> Networking --> Customer Connectivity --> Dynamic routing gateway --> Select "HUB-SPOKE-DRG"

![DRG_Validate_Routes_1](https://github.com/user-attachments/assets/a4d84546-b3d8-4c26-b831-858fa676ff93)

![DRG_Validate_Routes_2](https://github.com/user-attachments/assets/0e4ea466-c5d5-41f4-9d20-03d72777e925)



2. In the DRG, VCN attachment is created and attached. As a result, DRG automatically creates the route table to the VCN, as shown below

![DRG_Validate_Routes_3](https://github.com/user-attachments/assets/53d9757c-c28d-4beb-bf37-6c7b3ffa35dc)

a) Inside the route table, there is a table based on which how the traffic will flow

![DRG_Validate_Routes_4](https://github.com/user-attachments/assets/38d5545e-276f-400b-983c-3b70d51a34ae)

b) IN the table, "Match all" means that it will match any CIDR which is part of the attachment.

![DRG_Validate_Routes_5](https://github.com/user-attachments/assets/3216a40b-6cdb-444f-b588-1928f3fb7cde)






