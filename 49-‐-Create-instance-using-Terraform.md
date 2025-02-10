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




