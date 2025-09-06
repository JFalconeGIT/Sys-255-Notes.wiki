# Lab02 AD DS and DNS 

Any sizable environment needs a Domain Name Server (DNS) so that you don't need to manually associate IP addresses with hostnames.  In Windows environments, you will often find that the DNS Server and a directory lookup service called Active Directory are combined on one platform.  We will configure such a system on a Windows Server 2019 virtual machine that provides Domain Name and Active Directory Services for the 10.0.5.0/24 network.

***

## Prereq

You should have completed lab01, and WKS01 should be able to ping champlain.edu via the default gateway(fw01) at 10.0.5.2. If not, then best focus on this before moving forward.

<img width="485" height="268" alt="Screenshot 2025-09-06 at 9 24 38 AM" src="https://github.com/user-attachments/assets/411f9022-7219-491d-82f1-f4356391b17c" />

***

## Server

Navigate to the 2019 AD server and change the network adapter to the LAN. 

<img width="605" height="276" alt="Screenshot 2025-09-06 at 9 28 50 AM" src="https://github.com/user-attachments/assets/388dcc03-0eb1-46f2-8d0c-2e8f46b49ff3" />

Now that the machine is turned on and running we need to configure the server. First change the name of the workstation so we don't forget later. 

<img width="156" height="26" alt="Screenshot 2025-09-06 at 9 41 49 AM" src="https://github.com/user-attachments/assets/6491c924-ba48-49e3-8eed-7436cf2f0ebe" />

Also make sure the firewall is running during the configuration of the other workstations or things may not work. 

Next we need to fix the network configurations so we have access to internet. We do this by adjusting the IPv4 address to be on the 10.0.5.0 pool. 

<img width="298" height="339" alt="Screenshot 2025-09-06 at 9 45 13 AM" src="https://github.com/user-attachments/assets/33daaf79-acec-4d41-8db1-a03213b0668e" />

Since I changed the name of the workstation before any other configuration, so I technically don't have to reset my workstation. However, I did it anyway just to be sure my name and IP configs saved. 

After the reboot, the local server settings should look like the screenshot below.

<img width="745" height="374" alt="Screenshot 2025-09-06 at 9 49 26 AM" src="https://github.com/user-attachments/assets/dddd2e9f-adce-427c-a732-bff489cc5695" />

***

## Check Networking

Using command or powershell prompt, run the commands whoami, and ping to ensure external connectivity. 

<img width="312" height="208" alt="Screenshot 2025-09-06 at 9 54 00 AM" src="https://github.com/user-attachments/assets/a9bbacbe-0611-4e05-9e69-ca50abf82f9c" />

***

## Installing the ADDS Role

Now we open server manager. From that main menu select "Add Roles and Features"

<img width="581" height="253" alt="Screenshot 2025-09-06 at 9 55 52 AM" src="https://github.com/user-attachments/assets/2be786bb-f7bd-4ec0-8fa6-f9edd44f76db" />

From the "Add Roles and Features" menu select "Active Directory Domain Services" (ADDS), other defaults are fine). 

<img width="240" height="79" alt="Screenshot 2025-09-06 at 10 01 54 AM" src="https://github.com/user-attachments/assets/992f0296-2559-43a6-97ac-5858fbb9d82b" />

Continue until the wizard starts the install, and choose the restart destination server option, and select yes on the confirmation box. 

***

## Promotion

After the install, we need to configure our server to be the primary domain controller for our domain. Select the link to promote this server to a domain controller. Make sure the hostname is set before continuing. 

<img width="576" height="421" alt="Screenshot 2025-09-06 at 10 19 47 AM" src="https://github.com/user-attachments/assets/32633637-496c-43f6-aa99-d6fd6bf52255" />

From the point shown above, we want to add a new forest. I will name this forest jayden.local. 

<img width="572" height="231" alt="Screenshot 2025-09-06 at 10 21 03 AM" src="https://github.com/user-attachments/assets/26b5fcee-3ab7-488b-bbb0-58c04a39d04e" />

After this step we need a DSRM password. This password is used to recover the directory in case of error. You would use it in production if things were to go terribly wrong. 

***

## DNS Error

Since we gave our environment a .local top level domain (TLD), an error is indicated during the installation. Valid top level domains are domains like .com, .gov, .edu, and .net. Because this is an internal domain, we can leave it as is. The naming of local domains is the subject of many debates among system administrators. 

<img width="561" height="74" alt="Screenshot 2025-09-06 at 10 26 55 AM" src="https://github.com/user-attachments/assets/ed7068a1-6013-4ed2-8eaa-b50d0ce8d186" />

This is the last step and the installation will take a few minutes to complete. When logging back in, you will be logging in as the Domain Admin (with creds in AD) as opposed to the Local Admin (creds stored locally within Windows OS creds and not in AD domain creds). 

Something to note is the difference between the admin accounts. Domain admins have power over everything within an AD domain, whereas Local Domains have power over everything within a singular installed OS and not within the AD. 

***

## DNS

After installation and rebooting, you will find the ADs server's network configuration has changed. Your DNS now points to 127.0.0.1 (which is the local loopback adapter for ad01, i.e. it's pointing back to itself), and DNS queries not handled locally are forwarded to fw01 which will in turn forward to its DNS server. 

***

## DNS Record Setup

Pull Up DNS Manager from the Server Manager Application, as shown above.
`Server Manager --> DNS --> DNS Manager --> Expand Reverse Lookup Zones --> Right Click "New Zone"`

<img width="375" height="295" alt="Screenshot 2025-09-06 at 11 11 44 AM" src="https://github.com/user-attachments/assets/10ba6e0c-09bd-48ce-9b20-61a60ca900d1" />

This creates a reverse primary lookup for all IP addresses in the 10.0.5.0/24 network. 

Next find and expand the `forward lookup zone --> Right-click jayden.local --> New Host (A or AAAA) --> Add fw01 information --> Create associated pointer (PTR) record --> add host` as seen above. 

<img width="567" height="397" alt="Screenshot 2025-09-06 at 11 15 44 AM" src="https://github.com/user-attachments/assets/bf88a735-8616-4513-99ac-586850021625" />

Since I knew to create the reverse lookup earlier we don't get any errors with the PTR. You need a reverse lookup to get a hostname by IP address. 

<img width="417" height="113" alt="Screenshot 2025-09-06 at 3 51 58 PM" src="https://github.com/user-attachments/assets/16f57644-7e98-4558-9b41-8824890a9a4b" />

***

## Create Named Domain Users on ad01

It's very easy to become confused between local accounts on either WKS1 and AD01 and domain accounts that are available on every system in the domain. We are going to create a named domain admin account as well as a named non-privileged user account. 

Shared accounts like "Administrator" defeat the principle of accountability, and should be avoided after installation and configuration at all cost. 

On AD01, find the Active Directory Users and Computers option. Under the domain's user folder, add a new User. 

<img width="567" height="399" alt="Screenshot 2025-09-06 at 4 02 52 PM" src="https://github.com/user-attachments/assets/b0315139-b16d-471e-8513-013db4575da9" />

The new user we want will be first.lastname-adm or in my case jayden.falcone-adm. This will be a Domain Administrator and will have a distinct suffix (ADM) to show this. 

<img width="327" height="283" alt="Screenshot 2025-09-06 at 4 05 31 PM" src="https://github.com/user-attachments/assets/b1dbe5e6-f88c-45b6-9496-2b9eabfabe84" />

From here we want to add this user to the domain admin group. 

<img width="343" height="190" alt="Screenshot 2025-09-06 at 4 07 40 PM" src="https://github.com/user-attachments/assets/033c09b5-a7ab-41e5-90a2-fac6e5c65a13" />

Next we will create the non-privileged (skipping the addition to Domain Admins) for the user first.lastname, in my case jayden.falcone.

After creating the new user you will login using your AD user or admin user accounts depending on the privileges you need, not the local accounts.
 
<img width="354" height="31" alt="Screenshot 2025-09-06 at 4 11 10 PM" src="https://github.com/user-attachments/assets/c1cea9d7-6248-41c7-9941-4cde970d9b8d" />

***

## Preparing wks01 to join yourname.local

Set wks01's DNS to 10.0.5.5 (ad01's address), since our DNS has those 2 new A and PTR records that we created earlier. 

IMPORTANT - Anytime you have a new system that needs to join the domain, it needs to refer to the domain's DNS server. This concept may trip you up in follow on assessments if you neglect this...

<img width="299" height="342" alt="Screenshot 2025-09-06 at 4 14 50 PM" src="https://github.com/user-attachments/assets/f2ee75fd-4199-48dc-8be0-eb92f836cc1b" />

Now that we are using the new DNS server, we can ping by hostname. The following screen shows that  you should be able to do a reverse lookup to fw01's PTR record using nslookup. You can also ping by the fully qualified hostname. However, you cannot ping by the unqualified "fw01" hostname because we are not a domain joined system yet, nor do we have a DNS suffix configured for jayden.local on wks01. 

<img width="390" height="354" alt="Screenshot 2025-09-06 at 4 24 54 PM" src="https://github.com/user-attachments/assets/971a1eeb-3ab2-487b-99d6-c3c29e2c43b9" />

Next we also ping the domain itself. 

<img width="306" height="154" alt="Screenshot 2025-09-06 at 4 25 46 PM" src="https://github.com/user-attachments/assets/1d42c100-2c21-49e8-a18a-e4c93cef93de" />

***

## Joining WKS01 to your new domain

Since we already renamed the wks01 machine we don't have to change the actual name, but from the same window change the domain.

If done right you will get a prompt for an admin password. Use the one you just created on AD01. This login should allow you to successfully join the named domain from earlier. It will also prompt you to **restart wks01**. 

## [Deliverables](https://docs.google.com/document/d/19odLElw_HOoPiHT2bmbfx4dirqCmf6QeAFQ4XeQyhPg/edit?tab=t.0)

## Tech journal

I learned how to properly add users to a domain group, and how to create new users and admins on a domain. I also had trouble with logging in to the domain as a user, so I changed the username and it fixed it. I also learned server manager and how to navigate Windows Server Manager specifically. 