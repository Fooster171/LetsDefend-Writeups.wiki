## Log Analysis With Sysmon

Our company has experienced a breach on one of its endpoints. Your task is to investigate the breach thoroughly by analyzing the Sysmon logs of the compromised endpoint to gather all necessary information regarding the attack.



File location: C:\Users\LetsDefend\Desktop\ChallengeFile\Sysmon_chall.zip



File Password: infected

### Question 1: Which file gave access to the attacker?
Answer: IDM.exe 

Event Viewer can be an absolute beast to try look through, but since there wasn't any information to get a pretext of why we're looking at these events I decided to scroll through and see if I could find anything to get this investigation started.

Looking over the different eventids that are present, I can see that EventID 11 shows up frequently. EventID 11 in sysmon is for file creation and update events, so I thought this might be a good place to start since the question is about files. I started looking through and found some entries referencing IDM.exe which stands for internet download manager. This line in particular mentioned IDM.exe and mimikatz.exe, so I figured that this was a giveaway that IDM.exe was a stepping stone for our attacker:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1c2443d9d67d270ace0ce408ebb2fb706795d63a/ChallengeLogAnalysisSysmon/pic1.png)

### Question 2: What did the attacker use to bypass UAC? Mention the EXE.
Answer: fodhelper.exe

Since I now have a piece of information I can try and expand on, I'm going to switch tools. Instead of Event Viewer, I'm going to use "Event Log Explorer" in the Tools folder on the lab machine's desktop. This will make it easy to filter logs by specific keywords. In order to use the tool, you'll need to go to https://eventlogxp.com/ and fill out a form for a free license. Once you have the license, you can use that in the VM to open up the program and parse through the events provided by the challenge. 

After loading up the challenge events in Event Log Explorer, I used the filter button and in the "Text in Description" field I used "idm.exe" as a filter parameter. I narrowed down the results to a smaller list and after looking through them, I saw "fodhelper.exe" listed in one of the events. After a quick google search, I confirmed that this is a executable that can be used to bypass UAC.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1c2443d9d67d270ace0ce408ebb2fb706795d63a/ChallengeLogAnalysisSysmon/pic2.png)

### Question 3: What registry path and value was used by the above EXE to gain higher privileges? (path\value)
Answer: HKCU:\Software\Classes\ms-settings\shell\open\command\sEpQhpkr

To answer this question, we're going to filter the Events using "Fodhelper.exe" as a keyword. After updating the "Text in description" field again using this new exe that was found in the last question we can see a smaller set of results. Among these, we can see a registry path that looks like our answer. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1c2443d9d67d270ace0ce408ebb2fb706795d63a/ChallengeLogAnalysisSysmon/pic3.png)


### Question 4: The attacker dropped a file. What is the file location?
Answer: C:\Users\Gabr\Downloads\mimikatz.exe

I accidentally answered this question when browsing through the events to get a starting point. However, if I pretend that I didn't I would probably check somewhere like the downloads folder. While investigating I've already seen that "Gabr" is the user in question here, so I'm going to open up the filter again and enter "C:\Users\Gabr\Downloads". After checking the downloads folder to look for suspicious files, I once again find Mimikatz:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1c2443d9d67d270ace0ce408ebb2fb706795d63a/ChallengeLogAnalysisSysmon/pic4.png)


### Question 5: What are the technique name and ID used by the dropped EXE?
Answer: Credential Dumping: T1003

A quick google search of "Mitre Technique Mimikatz" provided the answer. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1c2443d9d67d270ace0ce408ebb2fb706795d63a/ChallengeLogAnalysisSysmon/pic5.png)

### Question 6: What is the name of the attack?
Answer: Pass the hash

I looked long and hard and couldn't really find any event IDs that I could relate to a Pass the Hash attack. The answer for this question falls within the "If you know, you know" category I guess. If you aren't familiar with Mimikatz, it's a popular tool mainly for stealing passwords and kerberos tickets. Knowing this, we can take a guess that since Mimikatz is in use it's likely a "Pass the hash" attack. I guessed correctly.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1c2443d9d67d270ace0ce408ebb2fb706795d63a/ChallengeLogAnalysisSysmon/pic6.png)

### Question 7: What EXE did the attacker run using elevated privileges from the above attack?
Answer: powershell.exe


Within the Event Log Explorer, I started going down the rabbit hole further. I updated my filter once more using "mimikatz" as my parameter and one of the lines shows a powershell command. In order for Mimikatz to perform the actions it needs to, it would absolutely need elevated privileges to run. Powershell can certainly be a great way to accomplish that.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1c2443d9d67d270ace0ce408ebb2fb706795d63a/ChallengeLogAnalysisSysmon/pic7.png)


### Question 8: 
Answer: 012e382049b88808e2d0b26e016dc189f608deea9b6cc993ce24a57c99dd93d1.exe

For this last question, I kept going down the rabbit hole all the way to the bottom. Since the attacker has elevated permissions using powershell, I decided to use "powershell.exe" as my new filter parameter in order to see if they performed any other actions. Sure enough, if we look through the events, we can see commands run through powershell to contact an attacker's web server to download the highlighted file below. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1c2443d9d67d270ace0ce408ebb2fb706795d63a/ChallengeLogAnalysisSysmon/pic8.png)

We can see that the name of the file is a hash. Taking this even further, we can search that hash in Virustotal:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1c2443d9d67d270ace0ce408ebb2fb706795d63a/ChallengeLogAnalysisSysmon/pic9.png)