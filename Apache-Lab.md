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

Now provide a screenshot that shows: 

1. The console logged in as a named sudo user and the elevation to root. The hostname should be set. The DNS should also be properly configured. 
2. nslookup to 10.0.5.10, while grepping the hostname to target results. 
3. Finally, ping champlain.edu, grepping the string "packet" to target results. 

