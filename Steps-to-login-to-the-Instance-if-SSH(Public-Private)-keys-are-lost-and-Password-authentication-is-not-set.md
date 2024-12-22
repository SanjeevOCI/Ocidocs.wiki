# Steps to login to the Instance if SSH(Public/Private) keys are lost and Password authentication is not set.

There are 2 solutions to address the instance login issue:

1) If the problematic instance (Instance 1) is in the same subnet (part of same VCN) as another healthy instance (Instance 2), then we can use the healthy instance to reach the problematic instance.

2) If problematic instance is not connected to any other instance, we need to use the Cloud Shell feature.

**Note**:- The recommended solution is to use the Cloud Shell feature


## 1. Using Cloud Shell feature to connect to the problematic instance.



Login to Instance and click on Cloud Shell


1. Navigate to Burger Menu --> Compute --> Instances --> Select the Instance --> Click on Cloud Shell


![01_Instance_Created](https://github.com/user-attachments/assets/ea34550c-97ef-4a14-9d96-41e83c21b2a1)

![02_Instance_Created_2](https://github.com/user-attachments/assets/90c7c534-716d-4c87-b7a7-7b5f95a250a3)

![03_CloudShell_Access_1](https://github.com/user-attachments/assets/09423aa4-9040-453c-9520-7ac5d98459f7)

![04_CloudShell_Access_2](https://github.com/user-attachments/assets/73de2566-db9e-4254-a50f-4e933b318582)

![05_CloudShell_Access_3](https://github.com/user-attachments/assets/ddc30fd0-e193-4a1e-833f-b0670af0b45e)

![05_Create Console Connection](https://github.com/user-attachments/assets/0c66f84d-eabb-4f0d-90cd-c3bbed498c01)

![06_Create Console Connection_1](https://github.com/user-attachments/assets/5be7479e-22c1-42ba-ae4c-ba6402c89e29)

![07_Create Console Connection_2](https://github.com/user-attachments/assets/37a32a7d-1b2f-4973-a319-bdccf0e1614d)

![08_Create Console Connection_3](https://github.com/user-attachments/assets/c0d8f7c8-b586-4bfa-8bce-bdabd7aafae5)

![09_Create Console Connection_4](https://github.com/user-attachments/assets/cbf095b3-9e51-4e68-a434-0c67dff54255)

![10_Create Console Connection_5](https://github.com/user-attachments/assets/660f312d-63bd-4f0a-a999-fcee6b6afaf0)

![11_Create Console Connection_6](https://github.com/user-attachments/assets/64975f2a-6ff2-4626-ab86-fd882e094fad)

![12_Create Console Connection_7](https://github.com/user-attachments/assets/f0565647-fa05-4178-b618-49a07a1ef712)

![13_Create Console Connection_8](https://github.com/user-attachments/assets/f37466b3-7c7d-4967-b7c0-e981265d95d3)

![14_Create Console Connection_9](https://github.com/user-attachments/assets/644aa2ae-abde-42cb-8c32-286c6fe7919a)

![15_Create Console Connection_10](https://github.com/user-attachments/assets/7a960b83-9089-4c27-a793-568950752296)

![16_Create Console Connection_11](https://github.com/user-attachments/assets/1504c2ea-ff4e-4d67-9274-7db4f1b8bf7d)

![17_Create Console Connection_12](https://github.com/user-attachments/assets/066c00e2-f8e7-4bb2-acf3-ef312de4c789)

![18_Create Console Connection_13](https://github.com/user-attachments/assets/b1dd0aa2-b114-437d-9b70-6d5e76d33589)

![19_Create Console Connection_14](https://github.com/user-attachments/assets/70dc31a1-0697-4f6e-b8dd-3cbf8c5845df)

![20_Create Console Connection_15](https://github.com/user-attachments/assets/bca82158-ca02-49e5-ad9e-0ba5e4597fe3)

![21_Create Console Connection_16](https://github.com/user-attachments/assets/e38284d1-59f8-4016-899e-ee1cf75300a2)

![22_Create Console Connection_17](https://github.com/user-attachments/assets/42896de9-be07-4392-b7f6-80e1d97d3aea)

![23_Create Console Connection_18](https://github.com/user-attachments/assets/004d33c8-9b7c-4a49-9ad1-3254e3a9cd7f)

![24_Create Console Connection_19](https://github.com/user-attachments/assets/de75df34-9bf9-4e54-981a-16a39a28aa9e)

![25_Create Console Connection_20](https://github.com/user-attachments/assets/b9a19d63-25f4-4b29-b84c-e431db8b3ac5)

![26_Create Console Connection_21](https://github.com/user-attachments/assets/3b5f7f13-c4f7-42ee-9590-7119bd4c308f)

----------------------------------------------------------------------------------------------------------------------

## 2. Using a healthy instance in the same subnet to reach the problematic instance.






   