# Connection

## Remote Desktop 

The most common connection to Tabebuia is via the Remote Desktop Protocol (RDP) although other methods such as SSH tunneling can be used.

### Windows

In windows use the "Remote Desktop Connection" tool with the address tabebuia.ecofog.gf:

![remote_desktop_windows](https://user-images.githubusercontent.com/16331085/192606648-078c4fb1-a168-43cb-91c0-0b8bc4db9e66.jpeg)

You will be connected to Tabebuia and have to enter your email and password in the XRDP security to connect to your session:

![xrdp](https://user-images.githubusercontent.com/16331085/192606689-449319d4-99c1-4705-a399-decbbd62bc8e.jpeg)

### Linux

Under Linux you can use different tools, but I recommend Remmina which is quite common.
In the main window, you can create a profile for the Tabebuia RDP connection:

![remmina_main](https://user-images.githubusercontent.com/16331085/192606741-3feb88a6-1fa4-4127-9001-0f52e6d526d3.png)

You can directly enter your user name (email) and password to avoid connecting through XRDP:

![remmina_tabebuia](https://user-images.githubusercontent.com/16331085/192606796-693eab1a-9935-451d-8956-1382f166b39a.png)

## Rstudio server

You may also only want to use R via the Rstudio server and not connect to a remote desktop. 
For that connect to the interface at: https://rstudio2.ecofog.gf/ .

![rstudio_login](https://user-images.githubusercontent.com/16331085/192606857-c9f3864f-666f-48a2-a9c4-a7a04a768e77.png)

Use your email and password and you'll have access to an Rstudio interface within your browser:

![rstudio](https://user-images.githubusercontent.com/16331085/192606887-7f52fa15-61ab-4ec2-9e79-675556b061d9.png)

More information can be found at: https://support.rstudio.com/hc/en-us/articles/200552306-Getting-Started .