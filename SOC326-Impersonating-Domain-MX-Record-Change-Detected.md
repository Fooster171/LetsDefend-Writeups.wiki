## SOC326 Impersonating Domain MX Record Change Detected

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic1.png)

This ticket is an alert of an email domain that was changed to impersonate a legitimate email domain. I first went to the Email security page and found the email in question which was responsible for triggering the alert.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic2.png)

At a glance, the email might seem legitimate. However, after noticing the misspelled domain and passing the URL to VirusTotal it certainly seems to be suspicious:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic3.png)

From Log Management, I can see the SMTP address shown when searching for 'letsdefwnd'. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic4.png)

After starting the playbook, I'm presented with instructions to gather some initial information. 

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic5.png)

From the email we can answer most of these questions. 

**1. When was it sent?** -September 18, 2024

**2. What is the email's SMTP Address?** -45.33.23.183

**3. What is the sender address?** - voucher@letsdefwnd[.]io

**4. What is the recipient address?** -mateo@letsdefend[.]io

**5. Is the mail content suspicious?** - Yes

**6. Are there any attachments?** - No, but user is prompted access a provided link.


The next step in the Playbook asks about attachments and URLs:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic6.png)

There is a suspicious link presented to the user, so I selected yes. 


Next, I was asked to check Threat Intelligence sources to gather information about the URL.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic7.png)

The LetsDefend Threat Intelligence page doesn't turn up any information. Of all the options that are presented for 3rd party Threat Intelligence, only VirusTotal returned a result related to this URL. At the time of writing this, the link doesn't resolve to anything. The results from AnyRun are shown below. I used the data from VirusTotal to make the call that the link is indeed malicious. I selected "Malicious".

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic8.png)

The next step in the playbook asks if the email was successfully delivered to the user:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic9.png)

Looking once more at the Email in Email Security, I see that "Allowed" is listed under the action field. The email was definitely delivered to this user.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic10.png)

After confirming the email delivery, the next step in the playbook is to delete the malicious email.


![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic11.png)

On the email security page, there is a garbage bin Icon I used to delete the email.

Next in the playbook, we're asked if the email was interacted with by the user:

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic12.png)

From the log management page I can see traffic from this user to the attacker's website. This is the only user present in the logs attempting to access the malicious site.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic13.png)

Further confirmation can be found on the Endpoint Security page as well under both "Network Actions" and "Browser History"

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic14.png)

Next in the playbook, I'm asked to contain the endpoint to limit the impact from this user interacting with the phish.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic15.png)

The endpoint has been contained.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic16.png)

From here I added a few artifacts from this case.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic17.png)

I left a recap within the notes.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic18.png)

After finishing the playbook, I close the alert as a 'True Positive':

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic19.png)

Another ticket handled successfully.

![](https://github.com/Fooster171/LetsDefend-Writeups/blob/1402fe0de6f083bd477b66fe1937c069df21cd52/SOC326/pic20.png)



