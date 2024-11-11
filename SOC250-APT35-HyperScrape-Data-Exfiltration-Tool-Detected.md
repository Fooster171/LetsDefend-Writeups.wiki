## APT35 HyperScrape Data Exfiltration Tool Detected

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic1.png)

This is an alert where a scan has found an email export tool associated with an Iranian-backed organization, APT35. In this attack, the Hyperscrape tool exports individual emails as .eml files with the intent of sending them to their own server.

This link below will explain more detail.

[New Iranian APT data extraction tool](https://blog.google/threat-analysis-group/new-iranian-apt-data-extraction-tool/)


Starting the playbook, I'm asked to verify some details of the alert before any escalation takes place.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic2.png)

The first step is to find evidence of reconnaissance to locate how the attacker got into the network.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic3.png)

After looking through information in Endpoint Security and Log Management, I couldn't locate any evidence of a scan or suspicious terminal commands.

Next in the Playbook it's time to explore the logs.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic4.png)

Looking through the logs, I can see an RDP connection to the server(172[.]16[.]17[.]72) which resulted in a successful login for the username "Arthur".

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic5.png)

Shortly after, there is another log showing that Arthur downloaded some email.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic6.png)

The next log in chronological order shows EmailDownloder.exe sending traffic over port 80 to 136[.]243[.]108[.]14. This chain of events is consistent with what is described in the link I provided above showing Google TAG's explanation of this attack.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic7.png)


I also went to the Email Security page to check and see if I could find internal communication to see if this was part of a planned exercise and found nothing. Next, I searched for any email communication that might have allowed Arthur's credentials to be phished. I couldn't find any email related to this user. However, narrowing the email search to the days leading up to the attack showed an email from support@haveibeenpwned[.]com where some users had their credentials exposed. While not included in the list, it's possible Arthur's credentials have been exposed, leading to the attacker's ability to RDP into this server. 


![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic8.png)

Next, we need to double check the alert again for relevant details.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic9.png)

Looking through the alert one more time, we can see a file hash and process name.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic10.png)

The VirusTotal results of the filehash are shown below.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic11.png)

Moving on, I'm asked what type of recon took place.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic12.png)

Searching through the telemetry available in LetsDefend, I couldn't find any clear evidence of the reconnaissance step. Since the attacker was able to login directly with a single attempt, it's clear they had the credentials which was likely exposed through means unrelated to this attack. I selected "Gather Victim Identity Info" since it seems likely the user's credentials were found somewhere online by the attacker.


Next, I am asked about the IP Address:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic13.png)

These IP address as definitely appears external. No match is found in Endpoint Security and there is no additional traffic found in Log Management related to either of these IP addresses.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic14.png)

Below is the LetsDefend Threat Intelligence for both the IP making the RDP connection as well as the C2 server.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic15.png)

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic16.png)

Searches for both of these IP addresses in VirusTotal also come back as suspicious.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic17.png)

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic18.png)

I selected that the IP's are definitely suspicious. Next, I'm asked about the scope of the attack.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic19.png)

I returned to Log Management and Endpoint Security to see any traffic from this user on other machines. I also searched for any evidence of any devices connecting to either the attacked server, the Attacker IP or the Attacker C2 server. After reviewing the logs, I could not identify any additional traffic related to this from any other device. Looking through Endpoint security or log management, I couldn't see any evidence of lateral movement.  I selected "No" to conclude that the scope was this single server.

Next, should the device be contained?

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic20.png)

We have detected malicious software on this device and it's clear that this threat actor has access via RDP. 

I contained the host:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic21.png)

Now that the machine has been isolated and I have collected evidence of this machine exposing sensitive data, I add the artifacts relevant to this alert.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic22.png)

I added my notes, recapping my findings.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic23.png)

After closing out the alert as a true positive, LetsDefend lets me know my results.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/801481ee928292889837f99293bb179e2697a0d2/SOC%20Tickets/SOC250APT35/pic24.png)