# Understanding File Permissions

## Task 1 --- Create a File

Run:

    touch secret.txt
    ls -l secret.txt

### Screenshot <img width="880" height="264" alt="image" src="https://github.com/user-attachments/assets/d758282e-0f10-4c09-9808-4cefb685e864" />


(Add screenshot here)

### Questions

1.  Who owns the file?
# Understanding File Permissions

## Task 1 --- Create a File

Run:

    touch secret.txt
    ls -l secret.txt

### Screenshot <img width="880" height="264" alt="image" src="https://github.com/user-attachments/assets/d758282e-0f10-4c09-9808-4cefb685e864" />


(Add screenshot here)

### Questions

1.  Who owns the file?
The user who created the file owns it. The group is usually the creator's default group.
2.  What are the default permissions?
The default permissions are usually 644 (-rw-r--r--).
- Owner: Read and write.
- Group: Read only.
- Others: Read only.
### Reflection
File ownership is important because it determines who can access, modify, or manage a file. It helps protect sensitive information and prevents unauthorized users from changing or deleting files.
Why is file ownership important in Linux systems?

------------------------------------------------------------------------

## Task 2 --- Restrict File Permissions

Run:

    chmod 600 secret.txt
    ls -l secret.txt

### Screenshot
-rw-------  1 samanthakhana  staff  0 20 Nov 16:53 secret.txt
(base) samanthakhana@Nancys-MacBook-Air ~ % 
(Add screenshot here)

### Questions

1.  Who can read the file now?
Only the file owner can read the file. The owner can also write or modify it.
2.  Who cannot access it?
Group members and other users cannot read, write, or execute the file.

------------------------------------------------------------------------

## Task 3 --- Open Permissions (Security Risk)

Run:

    chmod 777 secret.txt
    ls -l secret.txt

### Screenshot
-rwxrwxrwx  1 samanthakhana  staff  0 20 Nov 16:53 secret.txt
(base) samanthakhana@Nancys-MacBook-Air ~ % 

(Add screenshot here)

### Questions

1.  Who can access the file now?
Everyone can read, write, and execute the file, including:
- The owner.
- Members of the group.
- All other users.

2.  Why might this configuration be dangerous?
This configuration is dangerous because it gives every user full access to the file. Unauthorized users could read confidential information, modify the contents, or delete the file. It creates a security risk and reduces the protection of sensitive data.

3.  What are the default permissions?
Summary of File Permissions
Permission	Numeric value	Meaning
644	644	Owner reads/writes; others read
600	600	Only owner reads/writes
777	777	Everyone reads/writes/executes
### Reflection
Linux file permissions are important because they protect files from unauthorized access and modification. Using appropriate permissions helps maintain privacy, security, and control over files. The chmod 600 setting is more suitable for sensitive files such as secret.txt, while chmod 777 should generally be avoided because it allows everyone full access.
Why is file ownership important in Linux systems?

