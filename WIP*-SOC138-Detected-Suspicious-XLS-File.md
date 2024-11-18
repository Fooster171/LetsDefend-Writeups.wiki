## Detected Suspicious XLS File

This alert appears to be a detection of a suspicious file behavior or hash on a user machine. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic1.png)

For this ticket I was supplied a copy of the file that was detected. Instead of attempting to download the file(which would immediately get flagged by my AV). I first attempted to load this file into AnyRun myself, but the results didn't return much to work with within the playbook prompts. I then noticed the date of March 13, 2021 and decided to look for uploads from around that time frame. For anyone attempting this lab exercise themselves, I would recommend doing the same.

Here is a link to an AnyRun report with what appears to be results closer to what this lab exercise intended:
[Analysis ORDER SHEET & SPEC.xlsm (MD5: 7CCF88C0BBE3B29BF19D877C4596A8D4) Malicious activity - Interactive analysis ANY.RUN](https://app.any.run/tasks/3dd57ce1-a9af-45ef-b492-0015af93b586)

Here is the chain of events as presented by AnyRun:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic2.png)

On launch, it appears that this excel file first runs "cscript.exe" which then makes several web requests to a unknown domain. This is common behavior for malicious files to make an attempt at contacting a command & control server or to retrieve additional malicious files.
 
![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic3.png)

Here is Cisco Talos' reputation for this domain.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic4.png)


After these requests, there is an attempt to run several visual basic scripts that are dropped into a temporary folder. It appears that "EDNETD32.exe"(A legitimate windows process) is responsible for executing these scripts through cmd.exe.:


![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic5.png)

There is enough evidence here to suggest that this file is indeed malicious and the VirusTotal results are shown below:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic6.png)

Next, it's time to look through Log Management and Endpoint Security. From the alert,  172[.]16[.]17[.]56 is the affected endpoint. Looking at the Endpoint's data, I can't see any telemetry available related to this attack.

However, if I look at Log Management I can see some details that appear relevant. I can see two HTTPS requests from Sofia to the IP address shown in AnyRun. I can also see a different DNS request by another internal device.


![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic7.png)


The DNS request is made to the same malicious IP/domain that was identified by AnyRun. It appears 172.16.17.24 is listed as user "Nolan" in Endpoint Security. It looks clear that Nolan also was affected by the same malware file.


![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic8.png)

The terminal history for Nolan also shows similar scripts from AnyRun:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic9.png)

Starting up the playbook, the first step is to identify a threat indicator.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic10.png)

From the options, I chose "outgoing network traffic" as we can see from both AnyRun and Log Management that this attack initiated an outgoing connection to the attacker's C2 server.

Next, is the Malware quarantined?

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic11.png)

Looking through the Alert, the Malware is not quarantined as device action is listed as "Allowed" within the alert.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic12.png)


The playbook next requests that the Malware be analyzed, which has already been performed. I've gathered a malicious IP( 177[.]53[.]143[.]89) and domain(multiwaretecnologia[.]com[.]br) which has helped identify affected work stations.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic13.png)

After selecting "Malicious", the next question is to find a request to the C2 server.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic14.png)

From the logs I found, there is traffic from both Sofia and Nolan's clients to the attacker's C2 server. It's time to begin containment.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic15.png)

Both the host for the initial alert and the second system I found have been contained.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic16.png)

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic17.png)

Next, here are the artifacts I identified.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic18.png)

I wrote up my notes on my investigation.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic19.png)

Afterwards, I closed the alert as a true positive. Here are the results after submission.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d1b085cf1d6c67185f37a424e9f267688a550a94/SOC%20Tickets/SOC138SuspiciousXLS/pic20.png)




