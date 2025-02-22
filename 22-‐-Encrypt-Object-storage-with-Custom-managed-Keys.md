### Objective - Encrypt Object storage with Custom managed Keys

### 1. Go to Object Storage

Navigate to Burger Menu--> Storage--> Object storage & Archive storage


![22_Encrypt Object storage with Custom Keys_1](https://github.com/user-attachments/assets/e5482e24-a664-481b-9dfa-6c5cd692f6b4)


![22_Encrypt Object storage with Custom Keys_2](https://github.com/user-attachments/assets/b3c08a64-283e-4653-925c-1cfef5adc9a3)




### 2. Apply custom encryption keys

Apply custom encryption keys on the selected bucket


![22_Encrypt Object storage with Custom Keys_3](https://github.com/user-attachments/assets/8efa822e-0d8d-482a-939d-679f04780f9b)


![22_Encrypt Object storage with Custom Keys_4](https://github.com/user-attachments/assets/95b264f9-0f2b-45bd-8389-c579c9863bc6)


![22_Encrypt Object storage with Custom Keys_5](https://github.com/user-attachments/assets/0649cd78-95cf-469c-a4d2-07e762d15629)



### 3. Create Policy for Object Storage

We need to create a policy to resolve this error. Navigate to Burger Menu--> Identity & Security--> Identity--> Policies --> Create Policy

![22_Encrypt Object storage with Custom Keys_6](https://github.com/user-attachments/assets/20097a20-9e2e-4b68-ac58-f82d3a52c516)


![22_Encrypt Object storage with Custom Keys_7](https://github.com/user-attachments/assets/33ea5cf3-eb6d-478f-be0c-d06247242f5a)

  Use the policy defined below

  `Allow service objectstorage-us-ashburn-1 to use keys in compartment computecompartment`


![22_Encrypt Object storage with Custom Keys_8](https://github.com/user-attachments/assets/b66d45e5-5adc-4766-9d55-4f7a8f55e845)


Object Storage Policy is now created

![22_Encrypt Object storage with Custom Keys_9](https://github.com/user-attachments/assets/e97c76a3-66f1-4dbc-a3ad-fde41b6ac16c)



### 4. Reassign Custom Key to the selected bucket

![22_Encrypt Object storage with Custom Keys_10](https://github.com/user-attachments/assets/b4865875-bcb5-43d7-9401-18d17859d879)






