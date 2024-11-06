## Brute Force Attacks

Our web server has been compromised, and it's up to you to investigate the breach. Dive into the system, analyze logs, dissect network traffic, and uncover clues to identify the attacker and determine the extent of the damage. Are you up for the challenge?



File Location: /root/Desktop/ChallengeFile/BruteForce.7z

File Password: infected


### Question 1: What is the IP address of the server targeted by the attacker's brute-force attack?
Answer: 51.116.96.181

After opening up the challenge files I first took a look at the PCAP file. Going to Statistics -> IPv4 Statistics -> Destinations and Ports, I can see a quick summarization of the traffic. The IP 51.116.96.181 seems to be getting a lot of RDP traffic over port 3389 and I can see some HTTP traffic as well.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/4e93f9a69fd39752d38b45b9b52dde00e891bf22/ChallengeBruteForceAttack/pic1.png)

If I apply the filter "http.request.method=="POST"", I can see a lot of attempts to guess usernames and passwords. I can conclude that 192.168.190.137 attempted to brute force 51.116.96.181.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/4e93f9a69fd39752d38b45b9b52dde00e891bf22/ChallengeBruteForceAttack/pic2.png)

### Question 2: Which directory was targeted by the attacker's brute-force attempt?
Answer: index.php

Using the information gathered from my previous filter, it looks like "index.php" is the directory being targeted:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/4e93f9a69fd39752d38b45b9b52dde00e891bf22/ChallengeBruteForceAttack/pic3.png)


### Question 3: Identify the correct username and password combination used for login.
Answer: web-hacker:admin12345

After looking at the attacker's attempts to brute force, I decide to look through the responses from the server to see if I can find successful login attempts. I changed the filter to "http and ip.src==51.116.96.181". I can see a long list of 200 responses from the server which is to be expected. In order to find the one that looks different, I decided to sort by length and I can see one packet with a length of '561' while all the others are '562'. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/4e93f9a69fd39752d38b45b9b52dde00e891bf22/ChallengeBruteForceAttack/pic4.png)

Once I followed the HTTP stream on this packet, I can see that my intuition paid off and I found the successful login.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/4e93f9a69fd39752d38b45b9b52dde00e891bf22/ChallengeBruteForceAttack/pic5.png)

### Question 4: How many user accounts did the attacker attempt to compromise via RDP brute-force?
Answer: 7

Next I need to change the filter for RDP traffic. I entered "RDP" as a filter and took a quick look through the packets. In the Info column I can see a lot of packets with "mstshash=<username>". These are all RDP cookies listing usernames, so I  sorted by the info column and proceeded the count all the different usernames I could find among the cookies. In total, I found 10 of them. However, a few of these stick out as I don't believe this organization actually has any users named "Web-Hacker" so after excluding the weird ones and only counting actual names I find 7 users in total.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/4e93f9a69fd39752d38b45b9b52dde00e891bf22/ChallengeBruteForceAttack/pic6.png)

### Question 5: What is the “clientName” of the attacker's machine?
Answer: t3m0-virtual-ma

After a quick google search to confirm, I know that RDP logs should contain the name of the client name of the machine that's connected. Filtering once again for RDP traffic, I decided to follow the TCP stream. Among the unreadable result, I could make out what appears to be a machine name. References to 't3m0-virtual-ma' can be found among the packets:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/4e93f9a69fd39752d38b45b9b52dde00e891bf22/ChallengeBruteForceAttack/pic7.png)

### Question 6: When did the user last successfully log in via SSH, and who was it?
Answer: mmox:11:43:54

Looking through the logs, I found several entries for "Accepted Password" to indicate a successful login. Using Ctrl+F to search for "Accepted Password" brought me 27 results. After finding the 27th result, I can see the user MMOX logged in successfully as well as the timestamp.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/4e93f9a69fd39752d38b45b9b52dde00e891bf22/ChallengeBruteForceAttack/pic8.png)


### Question 7: How many unsuccessful SSH connection attempts were made by the attacker?
Answer: 7480

I looked through the access log and saw a lot of entries for "Failed Password For <User> from <IP Address> Port <Port> ssh2". I hit Ctrl+F and entered "Failed Password For" and the count that displayed was 7480:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/4e93f9a69fd39752d38b45b9b52dde00e891bf22/ChallengeBruteForceAttack/pic9.png)

### Question 8: What technique is used to gain access?
Answer: T1110

A quick google search for "Mitre Brute Force" produces an answer. Thanks Google!

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/4e93f9a69fd39752d38b45b9b52dde00e891bf22/ChallengeBruteForceAttack/pic10.png)