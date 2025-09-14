This lab demonstrates how to create a Virtual Cloud Network (VCN) in Oracle Cloud Infrastructure (OCI) using Terraform and attach an Internet Gateway for public access.

---

### **1. Get the VCN Creation Template**

Go to [Terraform Provider OCI Docs](https://docs.oracle.com/en-us/iaas/tools/terraform-provider-oci/6.31.0/docs/r/identity_compartment.html)  
and search for **oci_core_vcn** to get the VCN creation template.

---


![55_Terraform_OCI VCN_Internet Gateway_1](https://github.com/user-attachments/assets/81e59bc1-a135-457b-a62f-e79e4df28e91)

![55_Terraform_OCI VCN_Internet Gateway_2](https://github.com/user-attachments/assets/940f3402-5bf5-47b8-8bb8-6443306b1414)

---

### **2. Navigate to Code Editor**

![55_Terraform_OCI VCN_Internet Gateway_3](https://github.com/user-attachments/assets/871fe1a1-b1d0-4296-a0cf-297ed07b0827)

---

### **3. Write Terraform Code to Create a VCN**
Create a new directory for your Terraform project and add the following files:

#### **a. `main.tf`**
```hcl
provider "oci" {
  region = "us-ashburn-1" // Replace with your desired region
}

resource "oci_core_vcn" "example_vcn" {
  cidr_block     = "10.0.0.0/16"
  display_name   = "example-vcn"
  compartment_id = "ocid1.compartment.oc1..exampleuniqueID" // Replace with your compartment OCID
  dns_label      = "examplevcn"
}
```

![55_Terraform_OCI VCN_Internet Gateway_4](https://github.com/user-attachments/assets/b21efe21-11ec-42b5-8cf2-712a2f3c8296)

![55_Terraform_OCI VCN_Internet Gateway_5](https://github.com/user-attachments/assets/44f2cd82-f47e-4f42-9c9f-8b381827d145)

![55_Terraform_OCI VCN_Internet Gateway_6](https://github.com/user-attachments/assets/5582d094-c0cb-4ca5-8002-37c82232f199)


#### **b. `variables.tf` (Optional)**
Define variables for reusability:
```hcl
variable "compartment_id" {
  description = "The OCID of the compartment where the VCN will be created"
  type        = string
}

variable "region" {
  description = "The OCI region"
  type        = string
  default     = "us-ashburn-1"
}

variable "vcn_cidr" {
  description = "The CIDR block for the VCN"
  type        = string
  default     = "10.0.0.0/16"
}
```
![55_Terraform_OCI VCN_Internet Gateway_7](https://github.com/user-attachments/assets/abc5ab01-ee01-491d-a205-27d53f48e4cc)

![55_Terraform_OCI VCN_Internet Gateway_8](https://github.com/user-attachments/assets/8a06d06d-d7a6-44f8-a21f-95bff40434a3)



#### **c. `outputs.tf`**
Output the VCN details after creation:
```hcl
output "vcn_id" {
  value = oci_core_vcn.example_vcn.id
}

output "vcn_cidr_block" {
  value = oci_core_vcn.example_vcn.cidr_block
}
```

![55_Terraform_OCI VCN_Internet Gateway_9](https://github.com/user-attachments/assets/08e2dc6f-91b7-4bd2-a08c-6001027f0191)

![55_Terraform_OCI VCN_Internet Gateway_10](https://github.com/user-attachments/assets/5247d6fe-e90e-4c40-966a-98b2bfbfb3af)

![55_Terraform_OCI VCN_Internet Gateway_11](https://github.com/user-attachments/assets/00b70590-79a7-4188-96ae-968305f328b9)


---

### **4. Initialize Terraform**
Run the following commands in your terminal from the project directory:

1. **Initialize Terraform**:
   ```bash
   terraform init
   ```

![55_Terraform_OCI VCN_Internet Gateway_12](https://github.com/user-attachments/assets/f79e81f8-13b3-4641-b52b-3470c76b28ed)

![55_Terraform_OCI VCN_Internet Gateway_13](https://github.com/user-attachments/assets/8309c208-4cb9-4be5-8faf-af44209a3c96)

![55_Terraform_OCI VCN_Internet Gateway_14](https://github.com/user-attachments/assets/a7cea2e1-7c32-4011-b63f-d9dc3145e770)

![55_Terraform_OCI VCN_Internet Gateway_15](https://github.com/user-attachments/assets/8caef3b6-71da-465a-ad82-190b2baf206b)


2. **Validate the Configuration**:
   ```bash
   terraform validate
   ```

3. **Preview the Changes**:
   ```bash
   terraform plan -var="compartment_id=<your_compartment_ocid>"
   ```

4. **Apply the Configuration**:
   ```bash
   terraform apply -var="compartment_id=<your_compartment_ocid>"
   ```

![55_Terraform_OCI VCN_Internet Gateway_17](https://github.com/user-attachments/assets/3aef248c-eaaa-4ed8-8ae9-7714028bfa4e)

![55_Terraform_OCI VCN_Internet Gateway_18](https://github.com/user-attachments/assets/95366c85-6aee-4952-a588-04f874c9dc43)

![55_Terraform_OCI VCN_Internet Gateway_19](https://github.com/user-attachments/assets/0e37ddca-76d6-4db7-9a00-12347640dece)

---

### **5. Verify the VCN**
After applying the configuration, you can:
- Check the output in the terminal for the VCN ID and CIDR block.
- Log in to the OCI Console and navigate to **Networking > Virtual Cloud Networks** to verify the VCN.

![55_Terraform_OCI VCN_Internet Gateway_25](https://github.com/user-attachments/assets/8eeb30bf-67f2-465f-9c3b-8bcc016b49aa)

---

### **6. Clean Up (Optional)**
To delete the VCN and associated resources:
```bash
terraform destroy -var="compartment_id=<your_compartment_ocid>"
```

---

Let me know if you need further assistance!