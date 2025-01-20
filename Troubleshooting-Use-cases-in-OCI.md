# 1) Compute Instance

### 1. Unable to connect to Instance using SSH

Issue :- Unable to connect to Instance using SSH during instance creation

![image](https://github.com/user-attachments/assets/7b2fe21d-8200-4e38-a4d0-e92034a0e57c)


Root Cause :- Private SSH key was not saved during instance creation

Solution :- Downloaded both Public and Private SSH keys. I was able to successfully create the compute instance.

![image](https://github.com/user-attachments/assets/f3adad0c-b6bd-4714-bd48-22e7d2b92380)


### 2. "Out of capacity" error for a specific shape

Issue :- "Out of capacity" error for a specific shape in the selected Availability domain and the fault domain, during instance creation

![image](https://github.com/user-attachments/assets/73578146-3f79-4ee0-bf71-05dbabe57967)


Root Cause :- There is not enough capacity for the listed shape in the selected Availability domain and the fault domain

Solution :- As suggested in the error message, created the instance without specifying a fault domain



### 3. "Target is busy" error while unmounting mounted volume

Issue :- "Target is busy" error is coming while trying to unmount a mounted volume in the server

![Mounted Volume](https://github.com/user-attachments/assets/9b97773a-4fad-40c1-adc9-f755739fbc7d)

![Target is Busy Error](https://github.com/user-attachments/assets/0fda398a-259a-4966-abd3-86e9d868e602)


Root Cause :- There is a process id attached to the mounted volume, which is preventing it from getting unmounted.

Solution :- The process id needs to be deleted after confirmation from the application team. Once deleted, the mount volume can be unmounted

![Mounted_Volume_unmounted](https://github.com/user-attachments/assets/95c63027-35ff-4401-9120-a25ef42f0999)



### 4. Root login failed post Boot volume attachment to New Instance

Issue :- Unable to login to Root user with password, after attaching the Boot volume to the New Instance

Root Cause :- In /etc/ssh/sshd_config file, PasswordAuthentication parameter is set to **No**

Solution :- In /etc/ssh/sshd_config file, set "**PasswordAuthentication yes**". After that, login to Root user with password is successful.

![PasswordAuthentication_set_to_No](https://github.com/user-attachments/assets/9980d157-5912-4b73-88dc-8d144c4c7816)



### 4. Unable to login to New Instance as SSH keys lost

Issue :- Unable to login to Root user with password, after attaching the Boot volume to the New Instance

Root Cause :- In /etc/ssh/sshd_config file, PasswordAuthentication parameter is set to **No**

Solution :- In /etc/ssh/sshd_config file, set "**PasswordAuthentication yes**". After that, login to Root user with password is successful.

![PasswordAuthentication_set_to_No](https://github.com/user-attachments/assets/9980d157-5912-4b73-88dc-8d144c4c7816)

=================================================================================

# 2) VCN

### 1. Unable to see Subnets after VNC creation

Issue :- Unable to see Subnets(Public and Private) after VNC creation

![image](https://github.com/user-attachments/assets/c1289d7f-895e-453c-8ce4-6a4c7cf10765)

Root Cause :- VCN was created in the incorrect compartment

Solution :- Old VCN deleted. Created New VCN in the correct compartment - NetworkCompartment. Both Subnets(Public and Private) are now visible after VNC creation

![image](https://github.com/user-attachments/assets/6529d070-6d37-4859-8a30-f3700b0dd55e)

=================================================================================


### 5. Getting Connection timed out when connecting to any instance through Putty.

Root Cause :- In the Security List for the VCN, Ingress rule was set for the Old IP of the user system

Solution :- Update the Ingress rule with the current IP of the user system


![Connection_Timed_Out_Putty](https://github.com/user-attachments/assets/7bdb0429-f7c4-41a5-976c-b3fb02885eff)




