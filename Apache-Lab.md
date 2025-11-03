# Objectives: 

* Setup web01
* Install httpd
* Configure httpd
* Join web01 to AD domain

***

# Web01 Setup: 

* IP: 10.0.5.10/24
* Hostname: web01-jayden
* Named sudo user

***

# Procedure on web02: 

1. Log on to web02 using the default champuser account that can be found in the default passwords on canvas. 
2. Use nmtui to edit the connection configuration. 

<img width="555" height="471" alt="Screenshot 2025-11-03 at 1 25 13 PM" src="https://github.com/user-attachments/assets/a08ea3fa-0cad-4bd5-b5dc-eb1edf88d53e" />

3. Also, set the hostname to web02-jayden using nmtui
4. Restart the network using `sudo systemctl restart NetworkManager`
5. use ip addr to ensure the changes have saved 

<img width="749" height="250" alt="Screenshot 2025-11-03 at 1 30 23 PM" src="https://github.com/user-attachments/assets/ff62dde2-fc13-4972-9fba-573e5b48162a" />

6. Finally, using `sudo useradd -m Jayden` and then `sudo passwd Jayden` and continuing to fill out password prompts, then use `usermod -aG wheel Jayden` (adds the user to the sudo user group)

<img width="435" height="174" alt="Screenshot 2025-11-03 at 1 34 04 PM" src="https://github.com/user-attachments/assets/add60c77-9fd7-43b5-9d21-47c9f4e550b3" />

***

# On AD 02

1. Add web01 to the domain (DNS Manager > jayden.local > New Host (A or AAAA)) 

<img width="319" height="331" alt="Screenshot 2025-11-03 at 1 39 50 PM" src="https://github.com/user-attachments/assets/7f8eefa0-7e3e-4638-9cd5-223bc4dcc36d" />

## SSH Security

Redhat based Linux servers often ship with SSH turned on. This combined with a known "root" user who is able to attempt login remotely presents a security flaw that must be addressed by the systems administrator before the system is accessible over the internet.  The typical solution involves explicitly preventing root from logging in via the sshd_config file.

Disable remote root ssh access within the PermitRootLogin no flag in  /etc/ssh/sshd_config file. 

<img width="159" height="124" alt="Screenshot 2025-11-03 at 1 45 36 PM" src="https://github.com/user-attachments/assets/a61114a8-5547-4879-af5a-cd28c9f0dc7c" />

Now do Systemctl restart sshd.

***

## Now provide a screenshot that shows: 

1. The console logged in as a named sudo user and the elevation to root. The hostname should be set. The DNS should also be properly configured. 
2. nslookup to 10.0.5.10, while grepping the hostname to target results. 
3. Finally, ping champlain.edu, grepping the string "packet" to target results. 

<img width="451" height="185" alt="Screenshot 2025-11-03 at 1 56 44 PM" src="https://github.com/user-attachments/assets/f5fd6cc0-2708-4da1-8d7f-74d6a7044778" />

***

# Install and Run Apache

1. Add ports 80 and 443 to the firewall using `sudo firewall-cmd --permanent --add-port=80/tcp --add-port=443/tcp`
2. Reload firewall config and verify the firewall is open by using `sudo firewall-cmd --reload && sudo firewall-cmd --query-port=80/tcp --query-port=443/tcp`

Now provide a screenshot of the output of `sudo firewall-cmd --list-all`

<img width="506" height="244" alt="Screenshot 2025-11-03 at 2 10 27 PM" src="https://github.com/user-attachments/assets/8b0d39e8-3d70-4d15-9558-77f8ac876dee" />

3. Enable the HTTP Daemon to start on boot, and start the apache service, and check the status using `sudo systemctl enable httpd && sudo systemctl start httpd && sudo systemctl status httpd | grep -i "active"`

Provide a screenshot showing the wks browsing to web01 by hostname. 

<img width="1012" height="662" alt="Screenshot 2025-11-03 at 2 15 22 PM" src="https://github.com/user-attachments/assets/bf87cfd9-1cb2-4c6c-a466-05c9fe039599" />

After reading the message to administrators, go ahead and remove the welcome.conf file referenced in the message, and add a new file to /var/www/html/ called index.html. Add a welcome message that includes your hostname. 

Provide a screenshot that displays VM name and browser by hostname. 

<img width="2370" height="1482" alt="image" src="https://github.com/user-attachments/assets/de3cd41f-15b5-4b1d-aa53-fd3976a7076f" />

***

# PHP

Static content is useful, but today's web applications are powered by dynamic data and rendered via scripting languages such as [PHP](https://en.wikipedia.org/wiki/PHP).  You will need to restart httpd after installing PHP.

Now we can use the script provided to input our PHP code. By navigating to `cd /var/www/html` and running `vi /var/www/html/index.php` will allow you to edit the php file. 

<img width="526" height="236" alt="Screenshot 2025-11-03 at 3 24 26 PM" src="https://github.com/user-attachments/assets/c862c70c-a354-44af-b6cc-6de271751284" />

<img width="494" height="296" alt="Screenshot 2025-11-03 at 3 23 42 PM" src="https://github.com/user-attachments/assets/25a8b886-f8b8-4f57-9872-7bceb034fe54" />

***

# Linux Domain Join

We are currently administering systems using multiple credential stores.  Each Linux system has their own Local credentials (/etc/passwd and /etc/shadow), while Windows has both Local accounts and centralized AD domain accounts.  We are going to leverage Windows ADDS to consolidate our future Linux accounts.

1. Install realmd by running `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`

2. Join the Domain by running `realm join --user=jayden.falcone-adm@jayden.local jayden.local`

<img width="446" height="244" alt="Screenshot 2025-11-03 at 3 48 15 PM" src="https://github.com/user-attachments/assets/a739d3ae-9616-4a96-8c41-6deddb4eae24" />
