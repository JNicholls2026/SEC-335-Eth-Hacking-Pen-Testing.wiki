# Lab 2.2 - Port Scanning 2

**Windows 10 IP: 10.0.17.152**

**Kali IP: 10.0.17.126**

## ICMP and Windows 10

**Deliverable 1.  Observe and repeat the following interaction between Kali and your win10 system (substitute your IP addresses).  Provide screenshot(s) similar to the one below that show:**

1. Determine your Windows 10 IP address (.131 in the example)
2. Ping Windows 10 from Kali (it should fail)
3. Ping Kali from Windows 10 (it should work) Use the 10.0.17.x address!
4. Wireshark on eth0 (not wg0) using a capture filter for your windows host ip address
5. nmap against tcp/9999
6. results indicate filtered
7. display your wireshark capture, there should be an ARP request (this is how the host was found, not ICMP!)

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/913f877c-e2a3-4298-b8b5-c6fb20b0009b)

## Nmap Service Identification

Nmap uses a simple text file to make an initial guess as to the service.  As you see above port 9999 is associated with the abyss services.  Don't read too much into that.  The following screenshot shows you why.

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/a032c16f-2b22-4182-b6d9-679bbe6290f5)

## Remote Desktop

Figure out how to enable Remote Desktop Services on your windows 10 system using the gui, powershell or the command prompt and conduct an nmap scan against the rdp tcp port from your kali system.

**How to:**

select Start > Settings > System > Remote Desktop, and turn on Enable Remote Desktop.

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/d3680222-854c-4be7-a4b6-0d2a9d747369)

Deliverable 2:

Show the nmap command and results similar to the one below.

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/17e84fea-8f91-4c7c-b93b-40ae8e01478e)

Deliverable 3:

On Kali, make sure xfreerdp is installed and figure out how to initiate an RDP session to your windows box.  Provide a screenshot similar to the one below.

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/08267ad5-f75f-44bc-b94d-bda53543e4d3)

## Version Detection

nmap can go the extra mile and attempt to get specific version information on a system.  Let's try a couple techniques against the RDP port.

**Deliverable 4.  Add the -sV flag to your previous nmap scan against rdp on windows 10 and provide a screenshot similar to the one below (include your nmap command).  You will note a bit more verbiage than seen without the flag.**

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/d680ee3f-34be-4ef5-9b22-ab45efc20eaa)

## OS Detection, Version Detection, Script Scanning and traceroute

**Deliverable 5.  Replace -sV with -A to attempt to derive more information on the host and exposed service.  Provide a screenshot similar to the one below.  You will notice that the rdp-ntlm-info script provides a good deal of information (1) and that the OS detection output is not very accurate at all.**

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/e48bfd03-a546-43c8-8a9e-807e6a43a647)

**Deliverable 6.  Run an nmap scan against your windows 10 system.  Only target tcp ports 1-6000.  Provide a screenshot showing your command and output.**

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/a3d235fb-a419-49d9-b098-887ea641e661)

## More open ports

**Turn on file and print sharing**

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/c1b81dfc-cf68-45f0-adef-f99ea86a5060)

**Deliverable 7. Rescan ports 1-6000.  Provide a screenshot similar to the one below that shows your command and results.  You will note that 3 new ports have been exposed.**

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/d8a9f7b8-83ed-4000-9463-1a3513a4e9d0)

**Deliverable 8. Figure out how to run a version scan against only the ports exposed above.  Provide a screenshot showing your nmap command and the output similar to the one below.**

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/6b1fcd79-f1d7-4221-892c-7ba503342506)

**Deliverable 9. Increase the output by running OS Detection, Version Detection, Script Scanning and traceroute against the exposed ports from your previous scan. Provide a screenshot showing your command and output similar to the one below. You will notice we have smb and netbios related information.**

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/43f5b70c-d08d-491f-a3ca-54f9388deda7)

### Reflection (Deliverable 11)

Through the process of completing this lab I learned that most things you struggle with you are simply overthinking. I spent far too long figuring out how to add the traceroute parameter to nmap until I found out it was literally just --traceroute.