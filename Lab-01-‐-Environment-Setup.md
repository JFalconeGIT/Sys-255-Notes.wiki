This lab was my first introduction to using proxmox which is an open source virtualization platform allowing users to manage virtual machines or VMs, and Linux containers from a single interface. 

The following image is a simple example of the end goal for this lab. 
<img width="623" height="525" alt="Screenshot 2025-08-26 at 8 42 29 PM" src="https://github.com/user-attachments/assets/9faee53e-c3b5-43d1-90a3-b4588e3e4791" />

When navigating proxmox you will see all your accessible VMs in a datacenter. 
<img width="838" height="560" alt="Screenshot 2025-08-26 at 8 56 01 PM" src="https://github.com/user-attachments/assets/968f79e4-57cc-49a3-8f31-4f1e1178ca68" />

First we navigate to the firewall and edit the network interface from the hardware section. Which can also be seen in the image above. 

From here we set each interface assigning one connection as WAN and the other as LAN. This is how you cable separate networks virtually through proxmox. 

The next step is to configure and assign the two interfaces that we just set up. 
<img width="727" height="321" alt="Screenshot 2025-08-26 at 10 29 45 PM" src="https://github.com/user-attachments/assets/b92ee73b-68d8-4a47-8f24-216b2f12a5ba" />
 

In the image above you can see the two interfaces that were manually configured and assigned as the LAN and WAN with their designated IPs. 
The WAN is 10.0.17.104/24 and the LAN is 10.0.5.2/24. 

Next you configure the workstation to have the LAN network adapter. 
<img width="605" height="179" alt="Screenshot 2025-08-26 at 9 19 59 PM" src="https://github.com/user-attachments/assets/ce25522d-40e3-4df8-9e50-d0fc5dcf586a" />

Next we must acces the Windows 10 workstation. After booting up this machine I renamed it to wks01-jfalcone for convenience. 
<img width="684" height="303" alt="Screenshot 2025-08-26 at 9 31 07 PM" src="https://github.com/user-attachments/assets/15d2d5de-b42e-4e5d-bae6-77c91dbfe77f" />

The next step is to add a new Admin account for our own use. 
<img width="400" height="451" alt="Screenshot 2025-08-26 at 10 02 00 PM" src="https://github.com/user-attachments/assets/61bbbd3e-42fe-4c12-894b-83b88bff23a1" />

