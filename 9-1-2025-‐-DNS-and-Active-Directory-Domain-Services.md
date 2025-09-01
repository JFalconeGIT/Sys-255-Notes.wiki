**# Microsoft AD**

***

**## AD Core Services**
* Active directory Domain Services (AD DS) 
* DNS (if DNS is not available, Microsoft will install it during set up).

***

**## DNS**
DNS is everywhere, so best spend cycles digging into it. 
DNS connects IPs to a network or specific name. 

**### Domain is a singular concept. **

***

**## DNS - Record Types:**

1. A - Address Record used to resolve a **name **to an **IPv4 address** (the most common record). 
2. CNAME - Canonical Name Record used to **alias** one name to another. 
3. AAAA - Address Record used to **resolve** a **name** to an **IPv6 address**.
4. PTS - Pointer Record used to **resolve** IPv4 address to a name (inverse query).
5. MX - Mail Exchange used to identify the email servers for a domain. 
6. SRV - Service locator used to locate services such as SIP servers, conference servers or other services.

***

Dependent on resolution and name: But how do we troubleshoot? 

Use Traceroute command to the DNS server IP. ex) 8.8.8.8

***

What is the point of attack? 

The main points of attack on a DNS server are its core functions—the resolution process, the cache, and the configuration settings. By targeting these areas, attackers can disrupt services, redirect traffic to malicious sites, and steal sensitive data. 

***