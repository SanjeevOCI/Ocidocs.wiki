# 🔐 Using OCI Vault for Boot & Block Volume Encryption

Secure your compute resources by creating **Vaults**, managing **Encryption Keys**, and applying them to **Boot** and **Block Volumes** in OCI.

---

## ✅ 1. Create a Vault

1. Open the **Search Menu** and search for `Vault` → click the **Vault** option  
   *Alternatively*: ☰ → **Identity & Security** → **Key Management & Secret Management**

![Vault Creation - Access Menu](https://github.com/user-attachments/assets/d60bb5ae-8727-40c7-bb2d-da875c3c79e6)
*Figure 1. Navigate to Vault service*

![Vault Access Page](https://github.com/user-attachments/assets/94e5bfb1-2a8a-4a85-963f-b447c38fd585)
*Figure 2. Vault dashboard*

2. Click **Create Vault** → Provide name, compartment, and select **Default Management** type.

![Create Vault Wizard](https://github.com/user-attachments/assets/a9684655-bc25-49d2-8c39-b72477ed628f)
*Figure 3. Start vault creation*

![Vault Details](https://github.com/user-attachments/assets/6a58cfb6-5592-4adb-b420-a1768b2c4755)
*Figure 4. Configure vault name and compartment*

![Vault Options](https://github.com/user-attachments/assets/628ac9e4-6858-4b0f-a6e2-38d57ef1115b)
*Figure 5. Select vault type*

![Vault Created](https://github.com/user-attachments/assets/4af81dd0-43ea-4a74-a2ff-7e6a56817b41)
*Figure 6. Vault successfully created*

---

## 🧭 2. Create Encryption Keys

Once the vault is created, navigate inside it and click **Create Key**.

![Create Key](https://github.com/user-attachments/assets/4ba5b7d6-a665-48fc-af09-9bac041f7990)
*Figure 7. Create a new key*

![Key Options](https://github.com/user-attachments/assets/cfb1b141-c74a-4708-9b4b-4d1fde21df38)
*Figure 8. Provide key name and type*

![Key Created](https://github.com/user-attachments/assets/c8f9b12a-db53-4090-bb95-1deb632f4e30)
*Figure 9. Key creation completed*

---

## 🔁 3. Rotate Keys Periodically

Rotating keys quarterly or biannually ensures **new data is encrypted with the latest version** of the key. Existing data remains accessible.

![Key Rotation Menu](https://github.com/user-attachments/assets/ba286721-d16b-4e1f-96ae-7ecb7ac34aa9)
*Figure 10. Rotate keys from key actions menu*

![Rotate Key Steps](https://github.com/user-attachments/assets/dc5e6692-8f37-41e5-af25-fb55383b6d98)
*Figure 11. Confirm rotation*

![Rotate Key Confirmation](https://github.com/user-attachments/assets/28ebb4ff-2fa7-474a-a9de-27197bb35e71)
*Figure 12. Rotation progress*

![Rotate Key Done](https://github.com/user-attachments/assets/c8a4a459-5873-4b7a-adda-cbb7dfe8cfbd)
*Figure 13. Key rotated successfully*

![Rotate Key Final](https://github.com/user-attachments/assets/2b04306c-be99-4789-8460-880a70bca684)
*Figure 14. Key version history*

---

## 💻 4. Encrypt Boot Volume with Custom Keys

1. ☰ → **Storage** → **Boot Volumes** → Select volume → **Encryption Key** → **Assign**

![Boot Volume Encryption - Start](https://github.com/user-attachments/assets/0d52f7d2-0119-4a38-94bd-7d88bebf8061)
*Figure 15. Boot volume details*

![Assign Encryption Key](https://github.com/user-attachments/assets/3ebb97f6-5d6d-4d3b-bca0-04b1b83289c1)
*Figure 16. Assign KMS key*

If you encounter **permission errors**, create a **policy** that allows Block Storage to use keys in the Vault compartment:

```text
Allow service blockstorage to use keys in compartment <vault-compartment-name>
