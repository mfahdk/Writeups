# Food Store – Android SQL Injection Challenge

A hands-on Android application security lab focused on identifying and exploiting a SQL Injection (SQLi) vulnerability in the signup functionality of a fictional Food Store application. The objective is to reverse engineer the APK, analyze its database interactions, and exploit the vulnerable signup process to register as a Pro user.

**Key Concepts:** Android Reverse Engineering, SQL Injection (SQLi), Database Analysis, Input Validation, and Secure Coding.

**Tools:** JADX, and ADB.

## Installing app on the device
Before anything, I connected my physical Android device to my Debian virtual machine using ADB over Wi-Fi. I configured the Windows host's ADB server to allow remote connections and used scrcpy to mirror and interact with the Android device directly from the VM.
And to install the APK file on my device, I used the command `adb install appname.apk`. And upon opening it, we see a login and signup page. My instincts tell me this it where the SQLi vulnerability arises but we’ll have to look into the code to confirm that.

![Image Alt](https://github.com/mfahdk/Writeups/blob/main/MobileHackingLabs/Food/1.png)


## APK Decompilation and Source Code Analysis
Used JADX to decompile the Food Store APK and extract its source code into a readable format. This allowed me to inspect the application's Java code, understand its database interactions, and investigate the signup functionality for potential SQL injection vulnerabilities.
```
jadx -d <output_directory> <path_to_apk>
```

![Image Alt](https://github.com/mfahdk/Writeups/blob/main/MobileHackingLabs/Food/2.png)

Identified the three main activities declared in the Android Manifest:

- **LoginActivity:** Handles the application's login functionality and serves as the entry point.
- **MainActivity:** Handles the application's main interface and functionality.
- **Signup:** Handles user registration.

![Image Alt](https://github.com/mfahdk/Writeups/blob/main/MobileHackingLabs/Food/3.png)
 
Looking deeper into the source code for ‘MainActivity’, ‘Signup’ and ‘LoginActivity’, I find a DBHelper class within Signup.

![Image Alt](https://github.com/mfahdk/Writeups/blob/main/MobileHackingLabs/Food/4.png)
 
## Identifying the SQLi Vulnerability

Within the `addUser()` method is where the vulnerability arises. After examining the code, I identified that the SQL query is constructed through string concatenation, directly inserting the user-provided username into the query without proper sanitization or parameterization.

Although the password and address are Base64-encoded, the username is inserted directly into the SQL statement. The resulting query is executed using `db.execSQL()`, making the username field vulnerable to SQL Injection.

The hardcoded `isPro` value of `0` also caught my attention, as it determines whether a newly registered account is a Pro user.

![Image Alt](https://github.com/mfahdk/Writeups/blob/main/MobileHackingLabs/Food/5.png)

## Exploiting the SQL Injection

After identifying the vulnerable `addUser()` method, I tested the injection through the Android application's signup page using the following values:

**Signup Payload:**

| Field | Value |
|---|---|
| Username | `admin', 'dGVzdA==', 'dGVzdEFkZHJlc3M=', 1),('test` |
| Password | `dGVzdA==` |
| Address | `dGVzdEFkZHJlc3M=` |
| isPro | `0` (default application value) |

The application constructs its SQL query by concatenating the supplied username, encoded password, and encoded address.

The injected username changes the structure of the original query, effectively producing:

```sql
INSERT INTO users (username, password, address, isPro)
VALUES ('admin', 'dGVzdA==', 'dGVzdEFkZHJlc3M=', 1),
       ('test', 'dGVzdA==', 'dGVzdEFkZHJlc3M=', 0);
```
![Image Alt](https://github.com/mfahdk/Writeups/blob/main/MobileHackingLabs/Food/6.png)
 
After logging in with the newly created `admin` account and its decoded password, I confirmed the exploit was successful and gained Pro privileges. In a real-world scenario, this vulnerability could allow attackers to bypass access controls, escalate privileges, and manipulate or access sensitive database records.

