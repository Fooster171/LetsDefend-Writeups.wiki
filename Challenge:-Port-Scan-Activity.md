## Port Scan Activity

Can you determine evidences of port scan activity?

Log file: /root/Desktop/ChallengeFile/port_scan.pcap

Note: pcap file found public resources.



### Question 1: What is the IP address scanning the environment?
Answer:10.42.42.253

After opening the pcap file for this challenge, I first went to Statistics -> Protocol Hierarchy in order to get a view of which protocols are used in this pcap. I quickly noticed some ICMP traffic. Ping Scans(ICMP scans) are a simple form of port scanning, so this looks like the source of our scans.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/693dcaedf978d8d5879e825efe8d56f83bb08e0d/ChallengePortScanActivity/pic1.png)

After I added "icmp" as a filter in wireshark, I could see the IP address which is sending ping requests. this is the IP address in question:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/693dcaedf978d8d5879e825efe8d56f83bb08e0d/ChallengePortScanActivity/pic2.png)

I could also see an attempt to use the TCP three-way handshake as a method for port scanning. After filtering down to one of the conversations from 10.42.42.253, I could see the IP address initiate the three-way handshake over a wide range of different ports. We can also see the three-way handshake is never completed, providing a very big clue that this IP is engaging in port scanning activity.

### Question 2: What is the IP address found as a result of the scan?
Answer: 10.42.42.50

The author needs to revise this question, because there are three different IP addresses that are found as a result of the scan. (10.42.42.25, 10.42.42.50 and 10.42.42.56). To answer this question, I had to look through the packets and make a judgment call to guess that the intent of the question was to ask which IP for which a CONNECTION was made. From there, I decided to filter the traffic a bit and see if I could find the packets where our port scanning IP sent the final ACK during the threeway handshake the complete the connection. 

I used the filter below to inlcude ACK flags and remove SYN and RST flags. The results showed 10.42.42.253 sending the final parts of the TCP handshake to 10.42.42.50. LetsDefend accepted this answer.

tcp.flags.ack==1&&tcp.flags.syn==0&&tcp.flags.reset==0&&ip.src==10.42.42.253

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/693dcaedf978d8d5879e825efe8d56f83bb08e0d/ChallengePortScanActivity/pic3.png)


### Question 3: What is the MAC address of the Apple system it finds?
Answer: 00:16:cb:92:6e:dc

It's possible to conduct passive OS fingerprinting by comparing differences between length & TTL with OS default settings. Thankfully, the process to find the answer to this question was much simpler. Looking over the protocol hierarchy again, I noticed(and filtered) down to the NetBIOS traffic to look for some clues. Right there in the very first packet, I could see the word "Apple" to give me the answer of 00:16:cb:92:6e:dc.

A quick google search also confirms that the beginning of the MAC address also points to Apple as the manufacturer.
![](https://github.com/Fooster171/LetsDefend-Writeups/blob/693dcaedf978d8d5879e825efe8d56f83bb08e0d/ChallengePortScanActivity/pic4.png)

### Question 4: What is the IP address of the detected Windows system?
Answer: 10.42.42.50

For this question, I had to conduct passive OS finger printing. This involves looking at length and TTL for the packets and then comparing them against OS defaults. The default TTL for Windows OS is 128(64 for Linux/Mac), so I began to look for packets that had around 128 as the TTL. I found packets from 10.42.42.50 and bingo!

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/693dcaedf978d8d5879e825efe8d56f83bb08e0d/ChallengePortScanActivity/pic5.png)
