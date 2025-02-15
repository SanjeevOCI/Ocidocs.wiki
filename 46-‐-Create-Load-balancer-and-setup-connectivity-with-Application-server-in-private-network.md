### Objective :- Create Load balancer and setup connectivity with Application server in private network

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

![46_Load balancer_setup connectivity_App_server_private_nw_10](https://github.com/user-attachments/assets/5b2bad19-8605-433f-b5db-2e9fd43fb7fa)

![46_Load balancer_setup connectivity_App_server_private_nw_11](https://github.com/user-attachments/assets/76b1ea09-12df-4ed4-87b7-e1ae69d23324)

![46_Load balancer_setup connectivity_App_server_private_nw_12](https://github.com/user-attachments/assets/96e814ec-20c9-49dc-8cc6-2b4f935ce330)



1c) Update the new Route Table & security list in the web-subnet. Then **remove** the existing security list

![46_Load balancer_setup connectivity_App_server_private_nw_13](https://github.com/user-attachments/assets/ad47a8db-b061-46be-8182-5112cbcfa5b9)

![46_Load balancer_setup connectivity_App_server_private_nw_14](https://github.com/user-attachments/assets/88a4e023-e89f-4b24-ae5d-403c6cbeac51)

![46_Load balancer_setup connectivity_App_server_private_nw_15](https://github.com/user-attachments/assets/2b9b0be6-f25d-43c4-9353-89d1f8ba507c)

![46_Load balancer_setup connectivity_App_server_private_nw_16](https://github.com/user-attachments/assets/ffba89a8-7ea5-494c-b135-92f6361dff34)

![46_Load balancer_setup connectivity_App_server_private_nw_17](https://github.com/user-attachments/assets/d6272202-9443-4234-887f-89b274584fd6)

![46_Load balancer_setup connectivity_App_server_private_nw_18](https://github.com/user-attachments/assets/39bf1666-de8b-47db-8fdd-e802ab8f2491)

![46_Load balancer_setup connectivity_App_server_private_nw_19](https://github.com/user-attachments/assets/17d8a49c-00c6-4d04-82c9-214ee343d724)

![46_Load balancer_setup connectivity_App_server_private_nw_20](https://github.com/user-attachments/assets/7ef7f0b3-2bbc-4e90-9491-0b4c7cc1c934)

Now we have separate Route Table & security list in the web-subnet


2. Create a Load Balancer by navigating to Burger Menu --> Networking --> Load Balancer --> Select "Load Balancer" from the left-side menu for the web-traffic

![46_Load balancer_setup connectivity_App_server_private_nw_21](https://github.com/user-attachments/assets/8b65b405-9244-4f37-9053-511f87b5e5fe)









