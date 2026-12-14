# Food Store – Android SQLi Challenge

A hands-on Android application security lab focused on identifying and exploiting a SQL Injection (SQLi) vulnerability in the signup functionality of a fictional Food Store application. The objective is to reverse engineer the APK, analyze its database interactions, and exploit the vulnerable signup process to register as a Pro user.

**Key Concepts:** Android Reverse Engineering, SQL Injection (SQLi),
Database Analysis, Input Validation, Secure Coding, and OWASP MASVS/MASTG.

**OWASP Mapping:** This lab maps to MASVS-CODE-4 and demonstrates
MASTG-style static and dynamic analysis techniques.

**Tools:** JADX, and ADB.

## Installing app on the device
Before anything, I connected my physical Android device to my Debian virtual machine using ADB over Wi-Fi. I configured the Windows host's ADB server to allow remote connections and used scrcpy to mirror and interact with the Android device directly from the VM.
And to install the APK file on my device, I used the command `adb install appname.apk`. And upon opening it, we see a login and signup page. My instincts tell me this it where the SQLi vulnerability arises but we’ll have to look into the code to confirm that.

![Image Alt](https://github.com/mfahdk/Writeups/blob/main/MobileHackingLabs/Food/1.png)

## Initial APK Analysis with MobSF

Before manually decompiling the APK, I performed an initial static analysis using **Mobile Security Framework (MobSF)** to identify potential security issues and assess the application's security posture.

The scan reported a **security score of 60/100** and highlighted several findings, including:

- **2 High-severity findings:** Security issues identified by MobSF that warrant further investigation.
- **R8 build without markers:** MobSF flagged the build as potentially suspicious because the APK did not contain the expected R8-related markers. This is an indicator for further investigation, not confirmation of malicious activity.

![Image Alt](https://github.com/mfahdk/Writeups/blob/main/MobileHackingLabs/Food/mobsf1.png)

I also reviewed the Android Manifest analysis provided by MobSF. One notable finding was that **Android Debuggable was enabled** (`android:debuggable="true"`).

This allows debugging tools to interact with the application and can expose additional opportunities for runtime inspection and dynamic analysis. It is generally not recommended for production builds.

![Image Alt](https://github.com/mfahdk/Writeups/blob/main/MobileHackingLabs/Food/mobsf2.png)

These initial findings provided useful leads for the subsequent manual analysis using JADX and dynamic testing.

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

## Dynamic Analysis with Frida

To observe the SQL queries at runtime, I used **Frida** with a rooted Genymotion Android emulator. First, I pushed the matching Frida Server binary to the device, granted execution permissions, and started the server.

```bash
adb push frida-server-17.31.1-android-x86_64 /data/local/tmp/frida-server
````

On the Android shell:

```
su
chmod 755 /data/local/tmp/frida-server
/data/local/tmp/frida-server &
```

[Frida Server Setup](https://github.com/mfahdk/Writeups/blob/main/MobileHackingLabs/Food/frida1.png)

### **Hooking SQLiteDatabase.execSQL()**

I created a Frida script (`foodstore.js`) to hook Android's `SQLiteDatabase.execSQL()` method and print SQL queries whenever the application executes them.

**foodstore.js**

```
Java.perform(function() {
    var SQLiteDatabase = Java.use("android.database.sqlite.SQLiteDatabase");
    var execSQL = SQLiteDatabase.execSQL.overload("java.lang.String");

    execSQL.implementation = function(sql) {
        console.log("\nexecSQL called with SQL: " + sql);
        return execSQL.call(this, sql);
    };
});
```

After launching the application with Frida and registering a user, I captured the SQL statements in the Frida console. The output confirmed that the injected username modified the original SQL query, creating an additional record with `isPro` set to `1`.

[Frida SQL Execution Output](https://github.com/mfahdk/Writeups/blob/main/MobileHackingLabs/Food/frida2.png)

## Impact

In this lab, the SQL injection allowed an attacker-controlled signup
value to alter the database query and create an account with Pro privileges.

In a real application, the impact would depend on the database permissions
and authorization design. Potential consequences could include unauthorized
changes to database records or access to functionality intended for
privileged users.

## Recommended Remediation

- Use **parameterized queries** or Android's `SQLiteDatabase.insert()`
  with `ContentValues` instead of concatenating user input into SQL.
- Validate inputs against expected formats and lengths, but do not rely
  on validation alone to prevent SQL injection.
- Enforce subscription privileges on a trusted backend rather than
  relying solely on a value stored or controlled by the client.
- Do not use Base64 as password protection. Use a trusted authentication
  system and appropriate server-side password hashing.

## OWASP MASVS/MASTG Mapping

### MASVS-CODE-4: Input Validation

[MASVS-CODE-4](https://mas.owasp.org/MASVS/controls/MASVS-CODE-4/)
requires applications to validate and sanitize untrusted input.

In this lab, the username was concatenated into an SQL statement. The
untrusted input changed the query's structure and resulted in an account
being created with `isPro` set to `1`.

### MASTG Testing Approach

The assessment used techniques described in the
[OWASP Mobile Application Security Testing Guide](https://mas.owasp.org/MASTG/):

1. **Static analysis:** Decompiled the APK and traced signup input to the
   SQL query in `addUser()`.
2. **Dynamic testing:** Submitted a crafted username through the signup
   page and checked the resulting account.
3. **Impact assessment:** Confirmed unauthorized Pro access within the lab
   and documented remediation recommendations.

