## Detected Suspicious XLS File

This alert appears to be a detection of a suspicious file behavior or hash on a user machine. 

(PIC 1)

For this ticket I was supplied a copy of the file that was detected. Instead of attempting to download the file(which would immediately get flagged by my AV). I first attempted to load this file into AnyRun myself, but the results didn't return much to work with within the playbook prompts. I then noticed the date of March 13, 2021 and decided to look for uploads from around that time frame. For anyone attempting this lab exercise themselves, I would recommend doing the same.

Here is a link to an AnyRun report with what appears to be results closer to what this lab exercise intended:
[Analysis ORDER SHEET & SPEC.xlsm (MD5: 7CCF88C0BBE3B29BF19D877C4596A8D4) Malicious activity - Interactive analysis ANY.RUN](https://app.any.run/tasks/3dd57ce1-a9af-45ef-b492-0015af93b586)

Here is the chain of events as presented by AnyRun:

(PIC2)

On launch, it appears that this excel file first runs "cscript.exe" which then makes several web requests to a unknown domain. This is common behavior for malicious files to make an attempt at contacting a command & control server or to retrieve additional malicious files.
 
(PIC3)

Here is Cisco Talos' reputation for this domain.

(PIC4)


After these requests, there is an attempt to run several visual basic scripts that are dropped into a temporary folder. It appears that "EDNETD32.exe"(A legitimate windows process) is responsible for executing these scripts through cmd.exe.:


(PIC5)

There is enough evidence here to suggest that this file is indeed malicious and the VirusTotal results are shown below:

(PIC6)

Next, it's time to look through Log Management and Endpoint Security. From the alert,  172[.]16[.]17[.]56 is the affected endpoint. Looking at the Endpoint's data, I can't see any telemetry available related to this attack.

However, if I look at Log Management I can see some details that appear relevant. I can see two HTTPS requests from Sofia to the IP address shown in AnyRun. I can also see a different DNS request by another internal device.


(PIC7)


The DNS request is made to the same malicious IP/domain that was identified by AnyRun. It appears 172.16.17.24 is listed as user "Nolan" in Endpoint Security. It looks clear that Nolan also was affected by the same malware file.


(PIC8)

The terminal history for Nolan also shows similar scripts from AnyRun:

(PIC9)

Starting up the playbook, the first step is to identify a threat indicator.

(PIC10)

From the options, I chose "outgoing network traffic" as we can see from both AnyRun and Log Management that this attack initiated an outgoing connection to the attacker's C2 server.

Next, is the Malware quarantined?

(PIC11)

Looking through the Alert, the Malware is not quarantined as device action is listed as "Allowed" within the alert.

(PIC12)


The playbook next requests that the Malware be analyzed, which has already been performed. I've gathered a malicious IP( 177[.]53[.]143[.]89) and domain(multiwaretecnologia[.]com[.]br) which has helped identify affected work stations.

(PIC13)

After selecting "Malicious", the next question is to find a request to the C2 server.

(PIC14)

From the logs I found, there is traffic from both Sofia and Nolan's clients to the attacker's C2 server. It's time to begin containment.

(PIC15)

Both the host for the initial alert and the second system I found have been contained.

(PIC16)

(PIC17)

Next, here are the artifacts I identified.

(PIC18)

Afterwards, I closed the alert as a true positive. Here are the results after submission.

(PIC19)




