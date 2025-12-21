# OCI Code Editor and CLI Utility Guide

This guide walks through how to use the **Oracle Cloud Infrastructure (OCI) Code Editor** and basic **OCI CLI commands** from within the Code Editor environment. You’ll learn how to launch the Code Editor, create and edit files, run shell scripts, and execute OCI CLI commands—all from within the browser-based IDE.

OCI Code Editor provides an in-console editing environment tightly integrated with Cloud Shell, Git, and OCI services, helping developers and cloud engineers make quick code changes without switching tools.

---

## Prerequisites

Before starting this lab, ensure:

- You have access to the OCI Console
- Your user has IAM permissions for Code Editor and Cloud Shell
- You understand basic CLI and shell scripting

The Code Editor uses the same IAM policies as Cloud Shell. For Cloud Shell access, policies must allow compartment inspection.

---

### 1. Navigate to Code Editor

Navigate to Developer Tools --> Code Editor


![OCI_Code_Editor_Overview_1](https://github.com/user-attachments/assets/ef3ccf97-287b-49a4-9ee9-040a36cc14d4)


![OCI_Code_Editor_Overview_2](https://github.com/user-attachments/assets/45363a8a-2a04-4899-8931-37b130bb4b75)




### 2. Create New Folder & shell script

Click on Explorer on the Left side --> Create a Folder "Test_Folder" --> Inside folder, create a shell script - TestScript.sh --> Add shell script code and save.


![OCI_Code_Editor_Overview_3](https://github.com/user-attachments/assets/91b95d2d-3b17-4c2a-b082-54665873ec73)


![OCI_Code_Editor_Overview_4](https://github.com/user-attachments/assets/a0a9d8ad-c542-474e-a272-716c387faa5a)


![OCI_Code_Editor_Overview_5](https://github.com/user-attachments/assets/904ce128-c5c1-4d91-a631-e6eceefa754c)


![OCI_Code_Editor_Overview_6](https://github.com/user-attachments/assets/ba93107f-6872-48fd-8c55-2e32955a0e60)




### 3. Run the shell script code.

Right-Click on the TestScript.sh --> Select "Open in Integrated Terminal" Create a Folder --> Run the shell script code.

![OCI_Code_Editor_Overview_7](https://github.com/user-attachments/assets/49c3ab37-a31e-4ded-9075-bc13aaa272a1)


![OCI_Code_Editor_Overview_8](https://github.com/user-attachments/assets/010c0f2d-26f5-4536-a1df-01207f4c7c86)




### 4. Run the OCI CLI commands

Run the OCI CLI commands

a) Get OCI CLI Version

     `oci cli -v`

b) OCI CLI command to get Instance details of Application-Server-1 using OCID instance

![OCI_Code_Editor_Overview_9](https://github.com/user-attachments/assets/db23e4a6-3d09-4f02-aea7-611c653b26fc)

     `oci compute instance get --instance-id ocid1.instance.oc1.iad.anuwcljsdal6jricawmf33prlow3g57dgs7ewxdqqzc75bqssdgj4ppebulq`

![OCI_Code_Editor_Overview_10](https://github.com/user-attachments/assets/9d523c77-46ec-4b49-a94c-97cf59f6af37)

![OCI_Code_Editor_Overview_11](https://github.com/user-attachments/assets/548a1e98-3a85-4636-a614-b500d49d9691)




