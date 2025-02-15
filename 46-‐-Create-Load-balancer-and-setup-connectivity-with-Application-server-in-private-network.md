Objective :- Create Load balancer and setup connectivity with Application server in private network

![3_Tier_Architecture](https://github.com/user-attachments/assets/7ed8ab51-177c-49a8-b1b0-820495bf67c8)


1. We need to Configure a Web Layer in Spoke VCN as it contains the Application Server. To configure the Web Layer, we need to create a Load Balancer

1a)Let's Start by creating a web-subnet

![46_Load balancer_setup connectivity_App_server_private_nw_1](https://github.com/user-attachments/assets/1f1fb54d-6086-452e-afb6-73983091bc57)

![46_Load balancer_setup connectivity_App_server_private_nw_2](https://github.com/user-attachments/assets/2838c045-9b5b-43ff-a1bc-be87d2724a33)

![46_Load balancer_setup connectivity_App_server_private_nw_3](https://github.com/user-attachments/assets/0a9beb7d-9aee-431d-938e-a224cf14457a)

![46_Load balancer_setup connectivity_App_server_private_nw_4](https://github.com/user-attachments/assets/23755822-a841-4f28-8f3c-7d9dc1dff344)

![46_Load balancer_setup connectivity_App_server_private_nw_5](https://github.com/user-attachments/assets/c0318428-edd3-485e-925a-49caa3f6f003)


1b) Create a separate Route Table & security list for the web-subnet

![46_Load balancer_setup connectivity_App_server_private_nw_6](https://github.com/user-attachments/assets/a6fcd299-692b-4830-9b39-20e10cc3ac33)

![46_Load balancer_setup connectivity_App_server_private_nw_7](https://github.com/user-attachments/assets/12a5192e-ce15-4949-918f-54c9ae73353e)

![46_Load balancer_setup connectivity_App_server_private_nw_8](https://github.com/user-attachments/assets/7033e2f2-8900-42c2-9d38-1528e64c8a97)

![46_Load balancer_setup connectivity_App_server_private_nw_9](https://github.com/user-attachments/assets/67c719d7-4aca-4f96-9ce1-b38bd60791b6)

![46_Load balancer_setup connectivity_App_server_private_nw_10](https://github.com/user-attachments/assets/a671c077-8760-441f-a4a3-1ba64aa2238f)

![46_Load balancer_setup connectivity_App_server_private_nw_11](https://github.com/user-attachments/assets/18adee21-5e34-4f30-b562-2d5c94002c96)



2. 

