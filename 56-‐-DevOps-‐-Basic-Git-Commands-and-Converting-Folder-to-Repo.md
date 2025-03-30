![56_Devops_1](https://github.com/user-attachments/assets/42a35ffd-d2b2-4716-9828-887165aef0d0)

![56_Devops_2](https://github.com/user-attachments/assets/9f6ae19b-9413-4cef-8928-0e712b513738)

```
git --version
```

```
git init
```


![56_Devops_3](https://github.com/user-attachments/assets/de9b43cb-8a83-451f-973b-51f7ea1713e9)

### Now this folder has become a GIT repository. The files cannot be edited.

```
ls -lrhta
```

![56_Devops_4](https://github.com/user-attachments/assets/2573d9c8-fd6f-4325-85e4-6ac4174b481a)


```
git status
```
![56_Devops_5](https://github.com/user-attachments/assets/f3155001-8f58-4ddc-ba9d-c895ef8884c3)


```
git add .
```

```
git status
```
![56_Devops_6](https://github.com/user-attachments/assets/a6468513-b6c7-44a9-8fcc-6a586f847b62)

```
git commit -m "Script to create instance through terraform"
```
![56_Devops_7](https://github.com/user-attachments/assets/2d95b78d-4e5e-4f41-952a-597ea24e21b3)

```
git config --global user.email "sanjeev.sanjan@gmail.com"
```

```
git config --global user.name "Sanjeev"
```

```
git commit -m "Script to create instance through terraform"
```
![56_Devops_8](https://github.com/user-attachments/assets/23175cfd-07b6-4739-9d3d-821fdc1d17c3)

```
git status
```
![56_Devops_9](https://github.com/user-attachments/assets/d3c96584-2ea9-4a60-b31a-b66c554fd6d2)

```
vi Bastion_server_1.tf
```
![56_Devops_10](https://github.com/user-attachments/assets/c25ad9b7-c138-43be-bfd6-1ff978596ba1)

![56_Devops_11](https://github.com/user-attachments/assets/503d0534-f4d7-409e-99f1-ad0d576993af)

```
git status
```
![56_Devops_12](https://github.com/user-attachments/assets/36dccd6a-539d-47cf-8406-5508b869010d)

```
git add Bastion_server_1.tf
```

```
git status
```
![56_Devops_13](https://github.com/user-attachments/assets/3c370dbe-c4df-407e-89d0-c8b611174aec)

```
git commit -m "Script to create instance through terraform"
```

```
git status
```
![56_Devops_14](https://github.com/user-attachments/assets/a69e8549-567a-47fa-9002-913585b3964f)

```
git log --graph --oneline --all
```
![56_Devops_15](https://github.com/user-attachments/assets/cfaa2826-c6b2-4d40-954c-8bbb18e23897)


### Creating a Remote Repository in Oracle Cloud and connect with local

![56_Devops_20](https://github.com/user-attachments/assets/80380a52-9c2d-46f9-a66e-96c1b847427a)

![56_Devops_21](https://github.com/user-attachments/assets/90b24860-5556-4035-9b84-5a11d39658f8)

![56_Devops_22](https://github.com/user-attachments/assets/c6c4bbac-c1c6-4fdb-ad79-4cdc81e68764)

![56_Devops_23](https://github.com/user-attachments/assets/3b02abce-c13d-4094-9cda-0fc4f209a823)

![56_Devops_24](https://github.com/user-attachments/assets/d6d509a3-3627-489d-8c11-9c5509decbcf)

![56_Devops_25](https://github.com/user-attachments/assets/f0835127-70fb-40a7-8e7e-788f46d95273)

![56_Devops_26](https://github.com/user-attachments/assets/6665b759-6afc-43e6-b4cf-c13ac5aedb37)

![56_Devops_27](https://github.com/user-attachments/assets/5bd47507-b145-407b-9899-aded7e9a2542)

Copy the format for the host entry and create a config file in local

```
Host devops.scmservice.*.oci.oraclecloud.com
User sanjeev.sanjan@gmail.com@sanjeevthakur76
IdentityFile <PathToYourSSHPrivateKey>
```

```
mkdir .ssh
```
![56_Devops_28](https://github.com/user-attachments/assets/fb8465ae-fd51-482e-83e4-e16edac7b8e1)

```
vi config
```
![56_Devops_29](https://github.com/user-attachments/assets/fb736164-bae3-4c04-8343-e0170eef6c04)

![56_Devops_30](https://github.com/user-attachments/assets/a50310c9-f65c-48ff-987d-cc1984bf9cbd)


```
cat config
```
![56_Devops_31](https://github.com/user-attachments/assets/b7a6add9-920e-4601-a6f1-df077d1bd0ce)

Go to .ssh folder and create Private & Public Key

```
cd .ssh
```
```
ssh-keygen -t rsa -f $HOME/Test_Folder/.ssh/id-rsa -C 'sanjeev.sanjan@gmail.com'
```

![56_Devops_32](https://github.com/user-attachments/assets/ae4fad16-8154-4c6c-b347-a705ce13c8ee)


```
ssh-keygen -f ~/Test_Folder/.ssh/id-rsa.pub -e -m pkcs8
```

**Copy the public key using ALT-CTRL and use it to generate the API key as shown below**

![56_Devops_33](https://github.com/user-attachments/assets/53674c48-bb19-44c2-9e68-e80fd6f9b242)

![56_Devops_34](https://github.com/user-attachments/assets/55f8f5bf-a864-425f-a100-3d55d5baa0da)

![56_Devops_35](https://github.com/user-attachments/assets/6df07a9c-6d22-4453-9254-2474e383da4e)


**Now, we can use the above generated API Key to access the Remote Repository in Oracle Cloud from the local folder.**

Go to the Devops Project --> Code Repository

![56_Devops_36](https://github.com/user-attachments/assets/8e0e0c68-825d-40fd-9f87-7cbed524e3c8)

![56_Devops_37](https://github.com/user-attachments/assets/97ffbfb3-e2c1-497f-8c6b-a925dedbde2c)

![56_Devops_38](https://github.com/user-attachments/assets/070d42e3-e59f-400e-9280-1f4492234569)

![56_Devops_39](https://github.com/user-attachments/assets/9f491144-352b-44d7-a7f3-3b853a8e0b5a)

![56_Devops_40](https://github.com/user-attachments/assets/08ac710c-1d6d-4487-8b6c-8292f5557a9e)

![56_Devops_41](https://github.com/user-attachments/assets/8a83ede3-ba50-4ea9-b1ba-8252c0b85a5c)

![56_Devops_42](https://github.com/user-attachments/assets/36c13427-a089-4ef1-90f0-490ffa5a536a)

![56_Devops_43](https://github.com/user-attachments/assets/08ea88d5-5762-498b-9b3c-e3f5e4a0112e)

![56_Devops_44](https://github.com/user-attachments/assets/8530eb18-67d2-4de9-8e56-cff1e71fe64e)

![56_Devops_45](https://github.com/user-attachments/assets/63f7828d-3d76-4c34-81c9-e6956933d2fd)

The above config file will use the id_rsa file to connect to the Remote repository

![56_Devops_46](https://github.com/user-attachments/assets/f18ed779-3de3-4ad4-9ff3-5be17884f5ee)

![56_Devops_47](https://github.com/user-attachments/assets/65098205-78c0-49cd-8565-a362a2d3a819)

![56_Devops_48](https://github.com/user-attachments/assets/0dddc7b8-f175-41d6-8332-4b6c2ae026b8)

![56_Devops_49](https://github.com/user-attachments/assets/51135f50-f2b0-4db7-8e6f-1ed3639759ea)

![56_Devops_50](https://github.com/user-attachments/assets/3ca6a089-116d-4f78-aa07-14884981e57c)
