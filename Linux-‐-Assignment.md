For this assignment I will be using my dhcp01 machine to learn and get more familiar with Linux and Linux commands. 

# Questions: 

## List five common Linux directories and briefly state their purpose?

/bin - Contains essential user binaries, executable programs available to all users (ls, cp, and mv). 

/etc - Stores system-wide configuration files. These files control different aspects of the system's behavior, including network settings, user accounts, and service configurations. 

/home - Servers as the default location for user home directories. Each user has a subdirectory within /home where they can store their personal files (/home/jayden). 

/var - Contains variable data files, meaning files whose content is expected to change frequently during system operation. This can include log files, mail queues, and temporary files for services (/var/log, /var/mail, /var/tmp). 

/usr - Contains user binaries, libraries, documentation, and other read-only data that aren't critical for the system to boot or function in a minimal environment. It's a large directory that houses many applications and resources. 

***

## Which command would you use to change directories to /etc/sysconfig/network-scripts/?  Provide a screenshot of the command and a listing of the contents of that directory.

You would use the cd command to enter the directory, and the ls command to see the listing of the content. 

<img width="505" height="201" alt="Screenshot 2025-09-11 at 1 33 30 PM" src="https://github.com/user-attachments/assets/9365c80b-2967-4581-bda9-96a8ad8c93dc" />

***

## Figure out how to create a directory called "assignment" within your /home/yourname/sys255 directory.  What command would you use to copy the /etc/hosts file to your new directory?  Provide a screenshot of the tree command executed from your home directory.

First, we want to navigate to the sys255 directory, this will make it easier to create the directory. 

<img width="359" height="138" alt="Screenshot 2025-09-11 at 1 36 15 PM" src="https://github.com/user-attachments/assets/d7abe1a9-576c-46fc-9943-8c4d1d6611fa" />

Next, we want to copy the /etc/hosts file into this new assignments directory.

<img width="618" height="150" alt="Screenshot 2025-09-11 at 1 38 34 PM" src="https://github.com/user-attachments/assets/962da3fb-83ef-4fa9-a34f-0ee23fc20634" />

To copy we use the cp command and make sure to put the file we are copying before the directory we want to copy to. 

<img width="397" height="233" alt="Screenshot 2025-09-11 at 1 39 55 PM" src="https://github.com/user-attachments/assets/ba7da96f-b567-4dc0-887a-e0e1d58a33fc" />

***

## What are the two major text editors used in Linux?  Provide a screenshot of ~/sys255/assignment/hosts in each of these editor. 

Two of the mainly used text editors in Linux is nano and Vim. 

<img width="423" height="20" alt="Screenshot 2025-09-11 at 1 43 52 PM" src="https://github.com/user-attachments/assets/a578905f-bf50-4081-83ad-b41cf619ad30" />

<img width="745" height="155" alt="Screenshot 2025-09-11 at 1 44 13 PM" src="https://github.com/user-attachments/assets/5939bfc7-ae4d-46b2-b9be-f2777767efe5" />

To edit using nano, we must first install it using: 
`sudo yum install nano`

<img width="721" height="579" alt="Screenshot 2025-09-11 at 1 47 12 PM" src="https://github.com/user-attachments/assets/f4c368b7-160c-4918-9ccc-5efd8376efa5" />

Now we should be able to edit using nano. 

<img width="745" height="802" alt="Screenshot 2025-09-11 at 1 49 37 PM" src="https://github.com/user-attachments/assets/60d4eb10-b4dc-48d6-b6ec-7a090ebf344a" />

***

## Which file contains a list of user accounts in Linux?  Use the cat command to provide a screenshot of the contents of this file.

<img width="626" height="369" alt="Screenshot 2025-09-11 at 1 52 34 PM" src="https://github.com/user-attachments/assets/0757bf13-7a93-4241-b24c-69e171d88fbd" />

***

## Which command would you use to create a user account named champlain and set its password.

To create a new user we would use `sudo adduser champlain`, and to change the password we use `sudo passwd champlain` which will require you to input the new password. 

<img width="455" height="139" alt="Screenshot 2025-09-11 at 1 55 43 PM" src="https://github.com/user-attachments/assets/cf097788-d51e-46e6-8ced-9198e9d30869" />

***

## Which command is used to search for words or files as a pipe ("|") after a command (example: command : ______ search).  Provide a screenshot where you search the concatenated (cat) output of the file from #5 for your username.

The "grep" command is used to search for words or files with the pipe command. 

<img width="624" height="267" alt="Screenshot 2025-09-11 at 2 02 46 PM" src="https://github.com/user-attachments/assets/7bc91fa6-cc3a-4872-ac23-3b661a8988af" />

***

## In your own words, please list out the process for setting a static IP address on CentOS Linux  (you did this in the lab and it is documented in the video and the wiki links)  Provide a link to your tech journal article.

I personally, set up my static IP config using the "nmcli" command. 

1. From the user directory I input: 

`sudo nmcli con mod ens18 ipv4.addresses 10.0.5.3/24`

`sudo nmcli con mod ens18 ipv4.gateway 10.0.5.2`

`sudo nmcli con mod ens18 ipv4.dns "10.0.5.5"`

`sudo nmcli con mod ens18 ipv4.dns-search "jayden.local"`

`sudo nmcli con mod ens18 ipv4.method manual`

This is how I set up my IP configurations on my dhcp machine. 

https://github.com/JFalconeGIT/Sys-255-Notes/wiki/LAB-3-‐-Linux-Configuration

***

## What is a shell in Linux? 

A shell is the actual program/service that runs the command line interface providing users interaction with the operating system. 

***

## What is the difference between su and sudo -i?

su allows users to switch to the root and perform administrative tasks. In comparison, sudo allows users to run specific commands with elevated privileges without having to completely switch users. 

***

## You know parts of the command you want to use to accomplish something, yet need to know more about the command and what options there are first. Where can you look in Linux to find additional information about a specific command?.  Provide a screenshot where you find more information about the "tree" command.

You can find a lot of information about linux and its commands from the manual pages. You can access these online or straight from the CLI using `man (command)`.

In this instance I used `man tree`, which then brought me to the manual page. 

<img width="741" height="810" alt="Screenshot 2025-09-11 at 2 14 42 PM" src="https://github.com/user-attachments/assets/ea1a53a0-3b70-47e3-bf4f-ee9a5bcde924" />

***

## What command would you use (be specific) to find out who is logged into the computer right now.  Provide a screenshot.

You can use the `who` command to see who is currently logged into the computer.

<img width="427" height="78" alt="Screenshot 2025-09-11 at 2 16 54 PM" src="https://github.com/user-attachments/assets/deb4c518-0a3a-47cd-b6d2-d293a047d819" />
