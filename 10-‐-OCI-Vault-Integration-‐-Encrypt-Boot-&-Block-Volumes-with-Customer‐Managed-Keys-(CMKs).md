# 🔐 Using OCI Vault for Boot & Block Volume Encryption

Secure your compute resources by creating **Vaults**, managing **Encryption Keys**, and applying them to **Boot** and **Block Volumes** in OCI.

---

1. Navigate to Search Menu --> Search for "Vault" --> Click on "Vault" option OR we can Navigate to Identity & Security --> Key Management & Secret Management.

![Vault_Creation_1](https://github.com/user-attachments/assets/d60bb5ae-8727-40c7-bb2d-da875c3c79e6)

![Vault_Access](https://github.com/user-attachments/assets/94e5bfb1-2a8a-4a85-963f-b447c38fd585)


2. Click on "Create Vault" to create the New Vault

![Vault_Creation_2](https://github.com/user-attachments/assets/a9684655-bc25-49d2-8c39-b72477ed628f)

![Vault_Creation_3](https://github.com/user-attachments/assets/6a58cfb6-5592-4adb-b420-a1768b2c4755)

![Vault_Creation_4](https://github.com/user-attachments/assets/628ac9e4-6858-4b0f-a6e2-38d57ef1115b)

![Vault_Creation_5](https://github.com/user-attachments/assets/4af81dd0-43ea-4a74-a2ff-7e6a56817b41)


## 2. Create Encryption keys in the Vault

![Vault_Creation_6](https://github.com/user-attachments/assets/4ba5b7d6-a665-48fc-af09-9bac041f7990)

![Vault_Creation_7](https://github.com/user-attachments/assets/cfb1b141-c74a-4708-9b4b-4d1fde21df38)

![Vault_Creation_8](https://github.com/user-attachments/assets/c8f9b12a-db53-4090-bb95-1deb632f4e30)


## 3. Rotate the keys periodically

Rotate keys every quarter or every 6 months. This allows the New data to get encrypted with the new version of the keys. so the data will not get lost.

![Vault_Creation_9](https://github.com/user-attachments/assets/ba286721-d16b-4e1f-96ae-7ecb7ac34aa9)

![Rotate_keys_1](https://github.com/user-attachments/assets/dc5e6692-8f37-41e5-af25-fb55383b6d98)

![Rotate_keys_2](https://github.com/user-attachments/assets/28ebb4ff-2fa7-474a-a9de-27197bb35e71)

![Rotate_keys_3](https://github.com/user-attachments/assets/c8a4a459-5873-4b7a-adda-cbb7dfe8cfbd)

![Rotate_keys_4](https://github.com/user-attachments/assets/2b04306c-be99-4789-8460-880a70bca684)





## 4. Encrypt Boot volume with Customer-Managed Keys (CMKs)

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



## 5. Encrypt Block volume with Customer-Managed Keys (CMKs)

1. Navigate to Burger Menu --> Storage --> Block Volumes --> Select the Block Volume --> Click on Encryption Key --> Assign

![Vault_Creation_12](https://github.com/user-attachments/assets/7541d527-9973-4c92-8867-8a4b3e729a24)

![Vault_Creation_13](https://github.com/user-attachments/assets/ba558cf6-7509-4ba3-98c7-a2f983fdb907)

![Vault_Creation_14](https://github.com/user-attachments/assets/d55e3cad-fbfc-4af8-b0db-01276b50d99d)

![Vault_Creation_15](https://github.com/user-attachments/assets/a1595df3-c845-4240-96d2-459e3edf1ab8)

The above error indicates that the KMS key doesn't has the right permissions. In order to assign the encryption key to the Boot Volume, we need to create a policy to allow the Block Storage to use keys in the compartment(computecompartment) where the vault is located 


![Encryption key access policy_5](https://github.com/user-attachments/assets/12738a4e-07ba-4628-a618-caf576de4296)

![Assign_Encryption_key](https://github.com/user-attachments/assets/93d1c2dc-a33c-4976-8c79-e15ce5850dd8)

![Block Volume Encrypted](https://github.com/user-attachments/assets/f70f86e5-994a-4266-9315-5a9c6cb15f2c)


## 6. We need to Rotate keys every quarter or every 6 months. This allows the New data to get encrypted with the new version of the keys. so the data will not get lost.

![Vault_Creation_9](https://github.com/user-attachments/assets/ba286721-d16b-4e1f-96ae-7ecb7ac34aa9)

![Rotate_keys_1](https://github.com/user-attachments/assets/dc5e6692-8f37-41e5-af25-fb55383b6d98)

![Rotate_keys_2](https://github.com/user-attachments/assets/28ebb4ff-2fa7-474a-a9de-27197bb35e71)

![Rotate_keys_3](https://github.com/user-attachments/assets/c8a4a459-5873-4b7a-adda-cbb7dfe8cfbd)

![Rotate_keys_4](https://github.com/user-attachments/assets/2b04306c-be99-4789-8460-880a70bca684)


## ✅ Summary

In this lab, you learned to:

- Create a **Vault** and encryption keys in OCI  
- **Rotate keys** periodically for security  
- Apply **custom encryption keys** to Boot and Block Volumes  
- Use **policies** to enable secure key usage by OCI services  

This setup enhances security by giving you **full control over data encryption**, ensuring compliance and better key lifecycle management.

