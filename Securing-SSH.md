This lab will disable remote access as root. 

# Disable SSH Root Login

<img width="695" height="681" alt="Screenshot 2025-09-22 at 9 36 57 PM" src="https://github.com/user-attachments/assets/fd86d269-c21c-45ab-9fa5-b6997fe76569" />

<img width="313" height="90" alt="Screenshot 2025-09-22 at 9 44 53 PM" src="https://github.com/user-attachments/assets/26243c7f-6f40-477b-9fda-dbaee42730e2" />


Deliverable 1.  Once you are convinced that root can no longer login, provide a screenshot that shows how this failure was captured in the logs (there are 2 usual locations):

<img width="624" height="200" alt="Screenshot 2025-09-22 at 10 03 40 PM" src="https://github.com/user-attachments/assets/fa97de3c-5cf4-4a23-8d29-5279fc7fe9cf" />

Deliverable 2.  Figure out how to determine what root’s uid (user id) is.  What is it and based on the logs, what logic is used to prevent root's login?

You can determine the root user’s identification (UID) and group ID (GID) by using the cat command and examining the /etc/passwd file amd doing a grep search for root. This file contains user information.

The UID is the third field and the GID is the fourth field, both 0 in this case. This is because in CentOS, and most Linux distributions, 0 is reserved for the root user. Looking at the failed log attempts, the log-in by root user failed because the uid was less than or equal to 1000. In this case, the UID for root is 0, and therefore could not log in. The logic behind securing root SSH login is by not allowing users with an ID of less than 1000 remote SSH into the system. According to the reference article, “In Ubuntu and Fedora, UID for new users start from 1000” – so, other users should be able to remote in, just not the root user.

<img width="264" height="19" alt="Screenshot 2025-09-22 at 10 08 49 PM" src="https://github.com/user-attachments/assets/98eea181-9c5b-4313-9dd1-446540204534" />

Deliverable 3. describe the difference between /var/log/btmp and journalctl -u sshd.

The /var/log/btmp file and journalctl -u sshd command both track authentication-related events but differ in scope and format. /var/log/btmp is a binary file that records failed login attempts across all system authentication methods, not just SSH, and requires the lastb command to read. In contrast, journalctl -u sshd retrieves text-based logs specific to the SSH daemon (sshd), including both successful and failed logins, session details, and errors, from the systemd journal. While /var/log/btmp is ideal for auditing failed logins system-wide, journalctl -u sshd offers detailed SSH-specific insights for troubleshooting and monitoring.
