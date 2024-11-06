## SOC326 Impersonating Domain MX Record Change Detected

(PIC1)

This ticket is an alert of an email domain that was changed to impersonate a legitimate email domain. I first went to the Email security page and found the email in question which was responsible for triggering the alert.

(PIC2)

At a glance, the email might seem legitimate. However, after noticing the misspelled domain and passing the URL to VirusTotal it certainly seems to be suspicious:

(PIC3)

From Log Management, I can see the SMTP address shown when searching for 'letsdefwnd'. 

(PIC4)

After starting the playbook, I'm presented with instructions to gather some initial information. 

(PIC5)

From the email we can answer most of these questions. 

**1. When was it sent?** -September 18, 2024

**2. What is the email's SMTP Address?** -45.33.23.183

**3. What is the sender address?** - voucher@letsdefwnd[.]io

**4. What is the recipient address?** -mateo@letsdefend[.]io

**5. Is the mail content suspicious?** - Yes

**6. Are there any attachments?** - No, but user is prompted access a provided link.


The next step in the Playbook asks about attachments and URLs:

(PIC6)

There is a suspicious link presented to the user, so I selected yes. 


Next, I was asked to check Threat Intelligence sources to gather information about the URL.

(PIC7)

The LetsDefend Threat Intelligence page doesn't turn up any information. Of all the options that are presented for 3rd party Threat Intelligence, only VirusTotal returned a result related to this URL. At the time of writing this, the link doesn't resolve to anything. The results from AnyRun are shown below. I used the data from VirusTotal to make the call that the link is indeed malicious. I selected "Malicious".

(PIC8)

The next step in the playbook asks if the email was successfully delivered to the user:

(PIC9)

Looking once more at the Email in Email Security, I see that "Allowed" is listed under the action field. The email was definitely delivered to this user.

(PIC10)

After confirming the email delivery, the next step in the playbook is to delete the malicious email.


(PIC11)

On the email security page, there is a garbage bin Icon I used to delete the email.

Next in the playbook, we're asked if the email was interacted with by the user:

(PIC12)

From the log management page I can see traffic from this user to the attacker's website. This is the only user present in the logs attempting to access the malicious site.

(PIC13)

Further confirmation can be found on the Endpoint Security page as well under both "Network Actions" and "Browser History"

(PIC14)

Next in the playbook, I'm asked to contain the endpoint to limit the impact from this user interacting with the phish.

(PIC15)

The endpoint has been contained.

(PIC16)

From here I added a few artifacts from this case.

(PIC17)

I left a recap within the notes.

(PIC18)

After finishing the playbook, I close the alert as a 'True Positive':

(PIC19)

Another ticket handled successfully.

(PIC20)



