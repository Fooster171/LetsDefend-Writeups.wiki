## RDP Brute Force

This is an alert where an IP address has multiple failed attempted RDP connections where they try to access non-existent accounts.

(PIC1)

Starting the playbook, the first question is to confirm that the IP address is not internal.

(PIC2)

I searched Endpoint Security, Threat Intelligence and Log Management to learn more about 218[.]92[.]0[.]56. The results from searching all three, confirmed that the IP address is definitely external. Searching the Email Security as well returns zero results, so I also concluded this is not part of a planned red team exercise.

Next, the playbook asks us to check Threat Intelligence for more information on this IP address.

(PIC3)

First, I checked LetsDefend's Threat Intelligence and it shows the IP address as malicious.

(PIC4)

I also checked VirusTotal and AbuseIPDB. Here are the results:

(PIC5)

(PIC6)

I selected "Yes" in the playbook to indicate that the IP address is malicious.

The playbook then directs me to look through Log Management and see the requests being made. 

(PIC7)

Looking through Log Management, I can see a number of logs from the Endpoint and the Firewall showing connection attempts over 3389(RDP). The logs from the endpoint are going to be a bit more useful since they list Windows EventIDs that can show the result of the connection attempt.

(PIC8)

The logs also show that these attempts all came at the exact same time which is an indicator that these attempts were automated and not a live human attempting logins. 

I selected "Yes" in the playbook because I can see lots of login attempts over RDP.

The playbook next asks me to confirm the scope of the attack. Is it one machine or multiple?

(PIC9)

I looked through the Log Management and Endpoint Security sections. I can't find any other network connections between the attacker IP and any other machine than 176[.]16[.]17[.]148. I select "No" to confirm that the scope is a single client.

Next, I need to see if the attacker IP was able to successfully connect.

(PIC10)

Going back to the Log Management Section, I review all the connection attempts. Within the logs I can see a log near the end with event ID 4624 to indicate a successful login.

(PIC11)

I next went to the Endpoint Security page again and went to 176[.]16[.]17[.]148. On Matthew's client, I can see several suspicious terminal commands. The Network Action tab also lists the connection to the attacker's IP.

(PIC12)


The playbook then asks if the device needs to be isolated.

(PIC13)

The device needs to be contained. On the Endpoint page, there are several terminal commands from the same timeframe where the attacker is performing some enumeration.

(PIC14)
(PIC15)


Now that the device is contained, the playbook is asking for a review and lessons learned.

(PIC16)

I added the two relevant artifacts from this investigation.

(PIC17)

I also left a Recap of what was uncovered.

(PIC18)

After adding my notes, I finished the playbook and returned to the Investigation Channel tab in the Monitoring page to close the alert.

(PIC19)

I closed the alert as a true positive and from the closed alerts tab, I can review the success on this case.

(PIC20)








