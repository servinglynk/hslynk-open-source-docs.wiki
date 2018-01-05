### From your browser, go to https://vpn.hmislynk.com
_**(You will be asked if you would like to continue as the certificate is not secured - screen shot below from a Windows machine. This message might appear differently on MAC. Accept and continue. This is due to the default self-signed certificate that comes with OpenVPN installation.)**_
![](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/vpn/2.png)

-------------------------------------------------------------------------------------------------------------------------
### Click on the link to download the OpenVPN client plug in and install OpenVPN Client.
_**Once its installed, you can now login to VPN using the following details.**_


![](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/vpn/3.png)


`VPN Host : vpn.hmislynk.com`
`Username : Provided by HSLynk team`
`Password : Provided by HSLynk team`

![](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/vpn/5.png)

Once you are successfully connected, you should be able to access internal HSLynk tools/applications for which access is granted.
-------------------------------------------------------------------------------------------------------------------------
### Instructions to connect to Impala
Using the client (DB visulizer or falcon client) please try connecting to the following address

`host: impala-internal.hmislynk.com`
`port : 21050`
`you have DB name, username and password for impala`

*3* Please also try connecting to our DB using the following information
host : db-internal.hmislynk.com
port : 5432

you have DB name, username and password for postgres DB