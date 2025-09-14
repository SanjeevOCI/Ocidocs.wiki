# Terraform – Create OCI VCN & Internet Gateway (Step-by-Step Guide)

This lab demonstrates how to create a Virtual Cloud Network (VCN) in Oracle Cloud Infrastructure (OCI) using Terraform and attach an Internet Gateway for public access.  

---

### **1. Go to the link --> https://docs.oracle.com/en-us/iaas/tools/terraform-provider-oci/6.31.0/docs/r/identity_compartment.html & search for "oci_core_vcn" to get the VCN creation template**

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
terraform {
  required_version = ">= 1.3.0"
  required_providers {
    oci = {
      source  = "oracle/oci"
      version = ">= 6.31.0"
    }
  }
}

provider "oci" {
  region = var.region
  # Authentication is typically via environment variables:
  # OCI_TENANCY_OCID, OCI_USER_OCID, OCI_FINGERPRINT, OCI_REGION, OCI_PRIVATE_KEY_PATH
}

resource "oci_core_vcn" "vcn" {
  compartment_id = var.compartment_id
  cidr_block     = var.vcn_cidr
  display_name   = var.vcn_display_name
  dns_label      = var.vcn_dns_label
}
```

#### **b. `variables.tf`**
```hcl
variable "compartment_id" {
  description = "OCID of the compartment where the VCN will be created"
  type        = string
}

variable "region" {
  description = "OCI region to deploy resources in"
  type        = string
  default     = "us-ashburn-1"
}

variable "vcn_cidr" {
  description = "CIDR block for the VCN"
  type        = string
  default     = "10.0.0.0/16"
}

variable "vcn_display_name" {
  description = "Display name for the VCN"
  type        = string
  default     = "example-vcn"
}

variable "vcn_dns_label" {
  description = "DNS label for the VCN (must be unique within tenancy and 15 chars max)"
  type        = string
  default     = "examplevcn"
}
```

#### **c. `outputs.tf`**
```hcl
output "vcn_id" {
  description = "OCID of the created VCN"
  value       = oci_core_vcn.vcn.id
}

output "vcn_cidr_block" {
  description = "CIDR block of the created VCN"
  value       = oci_core_vcn.vcn.cidr_block
}

output "vcn_state" {
  description = "Lifecycle state of the VCN"
  value       = oci_core_vcn.vcn.state
}
```

#### **d. (Optional) `terraform.tfvars`**
```hcl
compartment_id   = "ocid1.compartment.oc1..xxxxxxxxxxxxxxxxxxxxxxxxxxxx"
region           = "us-ashburn-1"
vcn_cidr         = "10.0.0.0/16"
vcn_display_name = "example-vcn"
vcn_dns_label    = "examplevcn"
```

---
