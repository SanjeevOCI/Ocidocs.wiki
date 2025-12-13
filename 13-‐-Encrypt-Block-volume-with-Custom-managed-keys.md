# Encrypt Block Volume with Customer-Managed Keys in OCI

This guide walks you through the process of encrypting an Oracle Cloud Infrastructure (OCI) Block Volume with a **Customer-Managed Key (CMK)** stored in OCI Vault. Encryption at rest is enabled by default on all volumes, but using a customer-managed key provides improved control and compliance. :contentReference[oaicite:0]{index=0}

---

## Prerequisites

Before starting, ensure you have:

1. An OCI tenancy with necessary permissions (Vault and Block Volume access).
2. A **Vault** and a **Customer-Managed Key** created in OCI Vault.
3. IAM policies that grant the Block Storage service permissions to use the key.

Example IAM policy to allow Block Storage to use keys:

---

1. Navigate to Burger Menu --> Storage --> Block Volumes --> Select the Block Volume --> Click on Encryption Key --> Assign

![Vault_Creation_12](https://github.com/user-attachments/assets/7541d527-9973-4c92-8867-8a4b3e729a24)

![Vault_Creation_13](https://github.com/user-attachments/assets/ba558cf6-7509-4ba3-98c7-a2f983fdb907)

![Vault_Creation_14](https://github.com/user-attachments/assets/d55e3cad-fbfc-4af8-b0db-01276b50d99d)

![Vault_Creation_15](https://github.com/user-attachments/assets/a1595df3-c845-4240-96d2-459e3edf1ab8)

The above error indicates that the KMS key doesn't has the right permissions. In order to assign the encryption key to the Boot Volume, we need to create a policy to allow the Block Storage to use keys in the compartment(computecompartment) where the vault is located 


![Encryption key access policy_5](https://github.com/user-attachments/assets/12738a4e-07ba-4628-a618-caf576de4296)

![Assign_Encryption_key](https://github.com/user-attachments/assets/93d1c2dc-a33c-4976-8c79-e15ce5850dd8)

![Block Volume Encrypted](https://github.com/user-attachments/assets/f70f86e5-994a-4266-9315-5a9c6cb15f2c)
