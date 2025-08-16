## Objective
This lab demonstrates how to:
- Install utilities on a **bastion host** in a public subnet.  
- Deploy a simple application in a **private subnet VM**.  
- Validate connectivity through the bastion host (SSH, curl, tunnels).  
- Apply OCI best practices for security and routing.

---

## Reference Architecture
- **Bastion Host** in a **public subnet** with a public IP, used as a jump server.
- **Application VM** in a **private subnet**, no public IP.
- Connectivity allowed only via **bastion → private VM**.
- Outbound internet for private VM (package updates) via **NAT Gateway**.
- Optional **Service Gateway** for private PaaS access (e.g., Object Storage).

---

## Step 1 — Connect to Bastion Host
Use your SSH private key from your local machine:

```bash
ssh -i ~/.ssh/your_key opc@<bastion_public_ip>
```

![Install application in Bastion server and validate the connectivity_2](https://github.com/user-attachments/assets/6db9ed28-5a02-45bd-bb11-2bfe081386ef)

Step 2 — Install Required Packages on Bastion

Once connected, install basic troubleshooting tools:
```
sudo dnf -y update
sudo dnf -y install curl wget unzip tar git traceroute nc bind-utils tcpdump
```

![Install application in Bastion server and validate the connectivity_3](https://github.com/user-attachments/assets/f28be008-e7d0-4ebf-b9ef-2c4c43fd9e66)

Step 3 — Access the Private VM

From the bastion host, SSH into the private app VM using its private IP:

```
ssh -i ~/.ssh/your_key opc@<private_vm_ip>
```
![Install application in Bastion server and validate the connectivity_4](https://github.com/user-attachments/assets/b6391246-f1ea-465e-a46e-57eef0ce9d39)

![Install application in Bastion server and validate the connectivity_5](https://github.com/user-attachments/assets/cdda77f4-0ae4-4203-b04d-da5f3a4798e1)

![Install application in Bastion server and validate the connectivity_6](https://github.com/user-attachments/assets/2e393d89-8928-42bd-b450-5807c358acb9)

![Install application in Bastion server and validate the connectivity_7](https://github.com/user-attachments/assets/d2247069-045a-4fb1-97b6-7eab0edd753c)

![Install application in Bastion server and validate the connectivity_8](https://github.com/user-attachments/assets/fc895bbb-b414-4236-ac0f-5b3eba771107)

![Install application in Bastion server and validate the connectivity_9](https://github.com/user-attachments/assets/28020aea-621e-4795-b229-bf807683e885)

![Install application in Bastion server and validate the connectivity_10](https://github.com/user-attachments/assets/b6e0ee98-5aae-4c04-a805-9f46c10bde89)

![Install application in Bastion server and validate the connectivity_11](https://github.com/user-attachments/assets/01399adf-26bd-4d5e-a695-478e0ae3e1bb)

![Install application in Bastion server and validate the connectivity_12](https://github.com/user-attachments/assets/612a7bc9-4b4c-4dc1-982f-eb6502706477)

![Install application in Bastion server and validate the connectivity_13](https://github.com/user-attachments/assets/f0c8ab3e-9e48-43be-b11e-6005f9c48ed4)


![Install application in Bastion server and validate the connectivity_14](https://github.com/user-attachments/assets/ceace9d1-68fa-462a-8603-7f2b5eb9bf5f)

![Install application in Bastion server and validate the connectivity_15](https://github.com/user-attachments/assets/b828f260-70e4-416c-8455-4acc9dfd56ce)

![Install application in Bastion server and validate the connectivity_16](https://github.com/user-attachments/assets/d7739d83-44c9-4fb4-99ec-a5d9ab81c78a)

![Install application in Bastion server and validate the connectivity_17](https://github.com/user-attachments/assets/75ffc005-01ce-40e7-807f-c58dc8837b6d)

![Install application in Bastion server and validate the connectivity_18](https://github.com/user-attachments/assets/1d3150a3-0953-4460-971f-7d1790ae5a1a)

![Install application in Bastion server and validate the connectivity_19](https://github.com/user-attachments/assets/5427d645-d184-4567-a956-7fccfbbc4a90)

![Install application in Bastion server and validate the connectivity_20](https://github.com/user-attachments/assets/e428cb8c-ceac-464e-aad7-7fd104f20a9a)

