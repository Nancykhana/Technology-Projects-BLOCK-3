# Password Security

## Task 1 --- Test a Weak Password

Run:

    echo "password123" | cracklib-check

### Screenshot <img width="1998" height="320" alt="image" src="https://github.com/user-attachments/assets/50e4fb35-0516-4d4b-ba21-0696d4addbbe" />


(Add screenshot here)

### Questions

1.  What does the tool say about the password?
The tool identifies password123 as a weak password because it is based on a common dictionary word.

2.  Why is this password weak?
- It uses the very common word "password".
- It contains a predictable number sequence (123).
- It is easy for hackers to guess.
- It is commonly found in password dictionaries used in automated attacks.
### Reflection
Weak passwords are dangerous because hackers can guess or crack them easily using automated tools. If someone uses a weak password, their personal information, online accounts and sensitive data could be stolen. Weak passwords also increase the risk of identity theft and unauthorized access. Using strong, unique passwords helps protect accounts and personal information.
Explain why weak passwords are dangerous.

------------------------------------------------------------------------

## Task 2 --- Test a Strong Password

Run:

    echo "Tr4!nBicyclePlanet" | cracklib-check

### Screenshot 

(Add screenshot here) <img width="1444" height="482" alt="image" src="https://github.com/user-attachments/assets/9ff53895-896d-401a-a74a-9a359d42302c" />


### Questions

1.  What result did the tool return?
The expected result is:
Tr4!nBicyclePlanet: OK
This means that CrackLib accepts the password and does not identify it as weak according to its password-checking rules.

2.  What characteristics make this password stronger?
- It is relatively long.
- It contains uppercase and lowercase letters.
- It includes numbers.
- It contains a special character (!).
- It combines multiple words, making it less predictable than a simple password.
### Reflection
At least three characteristics of strong passwords are:
1. Length: Strong passwords should be long, preferably 14–16 characters or more.
2. Complexity: They should use a mixture of uppercase letters, lowercase letters, numbers and special characters.
3. Unpredictability: They should avoid common words, names, birthdays and predictable number sequences.
4. Uniqueness: A different password should be used for every online account.
------------------------------------------------------------------------

## Task 3 --- Password Analysis

Evaluate the following passwords:
Password evaluation
Password	Strength	Reason
123456	Very weak	Simple number sequence that is easy to guess.
qwerty	Very weak	Common keyboard pattern.
P@ssword1	Weak	Uses a common word with predictable character substitutions.
correcthorsebatterystaple	Strongest of these	Much longer and contains multiple words.
### Questions

1.  Which passwords are weak?
The following passwords are weak:
- 123456
- qwerty
- P@ssword1
They are weak because they use common sequences, keyboard patterns or predictable variations of familiar words.

2.  Which password is strongest?
correcthorsebatterystaple is the strongest of the four passwords because it is much longer than the others.

3.  Why?
Its length makes it harder to crack through brute-force attacks. It also contains several words rather than a short, predictable sequence.

However, because this is a well-known password example, it should not be used as an actual password.
### Reflection
I learned that password strength is not just about adding numbers and special characters. Password length, uniqueness and unpredictability are also very important.

Short passwords and common phrases can be guessed easily by hackers using automated tools. Longer passwords or randomly generated passphrases provide better protection.

I also learned that using a unique password for every account is important because if one password is stolen, other accounts will remain protected.
Explain what you learned about password strength.
