
1. Go to the link --> https://docs.oracle.com/en-us/iaas/tools/terraform-provider-oci/6.31.0/docs/r/identity_compartment.html & search for "oci_core_vcn" to get the VCN creation template


![55_Terraform_OCI VCN_Internet Gateway_1](https://github.com/user-attachments/assets/81e59bc1-a135-457b-a62f-e79e4df28e91)

![55_Terraform_OCI VCN_Internet Gateway_2](https://github.com/user-attachments/assets/940f3402-5bf5-47b8-8bb8-6443306b1414)


2. Navigate to Code Editor

SanjeevOCI: steps to create a VCN in OCI through code editor

GitHub Copilot: To create a Virtual Cloud Network (VCN) in Oracle Cloud Infrastructure (OCI) using a code editor, you can use **Terraform**. Below are the steps to achieve this:

---

### **1. Install Prerequisites**
- **Terraform**: Download and install Terraform from [Terraform's official website](https://www.terraform.io/downloads).
- **OCI CLI**: Install the OCI CLI for authentication and configuration.
- **OCI Provider**: Terraform uses the OCI provider to interact with OCI resources.

---

### **2. Configure OCI Authentication**
Set up your OCI credentials:
1. Generate an API key in the OCI Console.
2. Configure the `~/.oci/config` file with your tenancy, user, region, and API key details.

Example `~/.oci/config`:
```
[DEFAULT]
user=ocid1.user.oc1..exampleuniqueID
fingerprint=20:3b:97:13:55:1c:example:fingerprint
key_file=/path/to/oci_api_key.pem
tenancy=ocid1.tenancy.oc1..exampleuniqueID
region=us-ashburn-1
```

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

---

### **4. Initialize Terraform**
Run the following commands in your terminal from the project directory:

1. **Initialize Terraform**:
   ```bash
   terraform init
   ```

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

---

### **5. Verify the VCN**
After applying the configuration, you can:
- Check the output in the terminal for the VCN ID and CIDR block.
- Log in to the OCI Console and navigate to **Networking > Virtual Cloud Networks** to verify the VCN.

---

### **6. Clean Up (Optional)**
To delete the VCN and associated resources:
```bash
terraform destroy -var="compartment_id=<your_compartment_ocid>"
```

---

Let me know if you need further assistance!