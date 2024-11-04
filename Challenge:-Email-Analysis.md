## Email Analysis
You recently received an email from someone trying to impersonate a company, your job is to analyze the email to see if it is suspicious.


Email: C:\Users\LetsDefend\Desktop\Files\BusinessEmail.zip
Password: infected

Attachment: C:\Users\LetsDefend\Desktop\Files\united_scientific_equipent.zip
Password: infected



This challenge prepared by [ZaadoOfc](https://www.linkedin.com/in/zaid-shah-05527a22b/)

The first three questions can be answered by looking at the email as its first shown. I opened up the Files/BusinessEmail.zip and hit Ctrl+U (or go View -> Message Source) to see the headers needed for the rest of the questions.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/a2dbed4e09d4846c811ba4f6386d5b9a18c81df6/ChallengeEmailAnalysis/Pic1.png)

### Question 1: What is the sending email address?
Answer: yanting@united[.]com[.]sg

### Question 2: What is the email address of the recipient?
Answer: admin@malware-traffic-analysis[.]net

### Question 3: What is the subject line of the email?
Answer: united scientific equipment

### Question 4: What date was the Email sent? Date format: MM/DD/YYYY
Answer: 2/8/2021

Looking at the email when I first opened it, it shows a date of February 9. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/a2dbed4e09d4846c811ba4f6386d5b9a18c81df6/ChallengeEmailAnalysis/Pic2.png)

However, once I opened the message source, it showed a date of February 8th as the date the email was sent. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/a2dbed4e09d4846c811ba4f6386d5b9a18c81df6/ChallengeEmailAnalysis/Pic3.png)


### Question 5: What is the originating IP?
Answer: 71[.]19[.]248[.]52

The originating IP was found within the email header's first "Recieved" line:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/a2dbed4e09d4846c811ba4f6386d5b9a18c81df6/ChallengeEmailAnalysis/Pic4.png)


### Question 6: What country is the IP address from?
Answer: Canada

After I retrieved the originating IP address, I took this to Cisco Talos for more information. Underneath "Location Data", I can see that Canada is listed.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/a2dbed4e09d4846c811ba4f6386d5b9a18c81df6/ChallengeEmailAnalysis/Pic5.png)


### Question 7: What is the name of attachment when you unzip it(including extension)?
Answer: united scientific equipent.exe

The attachment is located in the 'Files' section as a .zip file. I saw the obvious spelling error for "equipent", because we all know hackers can't spell.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/a2dbed4e09d4846c811ba4f6386d5b9a18c81df6/ChallengeEmailAnalysis/Pic6.png)

### Question 8: What is the SHA-256 hash of the file?
Answer: 9909753bfb0ac8ab165bab3555233d03b01a9274a92e57c022f87ccbe51ca415

On the windows machine which hosts this lab, I went to the search bar and typed "Hash". An application called HashCalc popped up. After opening Hashcalc and pointing it to the .exe file provided as the email attachment, I retrieved the SHA-256 hash.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/a2dbed4e09d4846c811ba4f6386d5b9a18c81df6/ChallengeEmailAnalysis/Pic7.png)

### Question 9: Is the email attachment malicious?
Answer: Yes

Now that I have the SHA-256 hash for the email's attachment, I can use this to gather more information. I went to VirusTotal and entered the hash to get confirmation that the file is indeed malicious. From this, I can conclude the malicious nature of this email.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/a2dbed4e09d4846c811ba4f6386d5b9a18c81df6/ChallengeEmailAnalysis/Pic8.png)