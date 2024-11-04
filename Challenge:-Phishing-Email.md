## Phishing Email
Your email address has been leaked and you receive an email from Paypal in German. Try to analyze the suspicious email.


File location: C:\Users\LetsDefend\Desktop\Files\PhishingChallenge.zip Password: infected

This challenge prepared by [@Fuuji](https://www.linkedin.com/in/sylvain-meurot-b34050161)

To start, open up the email under Files/PhishingChallenge.zip using the password "infected"

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/7e29dffd15d08bfdb06cfee93b7d2f585a652dc6/ChallengePhishEmail/Pic1.png)

Once the email opens, go to View->Message source(or use Ctrl+U). This will open up the email headers which we can use to start answering the questions for the challenge.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/7e29dffd15d08bfdb06cfee93b7d2f585a652dc6/ChallengePhishEmail/Pic2.png)

### Question 1: What is the Return path?
Answer: bounce@rjttznyzjjzydnillquh[.]designclub[.]uk[.]com

Scrolling through the email, I found the "return-path" field as shown below. The Return-Path field is used for situations like sending an email to large email list. For all the emails that have bounces, those bounced email notifications are directed to the Return-Path instead of the sender's mailbox. This field, when compared to "Reply-To" or "From" fields can indicate that the email you received was part of a mail list.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/7e29dffd15d08bfdb06cfee93b7d2f585a652dc6/ChallengePhishEmail/Pic3.png)


### Question 2: What is the domain name of the Url in this email?
Answer: Searching further through the text file, we can see one of the links in the html code referencing "storage[.]googleapis[.]com". 

As shown in the picture below, the body section of the raw email shows a link to Google storage. Given that the email is allegedly coming from Paypal, we can start asking questions about why a paypal official email would be providing us a link to a google storage account.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/7e29dffd15d08bfdb06cfee93b7d2f585a652dc6/ChallengePhishEmail/Pic4.png)

### Question 3: Is the domain mentioned in the previous question suspicious?
Answer: Yes

Since the URL identified in the previous question doesn't match the alleged sender, it is definitely suspicious. As an extra step, I put the URL into Cisco Talos. Asking a Threat Intelligence source for additional information about suspicious URL is always a great piece of due diligence.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/7e29dffd15d08bfdb06cfee93b7d2f585a652dc6/ChallengePhishEmail/Pic5.png)

While the results in this case point to a legitimate company. The context of this email pointing to privately hosted content in Google storage raises a lot of questions.

### Question 4: What is the body SHA-256 of the domain?
Answer: 13945ecc33afee74ac7f72e1d5bb73050894356c4bf63d02a1a53e76830567f5

This can be found through external sources. VirusTotal is another fantastic Threat Intelligence source where the domain that was previously identified can be searched. The results on VirusTotal's details tab can be found below. This is where the SHA-256 hash can be found. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/7e29dffd15d08bfdb06cfee93b7d2f585a652dc6/ChallengePhishEmail/Pic6.png)

### Question 5: Is this a phishing email?
Answer: Yes

The various inconsistencies pointed out in previous questions make a strong case that this email is not legitimate. This is an email from "Paypal" that contains a call to action to visit a URL that is certainly not Paypal's. In addition, I can also further research this by searching for an originating IP and searching that against a Threat Intelligence source. Looking at the "Received" lines, I can see the various mail servers that this email passed through before it arrived in the inbox. The first "Received" line should show the originating email server's IP. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/7e29dffd15d08bfdb06cfee93b7d2f585a652dc6/ChallengePhishEmail/Pic7.png)

Taking this IP address to Cisco Talos, I can find out for certain that this IP address has nothing to do with Paypal. From that, I can conclude that this email is definitely a phish. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/7e29dffd15d08bfdb06cfee93b7d2f585a652dc6/ChallengePhishEmail/Pic8.png)


