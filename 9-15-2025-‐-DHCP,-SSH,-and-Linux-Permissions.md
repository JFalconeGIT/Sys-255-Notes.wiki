# Life without DHCP 

* Manual assignment of IP addresses for all servers + printers
* Some workstations don't need a static/permanent addresses
* Accounting and IP reconciliation (big spreadsheet)
* Less Auto Config == More manual config
* Layer 2 & 3 troubleshooting in the event of IP or MAC conflicts
* Manually assign IPs for 10,000 workstations ... um, no

***

##  Protocols 

67/UDP = Destination port of server
68/UDP = Destination port of client

***

# How it works

A workstation will send out a DHCP discovery broadcast looking for servers to host. The server (dhcp01) will offer an IP address to the client, which can either accept or deny the offer. (Discover, Offer, Request, Acknowledgement). 

***

## Other Keywords re: DHCP

### Scope
Range of IPs a DHCP server can lease out

### Lease 
Temp assignment of IP for DHCP client, managed by DHCP server. T1 = 50% of lease; T2 = 87.5% of lease. 

BOOTP

Older protocol which DHCP replaces with extra features like leases and network settings. 

<img width="684" height="398" alt="{2CBE4DB5-537B-4F14-A0C1-29DA1C8AEAE4}" src="https://github.com/user-attachments/assets/0b767ed3-0a48-43b5-9c98-7ce98a761713" />

***

# DHCP Lab 
* Install and configure the DHCP server on dhcp01
* Re-configure wks01 to be a DHCP client
* Analyze DHCP messages on the dhcp01 
* Use Wireshark to capture DHCP messages 

***

# Other Assignment: Securing SSH

Remote access using SSH as Root is just asking for trouble, since it's usually a "top 5" target for remote attacks. 

**Objective:** Disable remote SSH access as Root. 
Show logs on DHCP01 proving Root can no longer remote via SSH. Identify Root's User ID and how it relates to it login. 

***

# Other Assignment: Linux File Permissions

Every OS has file permissions, and fortunately Linux's are not all that difficult. (ls -l)

There are **3** User based Permission Groups: 
1. First Position - Not a permission; provides context of what an item is (file, directory, symbolic link). 
2. Owner - Applies only the Owner of it.
3. Group - Applies only the Group that has been assigned to it. 
4. Others - Applies to All Other User and Groups. 

Q: Guess which of the above Permission Groups gives us more headaches than the other two? 

***

## 3 Permissions types: 

* Read - Allow to read file contents
* Write - Allow to write/modify file contents
* Execute - Execute file or view contents of directory

<img width="535" height="185" alt="{5040D145-4391-4C6A-A454-F8D4DFB66C33}" src="https://github.com/user-attachments/assets/c897edca-2a26-4f3a-9454-d00971464e2a" />

***

## Commands for File Permissions

<img width="413" height="94" alt="{6773FF98-0453-4CDA-9424-65B702091A14}" src="https://github.com/user-attachments/assets/4a8b10a1-96d3-4a59-85c0-12b3c89b7776" />

Chmod (change file mode), modifying the Permission Group Others by removing all of its permission types. Now the owner and group have full access, and everyone else has 0% access. 

Modifying the Permission Group by removing its Permission Type of Write. Now the owner has full access, the group has R and X access (so the group can't modify), and everyone else has 0% access. 

***

## Binary

It's also possible to use Binary references using only 3 integers to set Permission types: 
1. R = 4
2. W = 2
3. X = 1

Using Binary references, setting the Owner to 7 (R+W+X == 4+2+1 = 7), the group to 4 (R == 4, so read only), and others to 0 (no access). 

<img width="651" height="286" alt="{522058C6-BF36-406A-8549-8AE98D6C2984}" src="https://github.com/user-attachments/assets/bfba3ff0-9c1e-4ae9-8358-94cbe75f5e1d" />
