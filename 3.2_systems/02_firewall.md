# Basic Firewall Configuration

## Task 1 --- Install the Firewall

Run:

    sudo apt install ufw

### Screenshot
<img width="2220" height="1482" alt="image" src="https://github.com/user-attachments/assets/0d95b439-f43d-4725-ab63-a46a3a06c03c" />

(Add screenshot)

------------------------------------------------------------------------

## Task 2 --- Enable the Firewall

Run:

    sudo ufw enable

### Screenshot

(Add screenshot)
<img width="2210" height="1484" alt="image" src="https://github.com/user-attachments/assets/9a293428-2e2c-4536-bc11-f05bca18fbeb" />

### Questions

1.  What message appears after enabling the firewall?
Firewall is active and enabled on system startup


This confirms that the firewall has been enabled and will automatically start when the Raspberry Pi boots.
2.  Why are firewalls important?
Firewalls are important because they monitor and control network traffic based on security rules. They help prevent unauthorised connections, reduce security risks and protect systems from potentially harmful network activity.

------------------------------------------------------------------------

## Task 3 --- Allow SSH Access

Run:

    sudo ufw allow ssh
    sudo ufw status

### Screenshot

(Add screenshot)
<img width="2412" height="1374" alt="image" src="https://github.com/user-attachments/assets/0cd43bf3-abbb-4fc7-a85c-e02ea071fdf5" />

### Questions

1.  What rule was added?
A rule was added to allow incoming SSH connections through TCP port 22. This allows authorised users to connect to and manage the Raspberry Pi remotely using SSH.

2.  Why must SSH be allowed?
SSH must be allowed if remote administration is required. Without an appropriate firewall rule, UFW may block incoming SSH connections, preventing administrators from remotely accessing the Raspberry Pi.
### Reflection
This activity helped me understand how firewalls protect computer systems from unauthorised access.

I installed and enabled UFW on my Raspberry Pi and created a firewall rule to allow SSH connections. This demonstrated how a firewall can control incoming network traffic and allow only connections permitted by its security rules.

I learned that firewalls are important because they reduce the risk of unauthorised users accessing a system. They also help protect sensitive information by blocking unwanted network connections.

Allowing SSH showed me that firewall configuration needs to balance security and accessibility. Administrators must allow trusted services while restricting unnecessary access.

Explain how firewalls help protect systems from unauthorised access.
