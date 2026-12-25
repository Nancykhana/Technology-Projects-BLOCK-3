# Exploring Your System's Security

## Task 1 --- List System Users

Run:

    cat /etc/passwd

### Screenshot

(Add screenshot here)<img width="1710" height="1318" alt="image" src="https://github.com/user-attachments/assets/38f41d29-0110-453b-89ab-49b35f2a510a" />


### Questions

1.  How many users exist on the system?
The number of user accounts can be found by counting the lines in /etc/passwd. Each line represents one account.

2.  Which accounts appear to be system accounts?

System accounts commonly include:
- root – the administrator account.
- daemon – runs background services.
- bin – associated with system binaries.
- sys – used for system operations.
- www-data – commonly used by web servers.
- nobody – an account with limited privileges.
- messagebus – used for system messaging.

3.  Why do operating systems create system accounts?

Operating systems create system accounts to run background services and applications securely without giving every service administrator privileges. This helps separate responsibilities and limits the damage that can occur if a service is compromised.

### Reflection
Understanding system users is important for cybersecurity because it helps administrators identify legitimate accounts and detect suspicious or unauthorized accounts. It also helps ensure that users have only the permissions they need, reducing the risk of unauthorized access.


Explain why understanding system users is important for cybersecurity.

------------------------------------------------------------------------

## Task 2 --- Inspect Running Processes

Run:

    ps aux

### Screenshot <img width="2592" height="1428" alt="image" src="https://github.com/user-attachments/assets/31e1b6bd-bae7-4c39-bcf1-792cda012848" />

(Add screenshot here)

### Questions

1.  Which processes are running as `root`?
Processes running as root are identified by the root username in the first column of the ps aux output.

Common examples include:
- System initialization processes.
- System service managers.
- Networking services.
- Security and logging services.
The exact processes depend on the Linux system.


2.  Why can processes running as root be dangerous?
Root has the highest level of permissions in Linux. Processes running as root can access protected files, modify system configurations, manage users, and control important system services.
If a root process contains a security vulnerability, attackers may be able to gain complete control of the system.

3.  What could happen if a malicious program ran with root privileges?
A malicious program with root privileges could:
- Steal sensitive information.
- Modify or delete important files.
- Create unauthorized user accounts.
- Install malicious software.
- Disable security protections.
- Gain persistent control of the system.
   
### Reflection
I learned that system processes perform important tasks in the background and that their permissions are essential for system security. Processes running as root require particular attention because they have extensive access to the operating system. Monitoring processes helps identify suspicious activity and potential security threats.

What did you learn about system processes and security?

------------------------------------------------------------------------

## Task 3 --- Identify Open Network Ports

Run:

    ss -tuln

### Screenshot <img width="1568" height="442" alt="image" src="https://github.com/user-attachments/assets/39c6cabe-ea95-400d-96ea-61c300696086" />


(Add screenshot here)

### Questions

1.  Which ports are open?
The open ports are displayed in the Local Address:Port column of the command output.
Port	Common purpose
22	SSH remote access
53	DNS
80	HTTP web traffic
443	HTTPS secure web traffic
3306	MySQL database
These are examples only, not confirmed results from your machine.

2.  Which services appear to be listening?
Services can sometimes be identified by their port numbers.

- Port 22 – SSH service.
- Port 80 – HTTP web server.
- Port 443 – HTTPS web server.
- Port 53 – DNS service.
- Port 3306 – MySQL database service.
The ss -tuln command does not display service names by default. To identify the programs associated with listening ports, run:

3.  Why might open ports represent a security risk?
Open ports can allow external devices to communicate with services running on a computer. If these services are misconfigured, outdated, or vulnerable, attackers may exploit them to gain unauthorized access.

Unnecessary open ports increase the system's potential attack surface.
### Reflection
I learned that open network ports provide communication channels between a computer and other devices. Although they are necessary for services such as websites and remote administration, they can introduce security risks. Administrators should monitor open ports, disable unnecessary services, use firewalls, and keep software updated.


Explain the relationship between open ports and potential attack
surfaces.
