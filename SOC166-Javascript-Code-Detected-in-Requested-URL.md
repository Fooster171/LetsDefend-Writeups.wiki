## Javascript Code Detected in Requested URL

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic1.png)


After starting the playbook, we're prompted to stop and consider the context:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic2.png)

In this case, the alert is being triggered because a rule is in place to monitor requests to the Webserver containing possible code injections. In this case, an external IP(112.85.42.13) is making a GET request to our webserver(172.16.17.17) with a script present in the URL. The events near February 26th, 2022 containing these two IP addresses should be explored for further information.

I used the attacker IP to search log management and found the events that triggered the alert. It appears that the request received a 302 response(redirect).

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic3.png)

Next up in the playbook, I'm prompted to gather some more information:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic4.png)

112.85.42.13 Requester IP
172.16.17.17 Webserver



Searching for the Requester IP does not turn up any matches within the Endpoint Security or Threat Intelligence pages:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic5.png)

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic6.png)

After searching external sources for IP reputation, Cisco Talos and VirusTotal both report the IP as being suspicious.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic7.png)

VirusTotal returns the following Whois information which lists a wide IP range. We can confirm that this is indeed an external IP address from an unknown actor. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic8.png)

The next step in the Playbook prompts us to look more at the requests being made by the attacker's IP address.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic9.png)

Looking through the requests made from this IP address in log management, there are several obvious command injections being made. This one in particular appears to direct the webserver to execute the 'eval' function in a loop using the "for" operator:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic10.png)

Next in the playbook, we get some question prompts.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic11.png)

I selected "Yes" as the information from my investigation confirms the traffic to be malicious.

Next, I'm presented with a question to identify the type of attack that is being made:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic12.png)

I selected XSS, or Cross Site Scripting. Cross Site scripting attacks involve code being injected in client-side web browsers(most commonly Javascript). 

Next, I am asked if this attack is part of a planned penetration testing exercise. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic13.png)

This IP address was confirmed to be originating from outside the organization. A search through the Email Security page also shows that there no emails containing anything related to these two IP addresses and there are no other notices from the Month of February in 2022 related to Red team exercises. This action was not planned.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic14.png)

As was revealed through investigation, this is an external IP contacting a company resource.

Next, we need to determine whether this attack was successful.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic15.png)

Reviewing the logs one more time, all the events where the attacker attempted XSS returned a 302 reponse with a reponse size of 0. After reviewing the Webserver in Endpoint security I could not find any suspicious processes, terminal commands or browser history can be found. No suspicious events could be found using the webserver as a source in log management either.  It does not appear the attack was successful. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic16.png)

Next, I can add the artifacts from this investigation. The final prompt asks whether or not Tier 2 escalation is warranted. In this case, there is no evidence that the attack was successful. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic17.png)

After selecting no for an escalation, I entered the notes recapping the events.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic18.png)

After this, I closed the alerts and marked the alert as a true positive. Looking up the closed alert shows that I handled it successfully.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC166Javascript/pic19.png)



