_**From your browser, go to https://vpn.hmislynk.com**_

## For Windows and Mac:

_You will be asked if you would like to continue as the certificate is not secured - screenshot below from a Windows machine. This message might appear differently on Mac. Accept and continue. This is due to the default self-signed certificate that comes with OpenVPN installation._
![](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/vpn/2.png)

-------------------------------------------------------------------------------------------------------------------------
_**Click on the link to download the OpenVPN client plug in and install OpenVPN Client - screen shot below**_

![](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/vpn/6.png) .  


-------------------------------------------------------------------------------------------------------------------------
_**Once its installed, you can now login to VPN using the following details.**_

>  VPN Host : vpn.hmislynk.com

>  Username : Provided by HSLynk team

>  Password : Provided by HSLynk team

![](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/vpn/5.png)
## For Ubuntu or other Gnome Desktop systems:

If you are using Ubuntu Linux, the NetworkManager can load the client.ovpn file you can download by clicking "Yourself (user-locked profile)".  

![](https://github.com/servinglynk/hslynk-open-source-docs/raw/master/doc/vpn/openvpn.png)

Then, open Network Settings app (NetworkManager) and add a new VPN connection from a file (don't select OpenVPN, as one might expect).  

![](https://github.com/servinglynk/hslynk-open-source-docs/raw/master/doc/vpn/openvpn_ubuntu1.png)


Then toggle the connection on, and browser to the Hue or connect to whatever service you are authorized to.

![](https://github.com/servinglynk/hslynk-open-source-docs/raw/master/doc/vpn/openvpn_ubuntu2.png)

## Using Connected VPN 
-------------------------------------------------------------------------------------------------------------------------
_**If you are successfully connected, you should be able to access internal HSLynk tools/applications for which access is granted.**_

Note: currently, there is a bug, and Hue must be accessed using https:// .  Using http:// will not redirect.
