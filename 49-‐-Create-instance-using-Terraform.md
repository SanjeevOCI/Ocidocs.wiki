## Create instance using Terraform 


1. Select the Compute Instance to be used to create a new instance using Terraform 

![Create_Instances_Through_Terraform_1](https://github.com/user-attachments/assets/90217b83-de2a-474d-a962-192894781c5e)


2. Login to OCI Code Editor and create a folder "Terraform" --> Create a file "import.tf" inside the folder --> populate the file with the code below

import {
id = "ocid.virtual_circuit.oc1.phx.example"
to = oci_core_virtual_circuit.test_virtual_circuit
}

![Create_Instances_Through_Terraform_2](https://github.com/user-attachments/assets/bc36b05e-895c-4896-b1a9-7290f8450ad3)

![Create_Instances_Through_Terraform_3](https://github.com/user-attachments/assets/f99cec71-58d4-49c4-87af-b5f7f05856b7)

![Create_Instances_Through_Terraform_4](https://github.com/user-attachments/assets/1373e99a-681a-435b-a142-b0d03bf65dde)



3. Get the OCID & Name of the Instance, and update in import.tf

![Create_Instances_Through_Terraform_5](https://github.com/user-attachments/assets/a65e631a-1dbf-4ad3-a567-d0751d9d2bd0)

![Create_Instances_Through_Terraform_6](https://github.com/user-attachments/assets/2c3c8bf5-9786-4dd2-9595-fb0bfbbfcba0)



![Create_Instances_Through_Terraform_7](https://github.com/user-attachments/assets/2b8733a1-bd70-4500-8153-473404c193aa)

![Create_Instances_Through_Terraform_8](https://github.com/user-attachments/assets/72c28629-b1e8-4bb6-ac22-54f141ccbc18)

![Create_Instances_Through_Terraform_9](https://github.com/user-attachments/assets/ebabd19a-c9ce-4a40-8af9-edf03d4f0421)

![Create_Instances_Through_Terraform_10](https://github.com/user-attachments/assets/24ae3b3f-bf4e-45a3-9e88-20eeabf89578)

![Create_Instances_Through_Terraform_11](https://github.com/user-attachments/assets/0664f6f4-1b9e-4f0c-8a7d-f89ea9478a1d)

![Create_Instances_Through_Terraform_12](https://github.com/user-attachments/assets/b7389b49-b49d-41d1-a556-ac0edc4a175c)

![Create_Instances_Through_Terraform_13](https://github.com/user-attachments/assets/7d051562-97c4-4616-90d2-bf1af30af9a8)


![Create_Instances_Through_Terraform_14](https://github.com/user-attachments/assets/ff6d89f2-6194-4df2-ade1-a25a3e040bbc)

![Create_Instances_Through_Terraform_15](https://github.com/user-attachments/assets/aa0da7ed-eeae-4a79-8742-33e853afe68b)

![Create_Instances_Through_Terraform_16](https://github.com/user-attachments/assets/125631af-486e-40ce-a383-026931f07a44)

![Create_Instances_Through_Terraform_17](https://github.com/user-attachments/assets/1a8901db-bd2d-4469-8330-fe639e0f37f9)

![Create_Instances_Through_Terraform_18](https://github.com/user-attachments/assets/5a23e284-7837-4dcb-8ebf-72135c496865)

![Create_Instances_Through_Terraform_19](https://github.com/user-attachments/assets/6292e013-7789-49e1-8ca8-97a7ae4cdd0c)




