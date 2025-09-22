# Objectives and Prereqs

When connecting to a network, have you ever had to manually configure an IP address when connecting to a wifi or cellular network. Obviously not, DHCP works behind the scenes to automatically set IP addresses. 

Make sure lab 3 is complete prior to this lab. 

***

# SSH from AD01 to DHCP01

First, make sure that IE Enhanced Security Configuration is turned off from the server manager window. You can see this option by opening server manager and navigating to the local server. 

Next, we can SSH into DHCP01 as follows:

<img width="627" height="144" alt="Screenshot 2025-09-21 at 1 46 27 PM" src="https://github.com/user-attachments/assets/53bf6fc7-2f5c-49b6-afa7-a916401cc4aa" />

You can use SSH through many clients, I personally, am using powershell. Using SSH will allow us to copy/paste from the Windows system. 

***

# Installing PuTTY 

As a precaution I will also install PuTTY. I also find that PuTTY works slow on the AD so I will be using the wks01 for the remainder of the lab. It's still possible to enable and set up DHCP as long as we SSH/PuTTY into dhcp01. 

<img width="520" height="504" alt="Screenshot 2025-09-21 at 9 35 11 PM" src="https://github.com/user-attachments/assets/488e8313-69d7-48fc-a3a0-cf22b9a0da3e" />

Here you can see PuTTY installed with the hostname of dhcp01. 

<img width="754" height="479" alt="Screenshot 2025-09-21 at 9 39 35 PM" src="https://github.com/user-attachments/assets/c8d90ef8-e211-4984-bb33-949fda631e5d" />

***

# Install DHCP Services 

Next we want to install DHCP servers on dhcp01, 

<img width="1168" height="836" alt="Screenshot 2025-09-21 at 9 43 41 PM" src="https://github.com/user-attachments/assets/11f4c4c0-79aa-4c98-88e6-1062e8d3bf35" />

***

# Configuring DHCP Services 

Now we need to become the system user for a brief period of time using the sudo -i command, copy the following .conf file to a .bak as a clean backup, and then open the dhcp configuration file using the vi or nano text editor. 

<img width="660" height="70" alt="Screenshot 2025-09-21 at 9 59 04 PM" src="https://github.com/user-attachments/assets/bbc8cb2b-f4e1-4737-afc3-970cd631c2d9" />

<img width="1025" height="223" alt="Screenshot 2025-09-21 at 10 47 05 PM" src="https://github.com/user-attachments/assets/05028bfb-8387-4699-91fc-2dbd7e7acf09" />

***

# Starting DHCP Services 

Whenever you change or create a service configuration files, you generally need to start or restart the service involved.

<img width="1148" height="484" alt="Screenshot 2025-09-22 at 12 00 03 PM" src="https://github.com/user-attachments/assets/95491acc-588c-4e07-bb22-25e72ceb59aa" />

In the image above you can see that DHCP is actively running.

<img width="1154" height="68" alt="Screenshot 2025-09-22 at 12 01 38 PM" src="https://github.com/user-attachments/assets/a261d73d-6ea2-4d16-8f54-81da067d10be" />

Also remember to enable any service you start, so the service doesn't fail when rebooting. 

***

# Configuring Firewall to Allow Incoming DHCP Requests

The default configurations on Rocky is to enable the firewall and allow both ICMP and SSH requests in. The DHCP server will not work until we enable the firewall. We will be using firewalld and the firewall-cmd utility to make this happen. The "firewall-cmd --list-all" option shows the default firewall that allows dhcpv6-client (not the dhcp server) and ssh. We will add the dhcp service (as opposed to its ports).

<img width="473" height="265" alt="Screenshot 2025-09-22 at 12 21 22 PM" src="https://github.com/user-attachments/assets/891732ee-48e8-4968-9536-1c598463ac90" />

Now we want to input a syntax that adds the ports associated with dhcp permanently. The --permanent flag is important. If you fail to add this, the next time you reboot, your changes will be lost. Make sure you reload the firewall to invoke the change. List all the rules and make sure your dhcp service has been added. 

<img width="576" height="333" alt="Screenshot 2025-09-22 at 12 54 29 PM" src="https://github.com/user-attachments/assets/52535800-983f-4c72-a477-5f044db76a22" />

***

# Windows 10 DHCP Client 

Now, as a privileged user, re-configure networking on wks01 to use dynamic addressing rather than static. 

<img width="880" height="675" alt="Screenshot 2025-09-22 at 12 58 16 PM" src="https://github.com/user-attachments/assets/7dd1ede4-cf4a-4e10-8e3f-c5e51f43504c" />

***

# Deliverables

1. Take a snapshot of the results of ipconfig /all.  Note the DHCP server of 10.0.5.3 should be there, your IP address should be the first IP address in the scope you set earlier.  Your domain name, netmask and gateway should also be set correctly.

<img width="569" height="512" alt="Screenshot 2025-09-22 at 1 01 14 PM" src="https://github.com/user-attachments/assets/75917596-f981-435a-a767-4fbb15ba429d" />

***

2. Log back into dhcp01 and find the DHCP log associated with wks01's request for DHCP information.  Take a snapshot similar to the one below.  The IP address, the workstation name, the layer 2 address should all match between deliverables 1 and 2.

<img width="659" height="281" alt="Screenshot 2025-09-22 at 1 08 14 PM" src="https://github.com/user-attachments/assets/4b62dffe-a438-4ffb-8806-9261d7da52f6" />

***

3. Provide a screenshot similar to the one below that shows the 4 Key DHCP Messages.

<img width="1028" height="730" alt="Screenshot 2025-09-22 at 1 27 56 PM" src="https://github.com/user-attachments/assets/74aa2d35-d132-4727-b50c-e0d79050d54f" />

***

4. Figure out how to change the default lease time given to dhcp clients to 1 hour with a max lease time of four hours. Provide a screenshot displaying the new configuration, along with the shot confirming the change.

<img width="661" height="314" alt="Screenshot 2025-09-22 at 1 34 57 PM" src="https://github.com/user-attachments/assets/7e8e3dce-2bd7-4743-8b3e-aa50bcec298c" />

<img width="2056" height="1464" alt="dummy" src="https://github.com/user-attachments/assets/859e28a9-b81c-400d-bcaa-4169a98a8a1d" />

***

# DHCP Further Research

The DHCP Server is responsible for dynamically assigning IP addresses, and other network parameters, to the devices on a given network. The Domain Name System (DNS) Servers are responsible for translating the domain names like google.com into computer-readable IP addresses. When dynamically assigning IP addresses, the DHCP Server will provide information other than the IP that allows the client to properly connect to the LAN and the internet. This includes the DNS server, which in our LAN is 10.0.5.5. 

Research on how configuration files are created and formatted. Learning how to use vim text editor and editing .conf files. Learning that # means it's a comment and not an input, and how to format configurations with symbols like {}. 