# Linux Configuration Lab

## Networking dhcp01

In this lab we will be using the dhcp01 VM. Make sure this VM is configured to use the LAN interface for the network connection. 

First I had to create a privileged user to be able to edit the network configurations. 

<img width="410" height="240" alt="Screenshot 2025-09-10 at 8 56 59 PM" src="https://github.com/user-attachments/assets/0f7f2175-4e6d-4b6b-b909-2eab82f761ed" />

Next I have to sign-in to that user to change the network configurations. 

<img width="447" height="93" alt="Screenshot 2025-09-10 at 9 24 35 PM" src="https://github.com/user-attachments/assets/9d4ff5dc-50d8-49c0-8e90-a818bab365d4" />

In the image above you can see that im logged into my new user that I also put into the wheel group. 
***

## Configuring dhcp Network Settings

<img width="622" height="203" alt="Screenshot 2025-09-10 at 9 09 14 PM" src="https://github.com/user-attachments/assets/8ddad1f8-0b9d-4483-98ec-29ea9430fc9f" />

<img width="570" height="239" alt="Screenshot 2025-09-10 at 9 42 08 PM" src="https://github.com/user-attachments/assets/f502a333-8800-4b21-9aa1-0bcc1ea85874" />

<img width="799" height="525" alt="Screenshot 2025-09-10 at 10 25 31 PM" src="https://github.com/user-attachments/assets/7e770bb2-419d-42da-85c5-c12d8655f718" />

We also want to make sure the configuration is worked, and that the device is connected. 

<img width="432" height="87" alt="Screenshot 2025-09-11 at 12 31 14 PM" src="https://github.com/user-attachments/assets/cc85de81-77a5-4dbe-a571-9aaf6a33a322" />


After completing this configuration we should be able to ping google.com, fw01, and ad01. 

<img width="571" height="155" alt="Screenshot 2025-09-10 at 10 29 58 PM" src="https://github.com/user-attachments/assets/d14fa4bd-d90a-49c9-aaa0-591e3c3fc3b0" />
<img width="684" height="246" alt="Screenshot 2025-09-11 at 12 33 05 PM" src="https://github.com/user-attachments/assets/a92fb679-15b6-4c38-b453-dd74db00df4c" />

***

## Create a PTR record

Take a look at last week's lab, and figure out how to add A and PTR records for dhcp01 to the DNS configuration on ad01.  Test this by issuing a ping from wks01 to dhcp01 using the undistinguished hostname.

<img width="411" height="231" alt="Screenshot 2025-09-11 at 12 42 12 PM" src="https://github.com/user-attachments/assets/d675b545-5d0a-401a-a118-d795d8464e42" />

The image above shows the successful ping of dhcp01-jayden from the wks01 VM. 

***

## Remote Access from ad01

Systems Administrators will typically manage linux systems remotely via SSH (Secure Shell).  An application called PuTTY was popular for this purpose and can still be optionally installed.  Fortunately, Windows 10 now ships with an SSH client and we’ll use this.

<img width="510" height="158" alt="Screenshot 2025-09-11 at 12 45 59 PM" src="https://github.com/user-attachments/assets/e8adab2d-e857-4c61-881e-5f23ab195604" />

Here you can see that I was able to successfully ssh into the dhcp01 client. 

***

## Navigation and sudo

When you login via SSH or locally, you land in the logged-in users home directory (~).  The pwd command shows you this. You can see this in the image after we ssh into the client. 

There's a list of commands that can show information, help navigate the system, or can even change information and edit files. 

<img width="627" height="757" alt="Screenshot 2025-09-11 at 12 49 28 PM" src="https://github.com/user-attachments/assets/bacaa0e8-7dfb-46a2-8b06-bda9f583ab33" />

<img width="626" height="660" alt="Screenshot 2025-09-11 at 12 49 46 PM" src="https://github.com/user-attachments/assets/6ceeeb39-8dfc-418b-920b-78705db03d9a" />

<img width="627" height="259" alt="Screenshot 2025-09-11 at 12 49 58 PM" src="https://github.com/user-attachments/assets/389016af-69ed-4c39-b3e4-47857108f1f7" />

***

## History 

The final and maybe most important thing we cover in this lab is the history command. This command will show the user any command typed at the command line. 

<img width="286" height="144" alt="Screenshot 2025-09-11 at 12 54 21 PM" src="https://github.com/user-attachments/assets/67241f1e-8e2a-44f0-bec7-8f0f22792e24" />
