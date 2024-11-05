## Malicious Web Traffic Analysis

During a cybersecurity investigation, analysts have noticed unusual traffic patterns that may indicate a problem. We need your help finding out what's happening, so give us all the details.



File Location: /root/Desktop/ChallengeFile/capture.7z


### Question 1: What is the IP address of the web server?
Answer: 10[.]1[.]0[.]4

To provide an overview I first went to Statistics -> Coversations to quickly see which IP addresses are communicating with eachother. On the IPv4 tab, I can see all the addresses that have been captured communicating back and forth with 10.1.0.4.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/30d7bd6f3499ee9e72426a70b738b0fee454d6ba/ChallengeMaliciousWebTrafficAnalysis/pic1.png)

### Question 2: What is the IP address of the attacker?
Answer: 197[.]32[.]212[.]121

I browsed through the packets and could see two possible IP addresses. 51.77.116.35 can be observed creating an SSH connection with the web server and there are a few lines referencing "MaxStartups" being reached, which indicates that there are too many unauthenticated connections in progress. However, I didn't see this error enough to indicate any sort of brute force attempt. Further in the packets I can also see references to a key exchange between the webserver at 51.77.116.35, so it appears that IP was successfully able to authenticate. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/30d7bd6f3499ee9e72426a70b738b0fee454d6ba/ChallengeMaliciousWebTrafficAnalysis/pic2.png)

The other IP address that has unique traffic is 192.32.212.121. This IP address has traffic over port 3389 to the web server. After filtering the traffic down to port 80, I can also see some strange web requests that don't look normal. There are numerous login attempts with random passwords using "username:Admin". It's a high chance that this is not legitimate traffic.


![](https://github.com/Fooster171/LetsDefend-Writeups/blob/30d7bd6f3499ee9e72426a70b738b0fee454d6ba/ChallengeMaliciousWebTrafficAnalysis/pic3.png)


### Question 3: The attacker first tried to sign up on the website, however, he found a vulnerability that he could read the source code with. What is the name of the vulnerability?
Answer: XXE

I applied this filter:
Http.request.method=="POST"

Looking through the results, I can see several POST requests to /register/register.php which I assume is the signup page the question referenced. I right clicked and went to Follow -> HTTP Stream on a few of the packets.

This entry stood out and appears to be the one needed to answer the question. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/30d7bd6f3499ee9e72426a70b738b0fee454d6ba/ChallengeMaliciousWebTrafficAnalysis/pic4.png)


### Question 4: There was a note in the source code, what is it?
Answer: yougotme


Looking through the HTTP stream for the previous question, there is a long string of base64 that is shown.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/30d7bd6f3499ee9e72426a70b738b0fee454d6ba/ChallengeMaliciousWebTrafficAnalysis/pic5.png)

If we take that to cyberchef, we can decode the message:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/30d7bd6f3499ee9e72426a70b738b0fee454d6ba/ChallengeMaliciousWebTrafficAnalysis/pic6.png)


### Question 5: After exploiting the previous vulnerability, the attacker got a hint about a possible username. What is the username that the attacker found?
Answer: admin

Within the exposed code that was left after our base64 decoding, we can see a note to the "Admin" regarding a very secure password. From this we can conclude that the username "Admin" was exposed.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/30d7bd6f3499ee9e72426a70b738b0fee454d6ba/ChallengeMaliciousWebTrafficAnalysis/pic7.png)

### Question 6: The attacker tried to brute-force the password of the possible username that he found. What is the password of that user?
Answer: fernando

I spotted several attempts to login earlier which are shown as POST requests and the note discovered through the XXE vulnerability prompted me to look for successful login attempts. 
If I use "HTTP.request.method == "POST"" as a filter, I can scroll down to the final POST request on the login page and see "Fernando" shown as the password that would prove successful.

If I right-click and select Follow->HTTP Stream I can see the request:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/30d7bd6f3499ee9e72426a70b738b0fee454d6ba/ChallengeMaliciousWebTrafficAnalysis/pic8.png)

### Question 7: Once the attacker gained admin access, they exploited another vulnerability that led the attacker to read internal files that were located on the server. What payload did the attacker use?
Answer: ../../../../../../../../../../../../../../../etc/passwd


Now that I know the attacker has logged in, I'm curious about the requests they made. I prepared a new filter "http.request.method == "GET" and ip.addr==197.32.212.121" to see what GET requests the attacker made.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/30d7bd6f3499ee9e72426a70b738b0fee454d6ba/ChallengeMaliciousWebTrafficAnalysis/pic9.png)

The highlighted request I inspected further. This one stands out because the "/" character is encoded as "%2F". This is a pretty clear sign of a directory traversal. 


After going to Follow -> HTTP Stream I can see the entire path:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/30d7bd6f3499ee9e72426a70b738b0fee454d6ba/ChallengeMaliciousWebTrafficAnalysis/pic10.png)

This shows the attacked has accessed the /etc/passwd file which will reveal a list of users on this system.


### Question 8: The attacker was able to view all the users on the server. What is the last user that was created on the server?
Answer: a1l4mFTW

If I scroll all the way down on the HTTP stream from the previous question, I can see the output the attacker received from the passwd file. The last user is highlighted below:


![](https://github.com/Fooster171/LetsDefend-Writeups/blob/30d7bd6f3499ee9e72426a70b738b0fee454d6ba/ChallengeMaliciousWebTrafficAnalysis/pic11.png)


### Question 9: The attacker also found an open redirect vulnerability. What is the URL the attacker tested the exploit with?
Answer: hxxps://evil[.]com/


Using the filter "http.request.method == "GET" and ip.addr==197.32.212.121", I can see the last GET request is attempting to redirect to the attacker's infrastructure.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/30d7bd6f3499ee9e72426a70b738b0fee454d6ba/ChallengeMaliciousWebTrafficAnalysis/pic12.png)