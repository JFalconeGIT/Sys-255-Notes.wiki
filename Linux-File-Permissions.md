An understanding of basic linux linux user, group and file permissions is necessary to build, deploy and secure linux systems.  This companion video and our friends at google should provide enough information for you to properly secure the /accounting and /management directories on dhcp01.

***

# Helpful Linux Commands

* groupadd (groupname) adds a new group
* usermod -aG (groupname) (username) adds a user to a group > a is for append, G is for group
* adduser adds a new user
* mkdir /(directoryname) adds new directory
* rmdir /(directoryname) removes directory
* su (username) switch user
* passwd (username) changes user's password
* ls -ld /(directoryname) view the permissions for a directory
* ls -l /(directoryname) view all files and permissions within a directory
* echo (word) > something.txt saves the word to the new file you're creating
* chgrp (group) /(directoryname) changes the group of the directory Follow the directory by a file to change individual file group.
* chown (group) /(directoryname) change ownership of the file. Follow the directory by a file to change individual file ownership.
* cd ~ switch to home directory
* chmod (ugo)(-+)(rwx) file allows to change the permissions of the file for the owner (u), group (g), and others (o). RWX is read, write, execute

***

# Add Users

<img width="311" height="115" alt="Screenshot 2025-09-22 at 4 30 26 PM" src="https://github.com/user-attachments/assets/8a5b7fc9-383a-4c60-b05c-656e5a200bbf" />
<img width="644" height="46" alt="image" src="https://github.com/user-attachments/assets/44d1dd78-d741-4062-b01d-374aefe905ec" />

First, PuTTY into the dhcp01 machine. Login and use sudo -i to create a privileged root user session. As you can see in the image above, we want to create the new users bob, alice, charlie, and fred. 

Next we set passwords for each user using the passwd command. 

<img width="475" height="270" alt="Screenshot 2025-09-22 at 4 33 51 PM" src="https://github.com/user-attachments/assets/44fa7cf1-64bf-418b-9609-bf77656e43bc" />
<img width="476" height="85" alt="Screenshot 2025-09-22 at 4 45 45 PM" src="https://github.com/user-attachments/assets/db69b172-b6a2-4b84-bc75-c568dc770d20" />

***

# ls Commands 

<img width="560" height="52" alt="Screenshot 2025-09-22 at 4 48 25 PM" src="https://github.com/user-attachments/assets/99aba5b2-c052-4b96-9287-1e6668089fd7" />

Using the ls /home command shows all the users on the system. 

<img width="479" height="65" alt="Screenshot 2025-09-22 at 4 50 04 PM" src="https://github.com/user-attachments/assets/15a06849-52e4-4153-96e6-aac7abb568b4" />

ls -ld /home shows all the permissions for the directory. In the screenshot it shows the permissions for the /home directory, and permissions for the /home/alice directory.

The command shows that alice is both the owner and the group of this directory at this time. The command also shows that alice as a user has full permissions (rwx). However, there is no group, or other user permissions. These permissions can be changed for both directories and files. 

***

# Groups Configuration

## Creating Groups 

Now we want to create the marketing and management groups. 

<img width="363" height="35" alt="Screenshot 2025-09-22 at 8 06 01 PM" src="https://github.com/user-attachments/assets/3fdb99cd-90bf-4cc8-bb6c-e73c04dfc3c0" />

## Adding Users to Groups

Now we want to add users to their designated groups. 

<img width="441" height="54" alt="Screenshot 2025-09-22 at 8 10 45 PM" src="https://github.com/user-attachments/assets/5d867cd3-15b0-4f6a-ba0e-f2ed0c0ef89b" />

***

# Directories 

## Create Directories

Now we must create the marketing and management directories for files specific to users in those groups. 

<img width="398" height="37" alt="Screenshot 2025-09-22 at 8 16 30 PM" src="https://github.com/user-attachments/assets/6e6bbcc9-04a3-4a4f-a189-070f74d323d2" />

## Check Directories 

Make sure the directories were created. 

<img width="521" height="409" alt="Screenshot 2025-09-22 at 8 19 14 PM" src="https://github.com/user-attachments/assets/668f36cf-4aa4-4ac5-92d4-09cb5c2b18e4" />

## Manage Directories 

We want to make the marketing group only able to access the marketing directory. 

<img width="467" height="104" alt="Screenshot 2025-09-22 at 8 27 22 PM" src="https://github.com/user-attachments/assets/438a65e8-ee13-4ed3-899d-39ccf8ac382c" />

***

# Control Issues

1. Only the marketing group should have access to a file I create called /marketing/newproducts.txt

<img width="718" height="305" alt="Screenshot 2025-09-22 at 8 51 30 PM" src="https://github.com/user-attachments/assets/585f59a5-237a-4326-8bfc-f0e7b1c50794" />

2. Bob and Charlie should be able to see newproducts.txt, but only Fred should be able to modify the file

<img width="459" height="23" alt="Screenshot 2025-09-22 at 9 04 10 PM" src="https://github.com/user-attachments/assets/7a6eef58-9a78-4552-acc2-5de6848bdc3b" />

3. Alice is the manager. The new file, ~/management/bobreview.txt should only be modified by only Alice, and should be only accessible by the management group

<img width="568" height="328" alt="Screenshot 2025-09-22 at 9 24 30 PM" src="https://github.com/user-attachments/assets/12fb75d6-c9a8-4d35-b36a-3f5acb532a65" />

