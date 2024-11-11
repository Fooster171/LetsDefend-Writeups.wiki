## Possible SQL Injection Payload Detected

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic1.png)


This is an alert that appears to have been triggered by an IP address making a request to Webserver1001 where the requested URL contains an SQL query.

After starting the playbook, I'm first asked to gather basic information and examine the context of why it was triggered.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic2.png)


IP address 167.99.169.17 made a GET request over port 443 where the requested URL contained SQL statements that are likely being filtered for by a Web Application Firewall to our webserver at 172.16.17.18.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic3.png)

Taking the requester's IP address, 167.99.169.17, to the search bar in Endpoint Security and Threat Intelligence does not return any results. The IP address appears to be an external one. Next, I checked this IP address on VirusTotal and AbuseIPDB:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic4.png)

The VirusTotal results point to this IP as suspicious. And AbuseIPDB show some suspicious activities coming from this IP address:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic5.png)

I also took this IP address and the Webserver's IP address to the Email Security page and searched for any internal communications related to them. This is to rule out the possibility of a Penetration Testing exercise causing these alerts. I could not find anything in Email Security.

Next in the playbook is a request to examine the traffic. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic6.png)

Taking our external IP to the log management page returns a few results where it appears SQL queries have been added to the requested URL. I took the requested URL from a few log entries and then used a URL decoder to clean them up and see the full SQL query. Here is the first:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic7.png)

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic8.png)

Here is another, note the 500 response code indicating the webserver couldn't process the command:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic9.png)

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic10.png)

Moving on the in the Playbook I'm asked if the traffic is malicious or not.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic11.png)

Since the IP address in question is external and flagged with some suspicious traffic AND is sending URL requests that include obvious SQL queries I marked this traffic as malicious.

Next, we are asked to identify the type of attack:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic12.png)

The attack is definitely a SQL injection attempt.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic13.png)


After searching through logs, endpoints and email security I have confirmed that this is not traffic originating from a planned test. I selected 'Not Planned'.

Next, I'm asked the source and destination of the traffic.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic14.png)

The traffic is definitely from the Internet to the Company's network.

The playbook's next step is to check the endpoint and ensure the attack wasn't successful.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic15.png)

In Endpoint Security, I checked the Browser History, Terminal History, Network Actions & Processes and couldn't find any suspicious activities or anything from the relevant time frame that might indicate a successful attack by our offending IP address.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic16.png)

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic17.png)

I selected 'No' because this attack appears to have failed.

After this, I add the relevant artifacts.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic18.png)

Does the alert require escalation?

No, it does not. These were all unsuccessful attempts from an external IP beyond the organization's control. The IP is already listed as suspicious in threat intelligence sources. Hypothetically, this IP could be added to a block list. However, the same attacker can easily get a hold on a new IP address to further continue their attack. Since the attack failed, there isn't any meaningful reason to escalate.

Next I added notes:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic19.png)

Lastly, I close the alert as a True Positive:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic20.png)


Reviewing the closed alert, LetsDefend reports that I was successful.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/ad3a55eb206bcef01e15ebdf40777b7f17014355/SOC%20Tickets/SOC165SQLInjection/pic21.png)
