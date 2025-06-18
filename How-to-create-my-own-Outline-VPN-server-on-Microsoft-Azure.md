This wiki shows how you can create an Outline VPN server using a Microsoft Azure account. Some companies give their employees a $150 monthly credit through Microsoft Azure so that their employees get familiar with the new technologies introduced by Azure and enhance their knowledge.
Microsoft Azure is among the highest quality cloud technologies including the VPN servers built on its servers. They hardly get detected by the Iranian authorities and your friends and family will thank you big time if you make VPN servers on Azure for them.

Please be patient as there are many steps involved and if you are doing it for the first time, it might take 20 minutes or more to do all the steps.

1. Go to [portal.azure.com](portal.azure.com) and log in using your personal email account if you are a Microsoft employee. If you work for other companies, you might need to use your work email account. Click on the bell icon in the top ribbon on the webpage to make sure you have $150/mo credit.
![image](https://github.com/emohandesi/vpn/assets/76447346/3a09228a-7c31-41ce-a72c-9bdabd59b70b)

2. Create a resource.
![image](https://github.com/emohandesi/vpn/assets/76447346/9b60a72f-b942-4ba1-98f6-98d3e8b53949)

3. Type Ubuntu in the search box and press enter.
![image](https://github.com/emohandesi/vpn/assets/76447346/8592d271-473b-415a-a064-84b7a12c6258)

4. Pick one of the latest Ubuntu Minimal releases. Non-minimal servers might need some changes before you can install Outline on them.
![image](https://github.com/emohandesi/vpn/assets/76447346/537529e1-b26b-4724-8e8d-ebe543193491)

5. Pick the appropriate subscription. You can view your subscription by clicking on the bell button on the upper ribbon of the webpage.
![image](https://github.com/emohandesi/vpn/assets/76447346/05d11a20-6694-497a-ab57-31e5dd44f936)

6. Create a resource group.
![image](https://github.com/emohandesi/vpn/assets/76447346/a921c054-60a9-4824-bd82-8de7c52ec2db)

7. Type in a machine name and select a region.
![image](https://github.com/emohandesi/vpn/assets/76447346/e16ab66c-a6d5-40f0-b4f3-15de34d9aa9d)

8. Select see all sizes.

![image](https://github.com/emohandesi/vpn/assets/76447346/f84520fc-e4a0-40cc-a40d-ea5e20db3ea7)

9. Sort them by Cost/Month.
![image](https://github.com/emohandesi/vpn/assets/76447346/39e3c5c3-e4e2-4d8a-9f9e-d505b38d3b00)

10. Select `B1s`. You do not need a fancy machine to run a VPN server. A VPN server uses virtually no CPU or RAM resources. CPU and RAM usage are usually minimal in a VPN machine. I recommend at least 1 GB of RAM in Azure. Pretty much every where else you can set up a server in a 0.5 GB RAM server, but not in Azure! :(
![image](https://github.com/emohandesi/vpn/assets/76447346/35b9f6b5-df99-45e5-83e7-c3065922ff45)

11. Select Password for authentication type and type a username/password. Alternatively, you can select `SSH public key` if you have a public key or you want to create one. It is way more convenient, by the way.
![image](https://github.com/emohandesi/vpn/assets/76447346/a56e2118-a0e4-42f0-8758-3df132e8b57e)

12. Click on the `Management` tab.
13. Disable Auto-shutdown.
![image](https://github.com/emohandesi/vpn/assets/76447346/a76e1113-2374-4194-a7e1-8601c5830f16)

14. Go to the `Review + create` tab and click on `Create` button.
![image](https://github.com/emohandesi/vpn/assets/76447346/40775186-db0e-47c9-9dab-a62f937b84a3)

15. Wait a few minutes for the instance to be deployed. While it is being deployed, follow these steps.
16. Go to [https://getoutline.org/get-started/#step-1](https://getoutline.org/get-started/#step-1) and download Outline Manager for the platform you use.

17. Install Outline on your machine.
18. Return to the Azure Portal tab and Click on `Go to Resource`.
![image](https://github.com/emohandesi/vpn/assets/76447346/33e657d9-029b-41b4-977d-b9dde970bd11)

19. Copy the public IP of your machine.
![image](https://github.com/emohandesi/vpn/assets/76447346/5fb99ac8-8201-424d-afb1-d8adeba9208e)

20. Open `cmd` and SSH to your machine. Please note that the IP address of your server is different. Here we have used the IP address shown in the image above.
```
ssh azureuser@20.174.160.112
The authenticity of host '20.174.160.112 (20.174.160.112)' can't be established.
ECDSA key fingerprint is SHA256:tPu+U/hrV/b0h64O9cxosgVE857M11fde4XNiHO4eFU.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '20.174.160.112' (ECDSA) to the list of known hosts.
[azureuser@20.174.160.112](mailto:azureuser@20.174.160.112)'s password:
Welcome to Ubuntu 23.10 (GNU/Linux 6.5.0-1016-azure x86_64)
 
 * Documentation:  [https://help.ubuntu.com](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Furldefense.com%2Fv3%2F__https%3A%2F%2Fhelp.ubuntu.com__%3B!!JmPEgBY0HMszNaDT!sg_vbksbptMosNFFpkFbZ_R2euQEJlobHpWIPrtQEqhSmZ__fFSTOnMzO8C_jaR5aPohKQkBZbDDE2sHB6ja1MjrKbaKgQ%24&data=05%7C02%7Cehsan.mohandesi%40wsu.edu%7Ca99fbc1c12ed4936185108dc413d122e%7Cb52be471f7f147b4a8790c799bb53db5%7C0%7C0%7C638456977816970370%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=gyxltQnLu4nxcAIqEIfp0pSivW6n28W%2F0HF%2Fk2Mrdi8%3D&reserved=0)
 * Management:     [https://landscape.canonical.com](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Furldefense.com%2Fv3%2F__https%3A%2F%2Flandscape.canonical.com__%3B!!JmPEgBY0HMszNaDT!sg_vbksbptMosNFFpkFbZ_R2euQEJlobHpWIPrtQEqhSmZ__fFSTOnMzO8C_jaR5aPohKQkBZbDDE2sHB6ja1Mi_Ow1Fdw%24&data=05%7C02%7Cehsan.mohandesi%40wsu.edu%7Ca99fbc1c12ed4936185108dc413d122e%7Cb52be471f7f147b4a8790c799bb53db5%7C0%7C0%7C638456977816976005%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=8r12%2BhByRIFl90yRasABgrwIp3JmPPnR16bqSnK15pY%3D&reserved=0)
 * Support:        [https://ubuntu.com/pro](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Furldefense.com%2Fv3%2F__https%3A%2F%2Fubuntu.com%2Fpro__%3B!!JmPEgBY0HMszNaDT!sg_vbksbptMosNFFpkFbZ_R2euQEJlobHpWIPrtQEqhSmZ__fFSTOnMzO8C_jaR5aPohKQkBZbDDE2sHB6ja1MgKMgLpSA%24&data=05%7C02%7Cehsan.mohandesi%40wsu.edu%7Ca99fbc1c12ed4936185108dc413d122e%7Cb52be471f7f147b4a8790c799bb53db5%7C0%7C0%7C638456977816980755%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=TXmXmnNNGYj5pq%2FUjpKq9601dYndK1E33dc%2FDpprcoE%3D&reserved=0)
 
  System information as of Sat Mar  9 21:42:57 UTC 2024
 
  System load:  0.02              Processes:             106
  Usage of /:   5.1% of 28.02GB   Users logged in:       0
  Memory usage: 77%               IPv4 address for eth0: 10.0.0.4
  Swap usage:   0%
 
0 updates can be applied immediately.
 
 
 
The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.
 
Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.
 
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.
 
azureuser@machine1:~$ 
```
21. Run the following.
```
sudo apt update
Sudo apt install tmux
```
22. Run `tmux` on the machine so that the output is kept there when you log off.
```
azureuser@machine1:~$ tmux
```
23. Open Outline-Manger by typing outline in the Windows search box. Then, accept the terms of service.
24. Click on Set up Outline anywhere.
![image](https://github.com/emohandesi/vpn/assets/76447346/cd532006-411b-47d6-9293-fa4e9e04082f)

25. Copy the installation script, paste it into the Linux terminal you already have open, and press enter to run it.
```
sudo bash -c "$(wget -qO- https://raw.githubusercontent.com/Jigsaw-Code/outline-server/master/src/server_manager/install_scripts/install_server.sh)"
```
26. Type `y` when it asks to install docker. The installation takes a few minutes. Please be patient.
27. The following shows a sample output of an installed server.
```
azureuser@machine5:~$ sudo bash -c "$(wget -qO- https://raw.githubusercontent.com/Jigsaw-Code/outline-server/master/src/server_manager/install_scripts/install_server.sh)"
> Verifying that Docker is installed .......... NOT INSTALLED
> Would you like to install Docker? This will run 'curl https://get.docker.com/ | sh'. [Y/n] y
> Installing Docker ........................... OK
> Verifying Docker installation ............... OK
> Verifying that Docker daemon is running ..... OK
> Setting PUBLIC_HOSTNAME to external IP ...... OK
> Creating persistent state dir ............... OK
> Generating secret key ....................... OK
> Generating TLS certificate .................. OK
> Generating SHA-256 certificate fingerprint .. OK
> Writing config .............................. OK
> Starting Shadowbox .......................... OK
> Starting Watchtower ......................... OK
> Waiting for Outline server to be healthy .... OK
> Creating first user ......................... OK
> Adding API URL to config .................... OK
> Checking host firewall ...................... BLOCKED
OK
 
CONGRATULATIONS! Your Outline server is up and running.
 
To manage your Outline server, please copy the following line (including curly
brackets) into Step 2 of the Outline Manager interface:
 
{"apiUrl":"https://20.83.146.130:39994/qcBVb0R5vHvZclq-MqHV2A","certSha256":"50B23D8B1522AB3FECCC7D1856167EA428B77FD49F255D88A7F23838425E479D"}
 
You won’t be able to access it externally, despite your server being correctly
set up, because there's a firewall (in this machine, your router or cloud
provider) that is preventing incoming connections to ports 39994 and 17867.
 
Make sure to open the following ports on your firewall, router or cloud provider:
- Management port 39994, for TCP
- Access key port 17867, for TCP and UDP
 
azureuser@machine5:~$
```
28. The management port (39994 in the above example) and the HTTPS port 443, both need to be opened in your Azure resource group. Click on `Network settings`.
![image](https://github.com/emohandesi/vpn/assets/76447346/7c2b9396-0a23-4887-80b5-7a9799d74dab)

29. Click on `Create port rule` and then click on `Inbound port rule`. 
![image](https://github.com/emohandesi/vpn/assets/76447346/b8c90d71-d795-4acd-bb6d-66a7b309c076)

30. Enter the management port number and 443 in the `Destination port ranges` box, type a name in the `Name` box as shown below, and click on the `Add` button.
![image](https://github.com/emohandesi/vpn/assets/76447346/ed055e8a-0006-422d-9417-2b9b87296d97)

31. Copy the management API URL and paste it in Outline as shown below and click the Done button.
![image](https://github.com/emohandesi/vpn/assets/76447346/1d15f0d5-a00f-47a9-8c36-05043d885323)

32. Your server is now added to the Outline Manager. Click on the share button to get the outline access key.
![image](https://github.com/emohandesi/vpn/assets/76447346/b951657c-8b68-4891-a0bc-487d5ee8114a)

33. Copy the access key and share it with your friends and relatives in Iran. They need to have the Outline Client app installed on their devices and import the key you give them to use your VPN server.
![image](https://github.com/emohandesi/vpn/assets/76447346/b7da3079-c3ba-4d79-b237-fde52cba864d)

[How to create my own VPN for using in Iran](How‐to‐create‐my‐own‐Outline‐VPN‐server‐on‐Microsoft‐Azure/Outline Version)