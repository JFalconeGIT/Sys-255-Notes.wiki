We start by getting a critical help desk ticket from Rubeus Hagrid that says:

<img width="627" height="219" alt="Screenshot 2025-10-29 at 12 50 37 PM" src="https://github.com/user-attachments/assets/25ab9d59-22cf-4d52-8128-2220309e069a" />

With this we must figure out how to fix DHCP while still working the exact same way it did before. 

***

I will start by logging into the workstation and change the IP address from automatic to static. Allowing us to set the IP manually, giving us connection to the internet. 

<img width="396" height="448" alt="dummy" src="https://github.com/user-attachments/assets/6fad84a8-b149-4ed7-82b4-eba54841740c" />

Next, I need to navigate to the Active Directory and follow these steps:

1. Open server manager > manage > add roles and features > select fs01
2. In Server Roles select DHCP server, and in Features select RSAT, RAdT, and DHCP server tools
3. Once installed, click the flag in server manager and "Complete DHCP configuration"
4. Follow the defaults and "Commit"
5. Check DHCP tab and make sure it's connected to FS02-Jayden
6. Add another feature, selecting AD this time instead, nothing in Server Roles and in Features add DHCP server tools
7. Install
8. From Tools in the top right corner of server select DHCP from the dropdown
9. This will open a new menu, from there use "Action > Add Server > add FS01-Logan
10. Dropdown the newly added server, to IPv4, dropdown and New Scope
11. Define the IP address range, the same as the previous setup

<img width="501" height="424" alt="dummy" src="https://github.com/user-attachments/assets/8d27af00-c6ac-455e-9d99-a2ebb0408068" />

12. Skip Exclusions and Delay, skip Lease Duration, Configure DHCP options now and add the fw as default gateway, leave Domain name and DNS servers as is, leave WINS blank, Activate scope now and hit FINISH, then restart windows

***

Back to Workstation:

Revert back to automatic IP and DNS, and make sure to use the command line to renew the lease. `ipconfig /release` `ipconfig /renew`

Now all IP configuration should be provided by FS02. 

