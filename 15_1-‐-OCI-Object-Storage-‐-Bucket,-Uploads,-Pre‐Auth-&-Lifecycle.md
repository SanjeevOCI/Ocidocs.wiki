# 15 - OCI Object Storage: Bucket, Uploads, Pre-Auth & Lifecycle

**Applies to:** OCI Object Storage service  
**Goal:** Create a bucket, upload objects, generate a pre-authenticated URL, and configure lifecycle & retention rules.

---

## ✅ Prerequisites

- OCI tenancy with permissions for Object Storage (create buckets, policies)  
- A file (e.g. text/image) to upload  
- Understanding of bucket tiers, lifecycle rules, IAM policies  

---

## 🗂 Table of Contents

1. [Create Bucket](#1-create-bucket)  
2. [Upload Objects](#2-upload-objects)  
3. [Create Pre-Authenticated Request (PAR)](#3-create-pre-authenticated-request)  
4. [Configure Lifecycle & Retention Rules](#4-configure-lifecycle--retention-rules)  
5. [Policies for Lifecycle Access](#5-policies-for-lifecycle-access)  
6. [Summary](#6-summary)  
7. [References](#7-references)

---

## 1. Create Bucket

1. ☰ → **Storage** → **Object Storage & Archive Storage**  
2. Click **Create Bucket**  
3. Fill in:
   - Name: e.g. `Test_Bucket`  
   - Tier: Standard / Archive  
   - Enable **Auto-Tiering** (optional)  
   - Enable **Object Versioning** if needed  
4. Click **Create**

<img width="678" height="260" alt="Object_Storage_Configuration_1" src="https://github.com/user-attachments/assets/6ee32592-4ca7-4cc7-8500-1842cc2d4605" />
*Figure 1. Navigate to Object Storage service*

<img width="1136" height="262" alt="Object_Storage_Configuration_2" src="https://github.com/user-attachments/assets/58aa153b-b3a9-4cf3-85b3-a2ca4340896c" />
*Figure 2. Fill bucket details*

<img width="1166" height="236" alt="Object_Storage_Configuration_4" src="https://github.com/user-attachments/assets/676fc4ba-57c8-401d-8966-58bccb111d4c" />
*Figure 3. Bucket “Test_Bucket” created*

---

## 2. Upload Objects

1. Inside the bucket, go to **Resources → Objects**  
2. Click **Upload**  
3. Drop files (text, image, etc.) or browse  
4. Upload completes and objects appear in list

<img width="1057" height="511" alt="Object_Storage_Configuration_6" src="https://github.com/user-attachments/assets/eaf06352-8cc0-4331-b5cb-28a68e82cc64" />
*Figure 4. Upload objects interface*

<img width="1227" height="373" alt="Object_Storage_Configuration_9" src="https://github.com/user-attachments/assets/f5528404-0261-404a-9802-9414fb16726b" />
*Figure 5. Objects listed inside bucket*

---

## 3. Create Pre-Authenticated Request (PAR)

1. Under **Resources → Pre-Authenticated Request**, click **Create PAR**  
2. Select **Target = Object**, choose the object, set expiration and access type (Read / Write)  
3. Click **Create**  
4. Copy and save the **PAR URL** (shown once, retain it)


<img width="1008" height="485" alt="Object_Storage_Configuration_10" src="https://github.com/user-attachments/assets/69902c6b-c961-4fbe-a8ee-060d6a09a7d7" />
*Figure 6. Create PAR screen*

<img width="690" height="419" alt="Object_Storage_Configuration_12" src="https://github.com/user-attachments/assets/d3ee3808-6ed0-4d9e-ade0-07c9c33f948b" />
*Figure 7. URL shown for the PAR*

5. Share this URL — the recipient can access the object per assigned permissions

---

## 4. Configure Lifecycle & Retention Rules

1. While Auto-Tiering is enabled by default, **disable it** if you want manual rules  
2. Go to **Resources → Lifecycle Policy Rules → Create Rule**  
3. After disabling auto-tiering, you can select actions like **Move to Infrequent Access** and set days  
4. Save the lifecycle rule

<img width="799" height="388" alt="Object_Storage_Configuration_16" src="https://github.com/user-attachments/assets/974af393-f653-49e8-8d0d-76e979ed3974" />
*Figure 8. Disable Auto-Tiering first*

<img width="1244" height="519" alt="Object_Storage_Configuration_19" src="https://github.com/user-attachments/assets/d3c5d1e0-5476-4516-accc-a20297bcf5ce" />
*Figure 9. Configure lifecycle rule*

5. For **Retention Rule**, go to **Resources → Retention Rules → Create** and set the retention period

<img width="1224" height="522" alt="Object_Storage_Configuration_28" src="https://github.com/user-attachments/assets/ce346fac-9da7-4981-8574-08f6dc2f3073" />
*Figure 10. Retention rule configuration*

---

## 5. Policies for Lifecycle Access

If you see **InsufficientServicePermissions** error when creating lifecycle rules:

1. ☰ → **Identity & Security → Policies → Create Policy**  
2. Add policy like:

```
Allow service objectstorage-<region> to manage object-family in compartment <CompartmentName>
```
3. Save the policy
4. Return to the bucket and reattempt lifecycle rule creation

<img width="963" height="421" alt="Object_Storage_Configuration_22" src="https://github.com/user-attachments/assets/c5612c79-c8e8-4e0c-a11e-332004fcb1ee" />
Figure 11. IAM policy setup for access

## ✅ Summary

In this lab, you learned to:

- Create an Object Storage bucket in OCI
- Upload objects (files, images) to the bucket
- Generate a Pre-Authenticated URL to access an object
- Configure Lifecycle & Retention rules, and disable Auto-Tiering
- Use IAM policies to grant Object Storage service rights for lifecycle management

This lab helps you build real-world backup, archival, data sharing, and lifecycle automation using OCI’s object storage features.
