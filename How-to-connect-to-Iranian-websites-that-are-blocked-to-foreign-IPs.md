1. Purchase a VPS from Iranian VPS providers such as Haio, Iran Server, etc.
2. Run the following command on CMD to create an SSH tunnel. Note that it does not give you a prompt once you log in.
```bash
ssh -fN -D 0.0.0.0:9096 root@IRANIAN_SERVER_IP
```
3. Go to Firefox, and open Settings from the Tools menu (Alt+t, s).
<img width="645" height="361" alt="image" src="https://github.com/user-attachments/assets/d1b7a8af-67b7-4f0a-acc6-43459e19a125" />

4. In the Settings menu, click on "Privacy and security," go all the way down and click on "Advanced settings," and from the "Proxy settings" tile pick "Configure proxy."
<img width="1112" height="1272" alt="image" src="https://github.com/user-attachments/assets/cb13a99c-fc0d-4baa-b2d1-07a3d5b4bbfe" />

<img width="1187" height="1007" alt="image" src="https://github.com/user-attachments/assets/f835a780-a9e8-40e1-80d1-9052088f5f11" />

5. Choose "Manual proxy configuration," fill up SOCKS Host box with `127.0.0.1`, and enter port number `9096`.
<img width="928" height="1062" alt="image" src="https://github.com/user-attachments/assets/e0a0a94c-08e4-439f-a2d8-970a36c9bb99" />

6. Verify you are using the VPN server by going to https://whatismyipaddress.com. Please note that sometimes this website is blocked in Iran. You can try post.ir or other Iranian websites instead.

Now Firefox will use your Iranian server to connect you to the internet and you will be able to connect to Iranian websites such as post.ir, universities, etc.

* Note that not all Iranian servers open Iranian bank websites. Make sure the VPS you are purchasing opens Iranian banks.
* Most VPN protocols are blocked in Iran so if you create a VPN server on your Iranian VPS, chances are that not all your connections to it will be allowed, and you probably cannot open websites using it.