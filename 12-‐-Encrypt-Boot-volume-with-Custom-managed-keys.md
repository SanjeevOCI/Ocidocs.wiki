
1. Navigate to Burger Menu --> Storage --> Boot Volumes --> Select the Boot Volume --> Click on Encryption Key --> Assign


![Vault_Creation_10](https://github.com/user-attachments/assets/0d52f7d2-0119-4a38-94bd-7d88bebf8061)


![Vault_Creation_11](https://github.com/user-attachments/assets/3ebb97f6-5d6d-4d3b-bca0-04b1b83289c1)


![Vault_Creation_15](https://github.com/user-attachments/assets/828b4304-8d25-4d8c-af53-c7ff1f20baea)


2. The above error indicates that the KMS key doesn't has the right permissions. In order to assign the encryption key to the Boot Volume, we need to _create a policy to allow the Block Storage to use keys in the compartment(computecompartment) where the vault is located._


![Encryption key access policy_1](https://github.com/user-attachments/assets/2a20b699-9446-4b9e-9b02-c8776bb3f97c)

![Encryption key access policy_2](https://github.com/user-attachments/assets/8f971156-7967-4f91-9932-5a15c39efe66)

![Encryption key access policy_3](https://github.com/user-attachments/assets/a85369ce-5260-43e6-bf81-eef13390d135)

![Encryption key access policy_4](https://github.com/user-attachments/assets/c257f1ee-649c-49c8-b0f1-a15324ea4c77)


3. Now that the policy has been created, we are able to assign the Encryption keys to the Boot volume


![Assign_Encryption_key](https://github.com/user-attachments/assets/4c447a08-f8b9-44f5-a00e-574380a64d9d)

![Boot Volume Encrypted](https://github.com/user-attachments/assets/2013f75c-e886-4a2c-9df7-2fe59b4b4703)
