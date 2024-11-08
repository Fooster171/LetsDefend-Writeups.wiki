## RDP Brute Force

This is an alert where an IP address has multiple failed attempted RDP connections where they try to access non-existent accounts.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic1.png)

Starting the playbook, the first question is to confirm that the IP address is not internal.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic2.png)

I searched Endpoint Security, Threat Intelligence and Log Management to learn more about 218[.]92[.]0[.]56. The results from searching all three, confirmed that the IP address is definitely external. Searching the Email Security as well returns zero results, so I also concluded this is not part of a planned red team exercise.

Next, the playbook asks us to check Threat Intelligence for more information on this IP address.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic3.png)

First, I checked LetsDefend's Threat Intelligence and it shows the IP address as malicious.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic4.png)

I also checked VirusTotal and AbuseIPDB. Here are the results:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic5.png)

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic6.png)

I selected "Yes" in the playbook to indicate that the IP address is malicious.

The playbook then directs me to look through Log Management and see the requests being made. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic7.png)

Looking through Log Management, I can see a number of logs from the Endpoint and the Firewall showing connection attempts over 3389(RDP). The logs from the endpoint are going to be a bit more useful since they list Windows EventIDs that can show the result of the connection attempt.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic8.png)

The logs also show that these attempts all came at the exact same time which is an indicator that these attempts were automated and not a live human attempting logins. 

I selected "Yes" in the playbook because I can see lots of login attempts over RDP.

The playbook next asks me to confirm the scope of the attack. Is it one machine or multiple?

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic9.png)

I looked through the Log Management and Endpoint Security sections. I can't find any other network connections between the attacker IP and any other machine than 176[.]16[.]17[.]148. I select "No" to confirm that the scope is a single client.

Next, I need to see if the attacker IP was able to successfully connect.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic10.png)

Going back to the Log Management Section, I review all the connection attempts. Within the logs I can see a log near the end with event ID 4624 to indicate a successful login.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic11.png)

I next went to the Endpoint Security page again and went to 176[.]16[.]17[.]148. On Matthew's client, I can see several suspicious terminal commands. The Network Action tab also lists the connection to the attacker's IP.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic12.png)

The playbook then asks if the device needs to be isolated.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic13.png)

The device needs to be contained. On the Endpoint page, there are several terminal commands from the same timeframe where the attacker is performing some enumeration.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic14.png)
![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic15.png)


Now that the device is contained, the playbook is asking for a review and lessons learned.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic16.png)

I added the two relevant artifacts from this investigation.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic17.png)

I also left a Recap of what was uncovered.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic18.png)

After adding my notes, I finished the playbook and returned to the Investigation Channel tab in the Monitoring page to close the alert.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic19.png)

I closed the alert as a true positive and from the closed alerts tab, I can review the success on this case.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/d93e9753d2da31016837b64672b949e045ef3aa6/SOC%20Tickets/SOC176RDPBruteForce/pic20.png)








