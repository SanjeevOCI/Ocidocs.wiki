Objective :- From JumpServer (public subnet), we need to reach to ApplicationServer1(private subnet). Also Ping and telnet operations should be working.

![31_Configure Bidirectional traffic connectivity_01](https://github.com/user-attachments/assets/455834f4-82ed-4e9a-a672-d82dab7897f2)

![31_Configure Bidirectional traffic connectivity_1](https://github.com/user-attachments/assets/687a1d80-1d9d-48cb-8c95-0228a3caef52)


1. In order to reach Instance in Private N/W from Instance in Public N/W, we need to configure security list in Private N/W as follows
  
a) Allow Public Cider on Port 22 for telnet(TCP protocol) operations
b) Allow Public Cider ping(ICMP) protocol.

![31_Configure Bidirectional traffic connectivity_2](https://github.com/user-attachments/assets/6a308a44-af8d-4d10-8121-c4d298d8d3af)

![31_Configure Bidirectional traffic connectivity_3](https://github.com/user-attachments/assets/af214677-cd55-4e01-aa1f-86c0d5472f5e)

![31_Configure Bidirectional traffic connectivity_4](https://github.com/user-attachments/assets/1efdb177-4247-451b-b1ce-43d3902f41b6)

![31_Configure Bidirectional traffic connectivity_5](https://github.com/user-attachments/assets/fc5a930d-916f-481a-b88f-f3ae0767d6a1)

![31_Configure Bidirectional traffic connectivity_6](https://github.com/user-attachments/assets/ebe49219-37b2-478b-abff-d4940436a49a)

![31_Configure Bidirectional traffic connectivity_7](https://github.com/user-attachments/assets/6dc8bd7d-1870-4847-87b8-e247dd2bae46)

![31_Configure Bidirectional traffic connectivity_8](https://github.com/user-attachments/assets/720aa991-bd0e-44ec-9d83-8d03867658d1)








