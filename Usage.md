Everything about how to use the cluster.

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

# Basic usage

Please follow these steps before starting a calculation on Tabebuia:

1. Check the cluster load at: http://tabebuia.ecofog.gf/ganglia
1. Indicate your scheduled usage for each day at: https://docs.google.com/spreadsheets/d/1b3uUrY0Wy9p4joah7N_JM49LVqHAxR3eUYSRHQZYxEU/edit?usp=sharing
1. Run and monitor your calculation

> If there is a shortage of resources, you can use the mailing list or contact connected users to ask them to specify their use or reduce their consumption.

## Ganglia

Ganglia is installed on Tabebuia and can be seen at: http://tabebuia.ecofog.gf/ganglia.
Ganglia is a system observer to check in time memory and CPU usage on the cluster:

![ganglia](https://user-images.githubusercontent.com/16331085/192606974-fd43d8da-1a9b-437d-8b24-c83e321fd16d.png)

More information can be found at: http://ganglia.info/ .

## Google sheets

For now, the shared usage on Tabebuia is organised in a google doc where each user defines how many CPUs and memory (per 10GB) they need for how many days.
The google doc is available here :https://docs.google.com/spreadsheets/d/1b3uUrY0Wy9p4joah7N_JM49LVqHAxR3eUYSRHQZYxEU/edit?usp=sharing.
Just add your initial to book resources:

![gsheets](https://user-images.githubusercontent.com/16331085/192607002-a3e700d1-04b1-442d-8ea3-1ecf802d28f4.png)

> It is obvious that there is no control of the reserved use, so try to respect what you indicate.

## Mailing list

In case you need to contact all or certain users, a mailing list is maintained at: https://docs.google.com/document/d/191y_8Yc8j8a0mGkMUXOlo6ImyFjUyasCEeVGQ1kySlo/edit?usp=sharing.

# Cores

> Add a description of what are cluster cores, where to check their load, and how to estimate your need.
Use `MATE System Monitor` to monitor your CPU usage efficiently;

![SystemMonitor](https://user-images.githubusercontent.com/16331085/192607046-adb97e6d-3693-481e-9b2b-4a48892fbeb2.png)

More information can be found at: https://doc.ubuntu-fr.org/moniteur_systeme .

> Add a description of the top command here with links to documentation.

# Memory

> Add a description of what is RAM, where to check its load, and how to estimate your need.
Use `MATE System Monitor` to monitor your memory usage efficiently;

![SystemMonitor](https://user-images.githubusercontent.com/16331085/192607088-e20a0770-76eb-4d8b-ae16-9e02b5a8ef7a.png)

More information can be found at: https://doc.ubuntu-fr.org/moniteur_systeme .

> Add a description of the top command here with links to documentation.

# Disk usage

The total disk space for all users is 5.41TB. 
So try to avoid using more than 200GB per user (for 25 users). 
If you need more temporarily, please ask on the mailing list.
**Tabebuia's disk space is not designed for long-term data storage.**
Try to clean up your data as soon as you do not need them anymore.
You can use a hard drive connected to Tabebuia or a direct link to Roucou to avoid storing raw data on Tabebuia.
You also need to ask short term staff to clean up their session before the end of their contract.

Use `MATE Disk usage Analyzer` to monitor your disk usage efficiently;

![diskusage](https://user-images.githubusercontent.com/16331085/192607127-e5ba0ad7-88e4-4b25-9d65-577497e78c8a.png)

More information can be found at: https://wiki.gnome.org/action/show/Apps/DiskUsageAnalyzer .