## Arbitrary File Read on Checkpoint Security Gateway [CVE-2024-24919]



This is an alert for a vulnerability made public in May 2024. The vulnerability potentially allows an attacker to read certain information on Internet-connected Gateways with remote access VPN or mobile access enabled.

The initial alert is listed below.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic1.png)

First I'm going to engage is some fact-finding. I looked up both IP addresses in Log Management and Endpoint security. The Checkpoint Firewall(172[.]16[.]20[.]146) shows several logs of this event.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic2.png)

Port 4433 isn't a commonly used port. A quick google search showed this port being used by some Trojans, but I'll validate that in a bit.

The last log shown in the search is an access log showing details on the files that have potentially been read by the attacker.


![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic3.png)

The traffic from the 203.160 IP addresses show a 200 response on a POST request targeting "etc/passwd" and a 403 response targeting "etc/shadow". This looks very worrying, because on Linux machines "etc/passwd" contains a list of users and  "etc/shadow" contains encrypted passwords.

It definitely appears the attacker might have accessed usernames for this gateway. 


I ran a filtered search on email security to look for any indication of this being a red team exercise and it doesn't appear that it is.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic4.png)

I next checked the LetsDefend TI, VirusTotal and Cisco Talos for more information related to this IP Address.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic5.png)

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic6.png)

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic7.png)

The IP in question doesn't appear to be legitimate. 


From here, I started the playbook.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic8.png)

Reviewing the alert again, this alert was triggered because an external IP sent a HTTP POST request to the client/MyCRL endpoint containing a file path that indicates a directory traversal attack(../../../../etc/passwd). 

I found this article which does a good job of explaining how this attack is carried out.  
https://www.intruder.io/blog/cve-2024-24919-check-point-security-gateways-vulnerability-explained

Next, I need to make sure I have the data needed to understand these events.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic9.png)

So far I have:
172[.]16[.]20[.]146(Checkpoint Firewall, "CP-Spark-Gateway-01")
203[.]160[.]68[.]12(External Attacker IP)
203[.]160[.]68[.]13(External Attacker IP)

The last login for the CP-Spark-Gateway-01 firewall was June 5th, which fortunately was before this attack occurred. This is good news since that means the attacker hasn't been able to use the credentials they stole(yet). 


Next, I'm asked to review the HTTP traffic. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic10.png)

Within the access logs there were two logs of serious note. 

203[.]160[.]68[.]12 : - - [06/Jun/2024:15:12:45 +0000] "POST /clients/MyCRL HTTP/1.1" 200 1256 "aCSHELL/../../../../../../../../../../etc/passwd" "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:126.0) Gecko/20100101 Firefox/126.0"

203[.]160[.]68[.]13 : - - [06/Jun/2024:15:14:02 +0000] "POST /clients/MyCRL HTTP/1.1" 403 314 "aCSHELL/../../../../../../../../../../etc/shadow" "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:126.0) Gecko/20100101 Firefox/126.0"

The first log shows an HTTP POST request to the Firewall receiving a 200(Success) response on a directory traversal to etc/passwd. This will provide a list of usernames.

The second log shows an HTTP POST request to the Firewall with a 403(Forbidden) response on a directory traversal to etc/shadow. This tells me that the attacker failed to retrieve the encrypted passwords. If it was successful, the attacker could theoretically crack the hashes and have full sets of credentials to access this gateway. 

Next in the playbook…

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic11.png)

The traffic is definitely malicious. 

Moving on, I need to identify the attack.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic12.png)

The presented attacks don't seem to fit. Local File Inclusion would be the closest, but that would involve some kind of execution on the Gateway. Directory Traversal on the other hand allows for read access on files that shouldn’t be publicly accessible. IDOR could have been another option, but the attacker isn't manipulating identifiers in order to access the material.

I selected "Other" because this is best described as Directory Traversal.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic13.png)

After reviewing email, Logs and Endpoints it doesn't appear that this is part of a planned test.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic14.png)

The traffic is definitely coming from the internet and towards Company resources.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic15.png)

Reviewing the endpoint, I do not see anything listed in the command history and none of the processes shown match the time frame of the attack. I can also see that the last login date shows as occurring before the attack took place.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic16.png)

The attacker was successfully able to get a list of users, but not passwords. There is no evidence the attacker was able to authenticate to the gateway and no malicious actions appear to have been taken. Since the Directory Traversal was succesful for getting usernames, I still selected "Yes".

Does the device require containment?

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic17.png)

It sure does. It's possible that there are default username & password combinations that can still be abused.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic18.png)

 Next, I add my artifacts.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic19.png)

Next, does the attack require escalation?

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic20.png)

Yes, this does require some escalation. The logs show that the CVE was successfully exploited, and usernames were exposed. This should warrant some further action from the team.

I recapped my notes.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic21.png)

I closed the alert as a true positive.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic22.png)

LetsDefend says I did a great job.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/e523fec45a6c81816e411ac090e7834b387b90f0/SOC%20Tickets/SOC287ArbitraryFileRead/pic23.png)





