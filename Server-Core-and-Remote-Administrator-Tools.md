<img width="625" height="87" alt="Screenshot 2025-10-27 at 1 11 15 PM" src="https://github.com/user-attachments/assets/f49b83b9-7ca3-498f-8755-21625fb8364c" />

# Objectives

* Setup a Windows Server Core machine to act as a file server. Use the command line to perform usual local tasks (change IP, server name, etc). 

* Connect to the new server FS01 from AD02 using RSAT and add File Services. 

# FS Requirements

<img width="556" height="168" alt="Screenshot 2025-10-27 at 1 13 32 PM" src="https://github.com/user-attachments/assets/86813445-1216-47a8-a8ad-05a56ecd3f1c" />

***

# Action on Lab

1. You will be prompted to setup a username and password. This is the **Local Administrator** for this server (not the AD Domain Admin, since it is not joined to your AD Domain yet). Be sure to document the userid and password. 

2. Set the IP address settings and the Server name using the command line. The following screenshot is what it will look like. 

<img width="919" height="476" alt="Screenshot 2025-10-27 at 1 19 53 PM" src="https://github.com/user-attachments/assets/a8b9d619-2069-413b-98e9-217d835e759d" />

<img width="922" height="492" alt="Screenshot 2025-10-27 at 1 34 58 PM" src="https://github.com/user-attachments/assets/645207e2-a548-45f1-8445-9d2f515b4cdc" />

<img width="628" height="387" alt="Screenshot 2025-10-27 at 1 35 38 PM" src="https://github.com/user-attachments/assets/8b5b2752-d8ae-44ee-99ea-fbc1d8504d0a" />

3. After changing the server name, reboot the server and then join your AD Domain using sconfig's Domain/Workgroup option. 

<img width="1844" height="984" alt="image" src="https://github.com/user-attachments/assets/caee371d-e6ba-4740-b5eb-44f268fa95e3" />

4. Log into the AD Domain using `-adm` account via the other user option. 

<img width="584" height="145" alt="Screenshot 2025-10-27 at 1 38 47 PM" src="https://github.com/user-attachments/assets/68b61f56-4bae-4ee7-a1ba-93544299e327" />

<img width="969" height="537" alt="Screenshot 2025-10-27 at 1 39 19 PM" src="https://github.com/user-attachments/assets/ff53fa90-fed6-47bf-b936-3c1d5c246dfd" />

***

# Use RSAT to Manage FS02 via AD02

On AD02, within the Remote Server Administration Tools (RSAT) Feature (which is not a Role), add File Service Tools and File Server Resource Manager Tools. Make sure you are logged on to ad02 as your AD Domain named -adm user. 

<img width="625" height="88" alt="Screenshot 2025-10-27 at 1 42 19 PM" src="https://github.com/user-attachments/assets/865c5b25-146a-4228-b0ae-0db418856fc1" />

<img width="728" height="517" alt="Screenshot 2025-10-27 at 1 47 39 PM" src="https://github.com/user-attachments/assets/c3a51cdd-b682-4c80-b2c4-6eca8ae882e6" />

***

## Add FS02 to All Severs

<img width="635" height="488" alt="Screenshot 2025-10-27 at 1 49 33 PM" src="https://github.com/user-attachments/assets/08fc09d1-b8e3-463a-8179-8c96c2f62992" />

<img width="1187" height="373" alt="Screenshot 2025-10-27 at 1 50 19 PM" src="https://github.com/user-attachments/assets/7b8def23-c6fc-45f1-a42d-74a4c54e2264" />

***

## On AD02, create the following OU structure: 

<img width="463" height="296" alt="Screenshot 2025-10-27 at 1 55 29 PM" src="https://github.com/user-attachments/assets/2c9d3514-49c2-4b0f-bdbf-ca8ae1dc7f3e" />

Now create a new Global security group (Sales-Users) in the Groups OU. 

<img width="577" height="297" alt="Screenshot 2025-10-27 at 1 59 10 PM" src="https://github.com/user-attachments/assets/2669314d-22f0-4ff4-9a87-a3b7da58b60c" />

Now create two users (Bob and Alice) as standard domain users, in the new SYS255\Users OU

<img width="446" height="296" alt="Screenshot 2025-10-27 at 2 00 05 PM" src="https://github.com/user-attachments/assets/afc986d6-683c-409a-9fb3-1f97b4360956" />

Finally, add Alice to the Sales-Users group

<img width="781" height="578" alt="Screenshot 2025-10-27 at 2 01 45 PM" src="https://github.com/user-attachments/assets/26bd0133-b7a5-4c6a-a064-0b1372da43bd" />

***

# Use RSAT to add to FS02 and create a Sales Users Share

## On AD02, use the `Add Roles and Features` option on FS02.

<img width="1186" height="365" alt="Screenshot 2025-10-27 at 2 03 15 PM" src="https://github.com/user-attachments/assets/4c55bbf9-9d6c-460d-97b4-f538ee34223b" />

Use the following screenshot to configure roles. 

<img width="724" height="518" alt="Screenshot 2025-10-27 at 2 04 00 PM" src="https://github.com/user-attachments/assets/82486422-823e-4e68-92fb-500c917493c2" />

<img width="623" height="67" alt="Screenshot 2025-10-27 at 2 04 30 PM" src="https://github.com/user-attachments/assets/fe712390-2949-4223-81de-783c37aa7434" />

***

1. Run the following [Net Shell (netsh)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh) command on FS02 to open the firewall for managing the File Server.

<img width="918" height="163" alt="Screenshot 2025-10-27 at 2 10 35 PM" src="https://github.com/user-attachments/assets/638c23c8-b32f-46d6-bad4-64ba8c8671b5" />

2. On AD02, Connect to FS02 using File Server Resource Manager to test the command just ran above. Make sure to select Files and Storage Services > Servers.

<img width="1189" height="274" alt="Screenshot 2025-10-27 at 2 27 00 PM" src="https://github.com/user-attachments/assets/105db662-0363-4463-8db4-68de9b629930" />

<img width="1188" height="272" alt="Screenshot 2025-10-27 at 2 27 13 PM" src="https://github.com/user-attachments/assets/a8119a3b-3839-43ad-bae6-37044ff519b9" />

***

# Create a new share on FS02 using [Server Manager](https://learn.microsoft.com/en-us/windows-server/administration/server-manager/server-manager)

<img width="625" height="277" alt="Screenshot 2025-10-27 at 2 28 19 PM" src="https://github.com/user-attachments/assets/a36dbf2e-66e8-4ea0-aab9-554323a4fe25" />

Launch Server Manager and create a New Share:

<img width="556" height="458" alt="Screenshot 2025-10-27 at 2 29 37 PM" src="https://github.com/user-attachments/assets/83a6699e-80e1-462c-9db4-898f1568621c" />

Choose the SMB Quick Share option.
Choose the fs02 server, and leave the Select by volume options alone.

<img width="706" height="520" alt="Screenshot 2025-10-27 at 2 30 39 PM" src="https://github.com/user-attachments/assets/a4485f8f-7268-4219-bb1c-8a0c373e3666" />

Create a share named Sales, & take note of the **Local** and **Remote** paths to the share:

<img width="702" height="517" alt="Screenshot 2025-10-27 at 2 31 49 PM" src="https://github.com/user-attachments/assets/d0a75f5d-7937-4230-bb5a-2c601ee5857f" />

Next and Finish the remaining Configure Share Settings. 

<img width="703" height="518" alt="Screenshot 2025-10-27 at 2 32 51 PM" src="https://github.com/user-attachments/assets/4d157624-4e95-4f46-8dd1-21cfaa2e7294" />

For customized permissions, assign the Sales-Users Group created earlier with Full Control Custom Permissions to the share. Remove "Everyone access to the Share."

<img width="710" height="485" alt="Screenshot 2025-10-27 at 2 46 19 PM" src="https://github.com/user-attachments/assets/e9c5ec07-c8f7-41c2-bb3f-59bed6c8faee" />

Test access for Bob and Alice: 

Test access to the \\fs01-yourname\Sales while alternately logged into WSK02 as Bob and as Alice.  Provide screenshots showing that Alice can write and read from \\fs01\Sales and that Bob cannot.
