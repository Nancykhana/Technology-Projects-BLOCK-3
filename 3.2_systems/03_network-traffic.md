<img width="2286" height="536" alt="image" src="https://github.com/user-attachments/assets/7495fc32-8281-4e62-a077-478ec623bd47" /># Observing Network Traffic on Rapsberry Pi

## Task 1 --- Install tcpdump

Run:

    sudo apt install tcpdump

### Screenshot

(Add screenshot)
<img width="2284" height="774" alt="image" src="https://github.com/user-attachments/assets/a61e2341-1181-40d0-9730-6bec7277a70b" />

------------------------------------------------------------------------

## Task 2 --- Capture Network Traffic

Run:

    sudo tcpdump

Let the capture run for about 20 seconds.

### Screenshot

(Add screenshot)

<img width="2286" height="536" alt="image" src="https://github.com/user-attachments/assets/58745cd0-fd58-45a8-a1d4-a98a073ccbf6" />

### Questions

1.  What types of traffic do you observe?
I observed different types of network traffic, including TCP and UDP packets. These are used for communication between devices and servers over a network.


2.  Can you identify IP addresses?
Yes. The captured traffic displays source and destination IP addresses. These identify the devices communicating with each other.

3.  Do you see DNS queries?
Yes, DNS queries can be observed when devices request domain name information. DNS commonly uses UDP port 53 to translate domain names into IP addresses.
### Reflection

Explain what network monitoring can reveal about system activity.

------------------------------------------------------------------------

## Task 3 --- Security Discussion

### Questions

1.  Could sensitive information appear in network traffic?
Yes. Sensitive information such as usernames, passwords and personal data could appear in network traffic if it is transmitted without encryption. Attackers monitoring unencrypted traffic may be able to read this information.                       

2.  Why is HTTPS important for protecting communications?
HTTPS is important because it encrypts communication between a web browser and a website using TLS. This makes it much harder for attackers to read or modify information while it travels across a network.
### Reflection
This activity helped me understand how network monitoring can reveal what is happening on a computer system.

By using tcpdump, I learned that network traffic contains information about communicating devices, IP addresses and different communication protocols.

I also learned that network monitoring can help administrators identify unusual activity, investigate network problems and detect potential security threats.

The security discussion showed me that sensitive information can be exposed if network communications are not encrypted. HTTPS helps protect information by encrypting data during transmission.
Describe what you learned about network visibility and security.
