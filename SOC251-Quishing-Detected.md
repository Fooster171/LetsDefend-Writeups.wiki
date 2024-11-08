## Quishing Detected (QR Code Phishing)

Quishing is the fine art of attempting to lure unsuspecting victims into accessing malicious QR codes. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic1.png)


The first question in the playbook is simple. Since this is a phishing email, we can assume the attempt was to gather information(credentials).

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic7.png)

Since this alert relates to a phishing email, the first step should be to take a look at the email in question. I opened up Email security and entered in the source email address. This will allowed me to find the email that prompted the alert and see how many people might've received it.

I can see some basic information to help. I now have a timeframe to conduct the investigation (on or after 1/1/24 at midnight), affected user, and also the QR code.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic2.png)

We don't want to scan the QR code for obvious reasons, but we can use other tools to pull the link so we can reference the domain against threat intelligence services. If we download a .png file of the QR code, we can provide this to cyberchef who will pull the link for us.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic3.png)

Now we can take this link and search it against threat intelligence. Here are the results from VirusTotal which has this URL identified as part of a phishing campaign:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic4.png)

Using this domain (ipfs.io) in the LetsDefend threat intelligence also produces results:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic5.png)

Detonating this URL in Any.Run shows the page below. It would seem as if the website the QR code links to has already been taken down. However, we don't have details on how long the page has been deactivated. Regardless of that, we can confirm that the reconnaissance type is "Phishing for Information. 


![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic6.png)

The playbook then asks if the IP is external.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic7.png)

Going to Log Management and searching for "security@microsecmfa[.]com" returns logs from this sender. From the logs we can find the SMTP address is 158[.]69[.]201[.]47. Looking through Endpoint Security can confirm that it is indeed external.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic18.png)

Is the IP malcious? Let's find out.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic9.png)

The link is definitely leading us to a malicious IP, as confirmed by both VirusTotal and the LetsDefendTI:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic19.png)

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic20.png)

Now we need to determine the scope. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic10.png)

Searching through email security, we can only find one email which has been delivered to Claire. Searching using different key words like "MFA" or "QR" only returns one similar email from the time frame of our investigation.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic11.png)

Looking through Endpoint Security using "ipfs" as a query, I don't receive any results. Looking through Claire's browser, I don't see any suspicious websites. Looking through the Network actions, I couldn't find any IP address that correlates to similar traffic in Log Management.

Looking through Claire's processes tab, I did not spot any process that looked suspicious. All searches conducted through Log Management didn't yield any results and it appears Claire is the only user that is affected by this alert. I answered "No" to indicate that Claire is the only affected host.


Next we're asked if Containment is necessary:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic12.png)


While the host itself doesn't appear to be infected, this is where context should be taken into consideration. In Endpoint Security, we can see that Claire's endpoint is a Windows 10 client. If Claire did interact with this QR code, the traffic wouldn't originate from her laptop.

We don't have any information we can gather from a smart phone to see if Claire scanned this link, so it's possible that her credentials were still compromised. We should probably reset credentials, but until that is accomplished we should isolate this host to maintain security.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic13.png)

After the host is contained, we're moving on to providing a recap of what we learned. I've added some artifacts from the alert(Sender email, phish domain, etc.).

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic14.png)

In the Analyst's note section, I provide a brief written recap and recommendation on next steps. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic15.png)

Finally, to close out the alert I'm going to identify this as a True Positive.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic16.png)

On the close alerts screen, we can see that this alert has been handled successfully.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC251Quishing/pic17.png)


