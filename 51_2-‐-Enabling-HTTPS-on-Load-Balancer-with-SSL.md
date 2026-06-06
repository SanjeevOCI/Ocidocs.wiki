# Create SSL Certificate and Attach to OCI Load Balancer to allow HTTPS Traffic

This guide walks through creating an SSL certificate in OCI and attaching it to a Load Balancer to enable **HTTPS traffic**.

---

## Generate SSL Certificate using Java Keytool

### Install Java

```bash
yum install java

## 1. Navigate to the Load Balancer
1. Open the OCI Console.
2. Go to **Networking → Load Balancers**.
3. Select your target Load Balancer.

![Navigate to Load Balancer](https://github.com/user-attachments/assets/4299f4fe-3294-436a-8594-8c2515aaa406)

---

## 2. Access Listener Configuration
In the Load Balancer details, go to **Listeners** and choose **Create or Edit Listener**.

![Listeners](https://github.com/user-attachments/assets/dd9b742e-362c-4633-bb6a-483039849d47)

---

## 3. Choose HTTPS Protocol
1. When creating or editing a listener, select **HTTPS** as the protocol.
2. OCI will prompt for a certificate.

![HTTPS Protocol Selection](https://github.com/user-attachments/assets/a25b8d71-29e2-4b9e-b08c-71fd14b4de62)

---

## 4. Add a Certificate
1. In the **Certificates** section, click **Create Certificate**.
2. Provide a name and choose **Upload Certificate** or **Generate a Self-Signed Certificate**.

![Add Certificate](https://github.com/user-attachments/assets/de76b270-6a64-4e12-9901-fbd033fa27ca)

---

### If Uploading a Certificate
- Upload the **Public Certificate**, **Private Key**, and optionally **CA Certificate**.

![Upload Certificate Files](https://github.com/user-attachments/assets/65744a19-46d6-47f3-91e7-239ca626f834)

---

### If Generating a Self-Signed Certificate
- Provide basic details (Common Name, Validity Period).

![Self-Signed Options](https://github.com/user-attachments/assets/a7b56db1-4540-452c-97a5-1c26e1bbd166)

---

## 5. Review Certificate Details
After creation, verify the certificate details in the Load Balancer’s Certificates tab.

![Certificate Created](https://github.com/user-attachments/assets/edf21e19-c51d-4b63-9884-1695a3c843eb)

---

## 6. Attach Certificate to Listener
1. In the listener configuration, select the newly created certificate.
2. Confirm protocol **HTTPS**.

![Attach Certificate](https://github.com/user-attachments/assets/269ab332-f2f6-4d86-a1e4-96aebb77432d)

---

## 7. Configure Backend Set
Ensure your backend set supports HTTPS or HTTP as required. Adjust health checks and SSL settings.

![Backend Config](https://github.com/user-attachments/assets/647d8eb1-5cf8-4c5f-a002-ddd53b4a514b)
![Backend Details](https://github.com/user-attachments/assets/9ae27f44-3417-419d-844c-430bfd12648b)

---

## 8. Validate the Setup
1. Save changes and deploy.
2. Access the Load Balancer’s public IP or DNS via **https://** to confirm.

![Save and Deploy](https://github.com/user-attachments/assets/9e410f8b-21e1-40d8-ad98-8de6b8712fd4)
![Validate HTTPS](https://github.com/user-attachments/assets/f076da0c-c28a-4cc2-a4b0-140234354498)
![Browser Test](https://github.com/user-attachments/assets/2bf0e018-1043-4c0f-a548-c745e4f7902a)

---

## Additional Screens for Reference

![Screen 14](https://github.com/user-attachments/assets/346cfc4a-e83d-4722-a36a-1ac5e2f3d61a)
![Screen 15](https://github.com/user-attachments/assets/757c72c2-66b1-4bd4-9909-adbb14322f97)
![Screen 16](https://github.com/user-attachments/assets/01792e6d-e5bb-425e-8638-cb911005d2c9)
![Screen 17](https://github.com/user-attachments/assets/1a3df176-c93e-424a-a9b7-f44545d99b18)

---

## Notes
- For production, use a certificate from a trusted CA.
- Update listener rules and security lists to allow port **443**.
- Rotate or renew certificates before expiration to maintain service availability.
