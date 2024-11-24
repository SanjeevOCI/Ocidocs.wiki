# Use Case 1 - Unable to see Subnets(Public and Private) after VNC creation

![image](https://github.com/user-attachments/assets/c1289d7f-895e-453c-8ce4-6a4c7cf10765)

## Root Cause :- VCN was created in the incorrect compartment

## Solution :- Old VCN deleted. Created New VCN in the correct compartment - NetworkCompartment. Both Subnets(Public and Private) are now visible after VNC creation

![image](https://github.com/user-attachments/assets/6529d070-6d37-4859-8a30-f3700b0dd55e)

======================================================================================================================

# Use Case 2 - Unable to connect to Instance using SSH during instance creation

![image](https://github.com/user-attachments/assets/7b2fe21d-8200-4e38-a4d0-e92034a0e57c)


## Root Cause :- Private SSH key was not saved during instance creation

## Solution :- Downloaded both Public and Private SSH keys. I was able to successfully create the compute instance.

![image](https://github.com/user-attachments/assets/f3adad0c-b6bd-4714-bd48-22e7d2b92380)

