## Quishing Detected (QR Code Phishing)

Quishing is the fine art of attempting to lure unsuspecting victims into accessing malicious QR codes. 

(PIC1)


The first question in the playbook is simple. Since this is a phishing email, we can assume the attempt was to gather information(credentials).
(PIC7)

Since this alert relates to a phishing email, the first step should be to take a look at the email in question. I opened up Email security and entered in the source email address. This will allowed me to find the email that prompted the alert and see how many people might've received it.

I can see some basic information to help. I now have a timeframe to conduct the investigation (on or after 1/1/24 at midnight), affected user, and also the QR code.

(PIC2)

We don't want to scan the QR code for obvious reasons, but we can use other tools to pull the link so we can reference the domain against threat intelligence services. If we download a .png file of the QR code, we can provide this to cyberchef who will pull the link for us.

(PIC3)

Now we can take this link and search it against threat intelligence. Here are the results from VirusTotal which has this URL identified as part of a phishing campaign:

(PIC4)

Using this domain (ipfs.io) in the LetsDefend threat intelligence also produces results:

(PIC5)

Detonating this URL in Any.Run shows the page below. It would seem as if the website the QR code links to has already been taken down. However, we don't have details on how long the page has been deactivated. Regardless of that, we can confirm that the reconnaissance type is "Phishing for Information. 


(PIC6)

The playbook then asks if the IP is external.

(PIC8)

Going to Log Management and searching for "security@microsecmfa[.]com" returns logs from this sender. From the logs we can find the SMTP address is 158[.]69[.]201[.]47. Looking through Endpoint Security can confirm that it is indeed external.

(PIC18)

Is the IP malcious? Let's find out.

(PIC9)

The link is definitely leading us to a malicious IP, as confirmed by both VirusTotal and the LetsDefendTI:

(PIC19)
(PIC20)

Now we need to determine the scope. 

(PIC10)

Searching through email security, we can only find one email which has been delivered to Claire. Searching using different key words like "MFA" or "QR" only returns one similar email from the time frame of our investigation.

(PIC11)

Looking through Endpoint Security using "ipfs" as a query, I don't receive any results. Looking through Claire's browser, I don't see any suspicious websites. Looking through the Network actions, I couldn't find any IP address that correlates to similar traffic in Log Management.

Looking through Claire's processes tab, I did not spot any process that looked suspicious. All searches conducted through Log Management didn't yield any results and it appears Claire is the only user that is affected by this alert. I answered "No" to indicate that Claire is the only affected host.


Next we're asked if Containment is necessary:

(PIC12)


While the host itself doesn't appear to be infected, this is where context should be taken into consideration. In Endpoint Security, we can see that Claire's endpoint is a Windows 10 client. If Claire did interact with this QR code, the traffic wouldn't originate from her laptop.

We don't have any information we can gather from a smart phone to see if Claire scanned this link, so it's possible that her credentials were still compromised. We should probably reset credentials, but until that is accomplished we should isolate this host to maintain security.

(PIC13)

After the host is contained, we're moving on to providing a recap of what we learned. I've added some artifacts from the alert(Sender email, phish domain, etc.).

(PIC14)

In the Analyst's note section, I provide a brief written recap and recommendation on next steps. 

(PIC15)

Finally, to close out the alert I'm going to identify this as a True Positive.

(PIC16)

On the close alerts screen, we can see that this alert has been handled successfully.

(PIC17)


