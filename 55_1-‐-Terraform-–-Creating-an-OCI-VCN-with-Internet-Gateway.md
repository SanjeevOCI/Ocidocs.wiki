# Terraform – Create OCI VCN & Internet Gateway (Step-by-Step Guide)

This lab demonstrates how to create a Virtual Cloud Network (VCN) in Oracle Cloud Infrastructure (OCI) using Terraform and attach an Internet Gateway for public access.

---

## 1. Get the VCN Creation Template

Go to [Terraform Provider OCI Docs](https://docs.oracle.com/en-us/iaas/tools/terraform-provider-oci/6.31.0/docs/r/identity_compartment.html)  
and search for **oci_core_vcn** to get the VCN creation template.

---

## 2. Navigate to Code Editor

Open your preferred code editor to create the Terraform files.

---

## 3. Write Terraform Code to Create a VCN

### a. `main.tf`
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

---

### b. `variables.tf` (Optional)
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

---

### c. `outputs.tf`
```hcl
output "vcn_id" {
  value = oci_core_vcn.example_vcn.id
}

output "vcn_cidr_block" {
  value = oci_core_vcn.example_vcn.cidr_block
}
```

---

## 4. Initialize Terraform

Run the following commands from your project directory:

### a. Initialize Terraform
```bash
terraform init
```

### b. Validate the Configuration
```bash
terraform validate
```

### c. Preview the Changes
```bash
terraform plan -var="compartment_id=<your_compartment_ocid>"
```

### d. Apply the Configuration
```bash
terraform apply -var="compartment_id=<your_compartment_ocid>"
```

---

## 5. Verify the VCN

- Check the Terraform output for **VCN ID** and **CIDR block**.  
- Log in to OCI Console → **Networking → Virtual Cloud Networks** to confirm the VCN creation.

---

## 6. Clean Up (Optional)

To remove the VCN and associated resources:
```bash
terraform destroy -var="compartment_id=<your_compartment_ocid>"
```

---

✅ **Suggested Wiki Page Title:**  
Terraform – Create OCI VCN & Internet Gateway (Illustrated Guide)
