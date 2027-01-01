# Detecting Suspicious Activity

## Objective

Learn about **detective security controls**.

---

## Step 1 – View authentication logs

```bash
sudo cat /var/log/auth.log
Detecting Suspicious Activity
Objective: Learn how detective security controls help identify suspicious activity by examining authentication logs and login attempts.
Step 1 – View authentication logs
Command:
sudo cat /var/log/auth.log
Explanation:

This command displays the authentication log file. It contains records of login attempts, authentication events, SSH connections and other security-related activities.
Screenshot 1: Authentication logs.
```

## Step 2 – Search for login attempts
```bash
grep "Failed password" /var/log/auth.log
```
Search for failed login attempts
Command:
grep "Failed password" /var/log/auth.log
Explanation:

This command searches the authentication log for failed password attempts. It helps identify unsuccessful login attempts that could indicate someone is trying to access the system without permission.

Screenshot 2: Failed login search results.

## Step 3 – View recent logins
```bash
last
```
View recent logins
Command:
last


Explanation:

This command displays a history of recent login sessions, including usernames, login times and terminal or remote connection information.

## Questions
- What information appears in authentication logs?
Authentication logs contain information about login attempts, usernames, successful and failed logins, SSH connections, timestamps and authentication errors.
- Why are logs important in cybersecurity?
Logs are important because they help administrators monitor system activity, investigate security incidents and identify possible attacks. They also provide evidence that can be used to understand what happened during a security incident.
- What might indicate suspicious activity?
Examples of suspicious activity include:
- Multiple failed password attempts.
- Login attempts from unfamiliar IP addresses.
- Login attempts using unknown usernames.
- Successful logins at unusual times.
- Unexpected remote SSH connections.
## Deliverables
Include screenshots of:
- authentication logs
- failed login search results
<img width="2264" height="1194" alt="image" src="https://github.com/user-attachments/assets/14bb334e-ba0f-40c4-97f8-4e62b7ac1cb6" />
Final reflection
This activity taught me that detective security controls help identify potential security threats by monitoring and reviewing system activity.

I learned that authentication logs provide valuable information about who is attempting to access a system and whether their login attempts are successful. Searching for failed passwords can help identify possible brute-force attacks.

Overall, I understand that regularly checking security logs is important because it allows administrators to detect suspicious behaviour and respond to threats before they cause serious damage.
