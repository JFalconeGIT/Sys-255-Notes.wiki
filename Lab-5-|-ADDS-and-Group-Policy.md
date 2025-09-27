Objectives:
Create an organizational unit (OU) in our domain.
Create a group policy that enforces various options.
Apply settings to the groups and computers in the newly created OU.

Pre-requisites:
Lab 4 is complete and is in a happy place.

***

# OU Structure Creation 

First, open Active Directory Users and Computers from the Server Manager. 

<img width="1788" height="1270" alt="Screenshot 2025-09-26 at 11 27 59 PM" src="https://github.com/user-attachments/assets/9c389de7-f8ea-445b-9370-bb4fd546548a" />

Next, create a new organizational unit and name it SYS255. We will add child OU's for Accounts, Computers, and Groups. 

<img width="1313" height="925" alt="Screenshot 2025-09-26 at 11 29 17 PM" src="https://github.com/user-attachments/assets/0f86c421-9952-4ca8-bb29-afa1ca87e4b5" />

<img width="1313" height="923" alt="Screenshot 2025-09-26 at 11 33 03 PM" src="https://github.com/user-attachments/assets/0c6e658d-31d8-403f-ac61-e92819840d5f" />

***

# Create Users and Groups

Now, within the new SYS255\Accounts OU, create users Alice, Bob, and Charlie. 

<img width="756" height="532" alt="Screenshot 2025-09-26 at 11 43 51 PM" src="https://github.com/user-attachments/assets/ecc81c24-b043-4ca4-b6fa-25d2f94eed2b" />

Drag the WKS01 from the local computers folder to the new SYS255\Computers OU. 

<img width="755" height="530" alt="Screenshot 2025-09-26 at 11 46 09 PM" src="https://github.com/user-attachments/assets/3fb84886-9c5b-4bf2-a3de-7daa02a09a8e" />

Now, within the SYS255\Groups Ou, add a global security group called "custom-desktop" with users Alice and Bob (not Charlie) as members. 

<img width="1186" height="835" alt="Screenshot 2025-09-26 at 11 50 21 PM" src="https://github.com/user-attachments/assets/e2dd5391-8b4e-445b-8681-ab29e074ae37" />

<img width="628" height="709" alt="Screenshot 2025-09-26 at 11 50 01 PM" src="https://github.com/user-attachments/assets/a2f55de3-3512-48c5-bcb2-35d75b057fa9" />

**BEST PRACTICE FOR GROUPS:** 
Many times, organizations will have a number of groups defined in their AD domain. For this reason, it is a best practice to have a naming convention that purposefully describes what the groups do. A lot of times, groups allow or disallow users permission to folders and resources on the network. For this reason, a commonly found group membership is in the form of something like this: _DepartmentName_RW_ACL_ or _GP_WindowsIESettings_ACL_. This gives administrators an idea of what the group is for, and who may need to be a member.

***

# Group Policy - User 

Now we can create a group policy that defines Users level settings. 

<img width="580" height="1041" alt="Screenshot 2025-09-26 at 11 52 59 PM" src="https://github.com/user-attachments/assets/aad150ca-fe92-492f-ac27-b7d48671713f" />

The following screenshot illustrates the relationship between the OU's created in Active Directory and the Policy hierarchy shown in the Group Policy Management window.  The big takeaway is that the group policy window does not show the contents of an OU like accounts and computers, but allows you to apply policy to them.

<img width="1609" height="1143" alt="Screenshot 2025-09-26 at 11 55 17 PM" src="https://github.com/user-attachments/assets/55e4fcab-a20d-4618-bfae-8f0f8bc471cc" />

Notice how there is already a Default Domain Policy. This is what controls that pesky default password expiration and complexity requirements. 

***

# Creating a User Policy 

Select the SYS255 OU and create a new group policy object (GPO) called sys255-desktop. Once created, right click on the object and select Edit.

<img width="1294" height="853" alt="Screenshot 2025-09-26 at 11 57 03 PM" src="https://github.com/user-attachments/assets/93e87273-63e3-4f4f-8780-a67dca198965" />

<img width="1297" height="1140" alt="Screenshot 2025-09-26 at 11 58 23 PM" src="https://github.com/user-attachments/assets/77470362-72c3-44a6-afad-5fe05506a68e" />

Now, this SYS255-desktop Group Policy should only apply to those users in this OU who are members of the custom-desktop security group.  You set this using the security filters section of the group policy.  By default, All Authenticated Users have access to apply and read group policy, we will restrict this through the following steps.

### Step 1. Add the custom-desktop group created earlier to the Security Filter

<img width="1297" height="1136" alt="Screenshot 2025-09-26 at 11 59 28 PM" src="https://github.com/user-attachments/assets/8c346bea-8e78-4800-8e20-2cad37e0b1fe" />

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-48cc36b0-7fff-dad2-0269-8afe9aa8d64e"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Step 2. Remove Authenticated Users from the Security Filter.&nbsp;&nbsp;</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">
💡 For more information on this error message which was a source of consternation among Windows Admins back in 2016, see https://go.microsoft.com/fwlink?linkid=843010
--


</div></b>

<img width="1297" height="1140" alt="Screenshot 2025-09-27 at 12 02 56 AM" src="https://github.com/user-attachments/assets/bb5d8163-ee12-4b9a-a625-aa20a2ef0ba8" />

Step 3, Add Domain Computers

<img width="1295" height="1140" alt="Screenshot 2025-09-27 at 12 03 37 AM" src="https://github.com/user-attachments/assets/dfd2c7c3-09de-4234-b080-8d3d531313d2" />

Step 4.  Delegation tab -> Advanced (Uncheck Apply Group Policy, Select Deny)

<img width="574" height="708" alt="Screenshot 2025-09-27 at 12 05 09 AM" src="https://github.com/user-attachments/assets/77440fd1-fe81-4cfb-96ad-1634faaaf350" />

Once we have defined who this policy applies to, we are now ready to author what the group policy does.

<img width="1300" height="1198" alt="Screenshot 2025-09-27 at 12 07 03 AM" src="https://github.com/user-attachments/assets/3d78cf8a-6d97-442a-9bc5-173603e7a2fb" />

***

This is the bulk of the group policy editor on a Windows server where we can define computer and user settings. Remember: COMPUTER settings are applied when workstations turn on, where USER settings apply after users login. 

There are a handful of settings here that we can define and really control the experience of the workstation in this domain. This is commonly used to control things such as, but not limited to: desktop backgrounds, browser settings, password policies, network shares, printers, redirected folders, Microsoft Bitlocker, application allowed list policies, logon scripts, etc.

# Nuking the Recycle Bin

Your users are revolting against the Recycle Bin, so let’s remove it. 

Find the Remove Recycle Bin icon setting under User Configuration, and click Edit Policy Setting in the group policy editor.

<img width="1233" height="888" alt="Screenshot 2025-09-27 at 12 10 12 AM" src="https://github.com/user-attachments/assets/0adebbcb-9438-4447-b606-1a1a9594ec5d" />

<img width="1077" height="996" alt="Screenshot 2025-09-27 at 12 10 40 AM" src="https://github.com/user-attachments/assets/b7696822-e816-49b7-a5d0-51bfba1328d5" />

Click Apply. Ok, and close the Group Policy editor.

***

# Deliverable 1

Login to WKS01 as Alice, and your desktop should not include the Recycle Bin.  Provide a screenshot showing both your VM name, the lack of Recycle Bin, and the results of gpresult /r (using Alice's account).

<img width="1946" height="1244" alt="Screenshot 2025-09-27 at 12 13 02 AM" src="https://github.com/user-attachments/assets/dec95697-c6eb-47b4-986b-17d4f6cfe49c" />

<img width="1606" height="1143" alt="Screenshot 2025-09-27 at 12 13 56 AM" src="https://github.com/user-attachments/assets/b28fab3a-dadc-4e2a-a9bc-2a19361c8fec" />

***

# Creating a Computer Policy

Unlike User policies that are associated with the logged on user, Computer policies are applied before login and affect the entire system and 
thus any logged in users.

**Disable Last Login**

The default display of previously logged on users is widely considered a security vulnerability, particularly in shared systems.  The next policy will turn off the default display of previously logged in users:

Create and Link a new GPO within the SYS255\Computers OU called DisableLastLogin.

<img width="1297" height="1144" alt="Screenshot 2025-09-27 at 12 17 20 AM" src="https://github.com/user-attachments/assets/cde535be-5b63-44f3-b73f-13ea10ef285d" />

<img width="1298" height="1140" alt="Screenshot 2025-09-27 at 12 18 07 AM" src="https://github.com/user-attachments/assets/47a26884-c70e-4e58-a6f1-23e902e46679" />

The Security Filter on this policy should be applied to Domain Computers (not Authenticated Users) similar to earlier.  Then edit the policy so that the "Do not display last user name" is enabled.

<img width="1300" height="1140" alt="Screenshot 2025-09-27 at 12 19 55 AM" src="https://github.com/user-attachments/assets/6ae5cee1-3c07-4661-b56c-8e0c8eaf3d55" />

<img width="1392" height="853" alt="Screenshot 2025-09-27 at 12 21 08 AM" src="https://github.com/user-attachments/assets/7519fdd8-21b6-4b19-99ac-2fa3cb47bc8c" />

***

## Deliverable 2  
On WKS01, from an elevated domain administrative command prompt, issue the following commands:
gpupdate /force
gpresult /scope computer /r  
Provide a screenshot showing the DisableLastLogin Policy was applied.

Even though you may be logged into WKS01 as the -adm AD power account, you still need to elevate your command prompt or powershell session to “Run as Administrator”.  Try right-clicking over the shortcut for command or powershell.

<img width="1346" height="347" alt="Screenshot 2025-09-27 at 12 24 07 AM" src="https://github.com/user-attachments/assets/74cbe0e2-eb06-450d-befb-8d7999c7ef34" />

<img width="1347" height="1094" alt="Screenshot 2025-09-27 at 12 24 40 AM" src="https://github.com/user-attachments/assets/35948501-b375-4997-8f8d-5e14d038d947" />

***

# Deliverable 3

Sign out of WKS01, and provide a screenshot showing the changes to the login screen.  You should no longer see evidence of the last user who had logged in.

<img width="2165" height="1238" alt="Screenshot 2025-09-27 at 12 25 40 AM" src="https://github.com/user-attachments/assets/e797835c-a5ad-4298-b565-b4a4777ea5f1" />

***

# Tech Journal Entry 

Create a detailed plan of how to prepare for next week’s assessment. This plan should include a Current Network Diagram (example tool: https://app.diagrams.net) containing at least devices, hostnames, IPs, services, and “cabling”.

Firewall:
fw01-jayden
Network adapters to LAN and WAN configured using em0 and em1
pfSense opensource firewall services: acts as gateway, upstream DNS, and firewall
LAN: 10.0.5.2/24
WAN: 10.0.17.103/24

Active Directory:
ad01-jayden
Network adapter to the LAN
A workstation configured with Server Manager to provide Active Directory and DNS services.
10.0.5.5/24

DHCP:
dhcp01-jayden
Network adapter to the LAN
Linux CentOS - only a CLI, no browser
Remote access via SSH or PuTTY
Provides dynamic IP addressing to clients

Workstation:
wks01-jayden
Access pfSense via browser for configurations
Network adapter to the LAN
Client of the DHCP (needs static IP before that)