## Objective :- Establish One-Way connectivity to Internet from the Private Instance

1. Login to a Private instance in Spoke VCN, via the Bastion-server
2. Use NAT Gateway to allow private subnet instances to access the internet while preventing inbound internet traffic from reaching them.

 
![Network Visualizer](https://github.com/user-attachments/assets/a0bb4374-bd2c-4690-8758-8e7dccd883f0)


### 1. Connect to the Application server

Connect to the Application server through the Bastion Server

`ssh -i /home/opc/keys/privkey.pem opc@10.0.1.251`

![Successful_login_Application_Server](https://github.com/user-attachments/assets/a25f92ef-8d9a-427d-8764-5f84ad9d4584)


### 2. Ping google.com

After connecting to the Application server, ping google.com. We see that the Ping is not working

![42_Connect Private Instance with Internet_1](https://github.com/user-attachments/assets/1a9d514a-4e0c-423c-8b80-bd90285abe6a)


### 3. Create a NAT Gateway

Create a NAT Gateway by navigating to Networking --> VCN --> Spoke VCN --> Select "NAT Gateways" --> Create a new NAT Gateway

![42_Connect Private Instance with Internet_2](https://github.com/user-attachments/assets/c59489bd-fe31-4133-94a8-07b97ad0208c)

![42_Connect Private Instance with Internet_3](https://github.com/user-attachments/assets/1430b2aa-dc0a-41b8-b96a-53ebfcaf778f)

![42_Connect Private Instance with Internet_4](https://github.com/user-attachments/assets/10286dd7-bbe6-43ad-88f7-65e4f6438ff9)


### 4. Add a Route Rule for NAT Gateway

Go to the Private-Subnet in the Spoke VCN --> Select "the associated Route Table --> Add a Route Rule for the newly created NAT Gateway to enable one-way connectivity from the Private Instance to the Internet

![42_Connect Private Instance with Internet_5](https://github.com/user-attachments/assets/196b0870-359c-41a3-b39b-be28f0abc482)

![42_Connect Private Instance with Internet_6](https://github.com/user-attachments/assets/fde5de14-6a44-4f50-9568-b1506e38136e)

![42_Connect Private Instance with Internet_7](https://github.com/user-attachments/assets/b100d12d-2282-47c5-a9bf-ebb3c95d8f55)

![42_Connect Private Instance with Internet_8](https://github.com/user-attachments/assets/ab55e93d-09c4-4949-b7b3-c79fc6470e4c)

![42_Connect Private Instance with Internet_9](https://github.com/user-attachments/assets/f16b7ffb-1b34-4a46-a7ad-48a2890fe8d6)


### 5. Ping to google.com working

Ping google.com from Application server instance again. We can see that the Ping is NOW working

![42_Connect Private Instance with Internet_10](https://github.com/user-attachments/assets/2742f131-7253-4ed6-92cc-db82a637106e)

