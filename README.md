# WEEK-4-NETWORKWALKS-Black-Box-Testing-on-Mediroza-Hospital-
A Penetration Testing report on Mediroza Hospital website with permission granted by Networkwalks for Week 4 projects 
PENETRATION TESTING REPORT: NETWORKWALKS WEEK 4; Meditoza Hospital Black Box Testing 


PENTESTER NAME 
Sanusi Najibat
DATE
28th of November, 2026
MODULES COMPLETED 
W4 Black Box Penetration Testing 
CLIENT/TARGET 
Mediroza Hospital 
PERMISSION SECURED FROM CLIENT 
Yes 

LIABILITY DISCLAIMER 

I have performed these activities only on the systems & devices where I had secured written permission or the devices/systems that I own myself. All these materials are for education and research purpose only. Do not use anything from here to break the law. Every action you take is your own responsibility. Misuse can lead to criminal charges, heavy fines, loss of your job and a permanent record. In most countries unauthorized access is a crime even when nothing is damaged.

INTRODUCTION/ PROJECT SUMMARY 
This report contains black box penetration testing activities completed in the 4th week of the internship program with Networkwalks. This lab had the following primary activities:
	1	Milestone 1 — Initial Access
	2	Milestone 2 — Crack the Encryption
	3	Milestone 3 — Deep Reconnaissance
	4	Milestone 4 — Penetration Testing Report This report documents my hands-on experience and a step-by-step guide on how tested for vulnerabilities in the system.
TOOLS AND TECHNOLOGIES
The lab provides an isolated and controlled environment for cybersecurity learning and authorized security testing.

TOOL
PURPOSE
Kali
This test was performed in the virtual box
whois
To gather information about Mediroza hospital website’s domain, such as its owner, registrar, registration and expiry dates.

whatweb
To identify technologies powering Mediroza Hospital website, such as its CMS, web server and frameworks

Nmap
To discover devices, open ports and services running on Mediroza Hospital network.

Curl
HTTP header and server information gathering.
NetworkWalks Hash-Calculator
Used this to find the hashing for encrypted documents
NetworkWalks Password-Cracker
Used to break 

MILESTONE 1 : INITIAL ACCESS 
The goal was to get access to the any of the login pages and gather any information I can on the target. The first thing I did was to perform basic reconnaissance using all the footprinting steps I learnt in week 2. I gathered information on the firewall type using waw00f, I also used the 'whois' command to get information on domain registration and other target information that I felt would be useful, ‘whatweb’ was also used to know the technology powering the website which was litespeed then Nmap was used to scan the IP address for open ports. I started the project using brute force which after a bit of research, showed that the server might block me out if I try too many attempts.
Then I decided to use the robots.txt file that all web browsers - it shows what pages can or cannot be accessed in a website.

But during the period where I was trying brute force, I noticed a weakness with the patient portal.  When going into the patient portal, it explicitly tells you what is wrong (username is wrong), which should not be so; it is supposed to give general info so that bad actors would not be able to guess which info they have is wrong or right (login failed). So then I decided that getting a username would be easier. Used the username, entered in any password and then decided the SQL Injection would be able to break the login page.

Got into the patient portal and downloaded the Encrypted documents.

MILESTONE 2: CRACKING THE PASSWORD 
Cracking the encrypted document was much easier and took the least amount of time. The first thing that was done was to get the hash of all the encrypted documents using the Networkwalks Hash Calculator. Once that was achieved, the password cracker was used (you can also use Johnny at this step but the networkwalks tool was used for this project). I also had to use multiple directories/wordlist to get the right password for all three documents.

MILESTONE 3: DEEP RECONNAISSANCE 
At this point I was told to get some more private information on the hospital website, so I opened a cmd terminal in the documents that have now been unlocked and I used this command 'exiftool report3_open.pdf ' to know if some information was moved or where they are located. This led me to the /old file from the roborts.txt previously. Searched https://medirozahospital.com/old/ and it loaded up the back end information and the hidden server.

This information can also be copied and saved on my personal device and fine-tuned to be sold to bad actors.

CONCLUSION
The overall vulnerability of the system is very high to bad actors!! This assessment found a complete attack chain from the login page to highly sensitive internal data. No sophisticated tools or knowledge were required. All vulnerabilities found in this report are well-known and have well-established fixes. I recommend the client address all Critical and High findings immediately before the system is used to store or serve real patient data.





