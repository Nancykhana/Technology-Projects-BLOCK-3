# Exploring the CIA Triad

## Objective

To understand the three main principles of information security: Confidentiality, Integrity and Availability (CIA), using practical Linux commands on a Raspberry Pi.
Understand the **Confidentiality, Integrity and Availability (CIA)** principles using practical tasks on a Raspberry Pi.

---

# Part 1 – Confidentiality

1. Create a confidential file.

    ```bash
    nano secrets.txt
   UW PICO 5.09                                       File: secrets.txt                                        Modified  

                
                     
                 























^G Get Help         ^O WriteOut         ^R Read File        ^Y Prev Pg          ^K Cut Text         ^C Cur Pos          
^X Exit             ^J Justify          ^W Where is         ^V Next Pg          ^U UnCut Text       ^T To Spell        
  ```

1. Write some confidential information.

1. Save the file.

1. Now restrict access:
    ```bash
    chmod 600 secrets.txt
    ```
1. Check permissions:
    ```bash
    ls -l secrets.txt
    ```

**Questions**
- Who can read this file?
Only the file owner can read the file. The owner can also write to it. Group members and other users have no permissions to read, write or execute the file.
- How does file permission protect confidentiality?
File permissions protect confidentiality by restricting access to authorised users. Using chmod 600 ensures that other users cannot access the file through normal file permissions, helping prevent unauthorised disclosure of sensitive information.
## Part 2 – Integrity

1. Create a hash of the file.
    ```bash
    sha256sum secrets.txt
    ```
    _What does "hash" do?
A hash converts the contents of a file into a fixed-length value called a hash digest. SHA-256 produces a 256-bit (64 hexadecimal character) digest. Even a small change to the file normally produces a different hash.
1. Save the output.

1. Modify the file.
    ```bash
    nano secrets.txt
  Yes. After modifying the contents of secrets.txt, the SHA-256 hash changed because the file's contents were different.  ```

1. Run the hash again.


** Questions**
- Did the hash change?
A hash converts the contents of a file into a fixed-length value called a hash digest. SHA-256 produces a 256-bit (64 hexadecimal character) digest. Even a small change to the file normally produces a different hash.
- Why do security systems use hashing?
Security systems use hashing to check data integrity. They can compare hashes to detect whether files or information have been changed, corrupted or tampered with.
3. Why do security systems use hashing?

Security systems use hashing to check data integrity. They can compare hashes to detect whether files or information have been changed, corrupted or tampered with.
Screenshot evidence:

[Insert screenshot showing both SHA-256 hash results here.]

# Part 3 – Availability

1. Check system uptime:
    ```bash
    uptime
    ```

1. List running processes:
    ```bash
    top
uptime
top


The uptime command displays how long the Raspberry Pi has been running, while top displays active processes and system resource usage.    ```

**Questions**
- Why is system uptime important?
System uptime is important because it indicates how long a system has been operating without restarting. High availability helps ensure that services and applications remain accessible to authorised users when needed.
- What happens if a system is unavailable?
If a system becomes unavailable, users cannot access its applications, files or services. This can cause disruption, lost productivity, interrupted communication and possible financial losses.
## Deliverables
Include:
- Screenshot of file permissions
- Screenshot of hash results
- Answers to questions
- Reflection
    >Explain how this activity demonstrated the CIA triad.
    Reflection – How did this activity demonstrate the CIA Triad?
This practical activity demonstrated all three principles of the CIA Triad.
- Confidentiality: I used Linux file permissions (chmod 600) to restrict access to a confidential file and prevent unauthorised users from reading it.
- Integrity: I used the SHA-256 hashing command to check whether the contents of a file had changed. Modifying the file produced a different hash, demonstrating how hashing can identify changes.
- Availability: I used the uptime and top commands to examine system operation, running processes and resource usage. These tools help monitor system performance and availability.
Overall, I learned that information security involves more than protecting information from unauthorised access. It also involves ensuring that information remains accurate and that systems are available whenever they are needed.

The CIA Triad provides an important foundation for protecting computer systems, networks and data.

Conclusion

The activity helped me understand how practical Linux commands can support cybersecurity. Confidentiality protects information, integrity protects its accuracy, and availability ensures that systems and information can be accessed when required.
