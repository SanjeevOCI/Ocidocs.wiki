# Recover Access to an OCI Instance When SSH Keys Are Lost (Password Authentication Not Set)

**Applies to:** OCI Linux instances (opc user)  
**Goal:** Regain access to a locked OCI instance if both the SSH key pair is lost and password authentication was never enabled.

---

## 🧭 Overview

There are **two ways** to regain access:

1. **Using Cloud Shell** (recommended) — Create a **Console Connection** to the instance and access it through the **Cloud Shell serial console**.  
2. **Using a healthy instance** — If another instance exists in the **same subnet**, use it to reach the locked instance.

> ✅ **Preferred Method:** Cloud Shell (Console Connection)  
> This avoids boot volume detach/attach and preserves instance identity.

---

## 1️⃣ Using Cloud Shell (Recommended)

### Step 1: Navigate to the Instance

1. ☰ → **Compute** → **Instances**  
2. Select the **problematic instance**.  
3. Click **Cloud Shell** on the instance page.

![Instance details page](https://github.com/user-attachments/assets/ea34550c-97ef-4a14-9d96-41e83c21b2a1)

![Cloud Shell button on instance](https://github.com/user-attachments/assets/90c7c534-716d-4c87-b7a7-7b5f95a250a3)

---

### Step 2: Open Cloud Shell Session

Click the **Cloud Shell** icon at the bottom of the OCI Console. This will open an interactive shell session in your browser, authenticated with your OCI identity.

![CloudShell access step 1](https://github.com/user-attachments/assets/09423aa4-9040-453c-9520-7ac5d98459f7)
![CloudShell access step 2](https://github.com/user-attachments/assets/73de2566-db9e-4254-a50f-4e933b318582)
![CloudShell access step 3](https://github.com/user-attachments/assets/ddc30fd0-e193-4a1e-833f-b0670af0b45e)

---

### Step 3: Create a Console Connection

1. In the **Instance Details** page → **Resources** (left panel) → click **Console Connections**.  
2. Click **Create Console Connection**.

![Console Connection step 1](https://github.com/user-attachments/assets/0c66f84d-eabb-4f0d-90cd-c3bbed498c01)

3. Paste your **new public key** (from a keypair generated on your local machine or Cloud Shell).  
4. OCI will generate an SSH command to connect to the serial console using the **matching private key**.

![Console Connection step 2](https://github.com/user-attachments/assets/5be7479e-22c1-42ba-ae4c-ba6402c89e29)

Continue through the creation flow:

![Console Connection step 3](https://github.com/user-attachments/assets/37a32a7d-1b2f-4973-a319-bdccf0e1614d)
![Console Connection step 4](https://github.com/user-attachments/assets/c0d8f7c8-b586-4bfa-8bce-bdabd7aafae5)
![Console Connection step 5](https://github.com/user-attachments/assets/cbf095b3-9e51-4e68-a434-0c67dff54255)
![Console Connection step 6](https://github.com/user-attachments/assets/660f312d-63bd-4f0a-a999-fcee6b6afaf0)
![Console Connection step 7](https://github.com/user-attachments/assets/64975f2a-6ff2-4626-ab86-fd882e094fad)
![Console Connection step 8](https://github.com/user-attachments/assets/f0565647-fa05-4178-b618-49a07a1ef712)
![Console Connection step 9](https://github.com/user-attachments/assets/f37466b3-7c7d-4967-b7c0-e981265d95d3)
![Console Connection step 10](https://github.com/user-attachments/assets/644aa2ae-abde-42cb-8c32-286c6fe7919a)
![Console Connection step 11](https://github.com/user-attachments/assets/7a960b83-9089-4c27-a793-568950752296)
![Console Connection step 12](https://github.com/user-attachments/assets/1504c2ea-ff4e-4d67-9274-7db4f1b8bf7d)
![Console Connection step 13](https://github.com/user-attachments/assets/066c00e2-f8e7-4bb2-acf3-ef312de4c789)
![Console Connection step 14](https://github.com/user-attachments/assets/b1dd0aa2-b114-437d-9b70-6d5e76d33589)
![Console Connection step 15](https://github.com/user-attachments/assets/70dc31a1-0697-4f6e-b8dd-3cbf8c5845df)
![Console Connection step 16](https://github.com/user-attachments/assets/bca82158-ca02-49e5-ad9e-0ba5e4597fe3)
![Console Connection step 17](https://github.com/user-attachments/assets/e38284d1-59f8-4016-899e-ee1cf75300a2)
![Console Connection step 18](https://github.com/user-attachments/assets/42896de9-be07-4392-b7f6-80e1d97d3aea)
![Console Connection step 19](https://github.com/user-attachments/assets/004d33c8-9b7c-4a49-9ad1-3254e3a9cd7f)
![Console Connection step 20](https://github.com/user-attachments/assets/de75df34-9bf9-4e54-981a-16a39a28aa9e)
![Console Connection step 21](https://github.com/user-attachments/assets/b9a19d63-25f4-4b29-b84c-e431db8b3ac5)
![Console Connection step 22](https://github.com/user-attachments/assets/3b5f7f13-c4f7-42ee-9590-7119bd4c308f)

---

### Step 4: SSH to Serial Console

OCI will display an SSH command. Run it **exactly** in Cloud Shell or locally, using the private key that matches the public key you provided earlier.

Once connected, you’ll get a **serial console shell** for the instance.

---

### Step 5: Restore Access

You can now:

**Option A — Add a new public key**
```bash
sudo su - opc
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo "<your-new-public-key>" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

### Option B — Temporarily enable password auth

```sudo sed -i 's/^#\?PasswordAuthentication .*/PasswordAuthentication yes/' /etc/ssh/sshd_config
sudo systemctl reload sshd
sudo passwd opc
```

1. **Using Cloud Shell** (recommended) — Create a **Console Connection** to the instance and access it through the **Cloud Shell serial console**.  
2. **Using a healthy instance** — If another instance exists in the **same subnet**, use it to reach the locked instance.

> ✅ **Preferred Method:** Cloud Shell (Console Connection)  
> This avoids boot volume detach/attach and preserves instance identity.

> ✅ After you restore access, you can SSH normally to the instance again.

> 2️⃣ Using a Healthy Instance in the Same Subnet

1. If Instance 2 (healthy) exists in the same VCN & subnet as Instance 1 (problematic), you can use Instance 2 to reach Instance 1:

2. SSH into the healthy instance using your existing key.

3. Use private IP of the problematic instance to access it internally, or mount/edit its boot volume if needed.

4. Add your new public key to the authorized_keys file of the problematic instance user.

This method requires both instances to be reachable over the same subnet and proper NSG/SecList rules.

📝 Key Notes

Cloud Shell Console Connection is safest and doesn't require stopping or detaching volumes.

If using the helper instance method, remember to unmount and detach the volume properly before reattaching.

Always test SSH with the new key after modification.
