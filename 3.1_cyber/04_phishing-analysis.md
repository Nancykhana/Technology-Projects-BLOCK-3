# Phishing Investigation

## Task 1 --- Analyse a Suspicious Email

>**Subject**: ⚠ Urgent: Your Account Will Be Locked in 24 Hours!
>
>**From**: Security Team <support@secure-verification-update.com>
>
>**To**: you@example.com
>
>Hello User,
>
>We detected unusual activity on your account. For your security, your access will be temporarily suspended within 24 hours unless you verify your information.
>
>Please click the link below to avoid interruption:
>
>👉 Verify Your Account Now
[http://secure-update-verification.com/login-confirmation](https://secure-update.verify-account-check.example.com/login/redirect/authentication_step2/?sessionid=3f9a2b8c7d1e44aa92f1b0f8f&token=invalid123456789&continue=http%3A%2F%2Fupdate-alert-confirmation.example.net%2Fverify%2Fuser%2Fsecurity%2Fcheck%2F?id=889201&source=email_warning)
>
>Failure to verify may result in permanent loss of access and data.
If you believe this is a mistake, reply with your full name, date of birth, and password so we can assist you.
>
>**Thank you,**
>
>**Account Support Team**
>
>**Security Department**



### Questions

1.  Who appears to be the sender?
The sender appears to be the Security Team, using the email address support@secure-verification-update.com.

2.  Does the email create urgency or pressure?
Yes. The email creates urgency by threatening to lock the account within 24 hours unless the recipient verifies their information. This pressures the user into acting quickly without thinking carefully.
3.  Are there spelling or grammar mistakes?
There are no obvious spelling or major grammar mistakes. However, the generic greeting "Hello User" and unusual wording are suspicious.
4.  Does the link match the organisation domain?
No. The link uses secure-update-verification.com, which does not match the sender's domain, secure-verification-update.com. This is a warning sign of phishing.
### Reflection
Attackers use phishing emails to trick people into revealing sensitive information, such as passwords, bank details and personal information. They may also use phishing to spread malware, steal money or gain unauthorised access to accounts. They often pretend to be trusted organisations to make their emails look genuine.
Explain why attackers use phishing emails.

------------------------------------------------------------------------

## Task 2 --- Link Inspection

Hover over the link in the email (or copy link) and inspect the URL.

# screenshot

However, the destination is suspicious because it uses an unfamiliar domain and an insecure HTTP connection rather than HTTPS.
(Add screenshot) <img width="2216" height="1340" alt="image" src="https://github.com/user-attachments/assets/529f3fc5-2cf2-449b-a9de-1b8cb7217668" />


### Questions

1.  Does the displayed link match the actual URL?
The displayed link and the URL provided in the email appear to match:

http://secure-update-verification.com/login-confirmation

However, the destination is suspicious because it uses an unfamiliar domain and an insecure HTTP connection rather than HTTPS.

2.  Are there unusual domain names?
Yes. The domain secure-update-verification.com is unusual because it uses several security-related words to appear trustworthy. It does not clearly identify a recognised organisation and is different from the sender's email domain.
### Reflection
Users should inspect links before clicking because attackers can create fake websites that look like genuine login pages. These websites may steal passwords, personal information and banking details. Checking the URL helps users identify suspicious or misleading websites and avoid scams. Users should also avoid clicking unexpected links and visit official websites by typing their addresses directly into the browser.
Explain why users should always inspect links before clicking them.
