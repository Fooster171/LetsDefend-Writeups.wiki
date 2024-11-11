## Javascript Code Detected in Requested URL

(PIC1)


After starting the playbook, we're prompted to stop and consider the context:

(PIC2)

In this case, the alert is being triggered because a rule is in place to monitor requests to the Webserver containing possible code injections. In this case, an external IP(112.85.42.13) is making a GET request to our webserver(172.16.17.17) with a script present in the URL. The events near February 26th, 2022 containing these two IP addresses should be explored for further information.

I used the attacker IP to search log management and found the events that triggered the alert. It appears that the request received a 302 response(redirect).

(PIC3)

Next up in the playbook, I'm prompted to gather some more information:

(PIC4)

112.85.42.13 Requester IP
172.16.17.17 Webserver



Searching for the Requester IP does not turn up any matches within the Endpoint Security or Threat Intelligence pages:

(PIC4)

(PIC5)

After searching external sources for IP reputation, Cisco Talos and VirusTotal both report the IP as being suspicious.

(PIC6)

VirusTotal returns the following Whois information which lists a wide IP range. We can confirm that this is indeed an external IP address from an unknown actor. 

(PIC7)

The next step in the Playbook prompts us to look more at the requests being made by the attacker's IP address.

(PIC8)

Looking through the requests made from this IP address in log management, there are several obvious command injections being made. This one in particular appears to direct the webserver to execute the 'eval' function in a loop using the "for" operator:

(PIC9)

Next in the playbook, we get some question prompts.

(PIC10)

I selected "Yes" as the information from my investigation confirms the traffic to be malicious.

Next, I'm presented with a question to identify the type of attack that is being made:

(PIC11)

I selected XSS, or Cross Site Scripting. Cross Site scripting attacks involve code being injected in client-side web browsers(most commonly Javascript). 

Next, I am asked if this attack is part of a planned penetration testing exercise. 

(PIC12)

This IP address was confirmed to be originating from outside the organization. A search through the Email Security page also shows that there no emails containing anything related to these two IP addresses and there are no other notices from the Month of February in 2022 related to Red team exercises. This action was not planned.

(PIC13)

As was revealed through investigation, this is an external IP contacting a company resource.

Next, we need to determine whether this attack was successful.

(PIC14)

Reviewing the logs one more time, all the events where the attacker attempted XSS returned a 302 reponse with a reponse size of 0. After reviewing the Webserver in Endpoint security I could not find any suspicious processes, terminal commands or browser history can be found. No suspicious events could be found using the webserver as a source in log management either.  It does not appear the attack was successful. 

(PIC15)

Next, I can add the artifacts from this investigation. The final prompt asks whether or not Tier 2 escalation is warranted. In this case, there is no evidence that the attack was successful. 

(PIC16)

After selecting no for an escalation, I entered the notes recapping the events.

(PIC17)

After this, I closed the alerts and marked the alert as a true positive. Looking up the closed alert shows that I handled it successfully.

(PIC18)



