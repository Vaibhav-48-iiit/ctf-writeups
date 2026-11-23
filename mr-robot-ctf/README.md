# Mr Robot CTF (TryHackMe)

## Overview

Mr Robot is a Linux-based Capture The Flag (CTF) room on TryHackMe,
inspired by the television series *Mr. Robot*. The objective is to
compromise a vulnerable machine, discover three hidden keys, and
ultimately obtain root access.

The challenge focuses on practical penetration-testing techniques,
including network reconnaissance, web enumeration, WordPress
exploitation, password hash cracking, Linux user enumeration, and
privilege escalation.

The main learning objectives were:

-   Understand how to identify exposed network services.
-   Discover hidden directories and sensitive information on a web
    server.
-   Understand WordPress authentication and exploitation.
-   Gain initial access through an authenticated web application.
-   Identify and crack password hashes.
-   Understand Linux file permissions and SUID binaries.
-   Escalate privileges from a low-privileged user to root.

## Environment

The assessment was performed in an authorized TryHackMe lab environment.

**Environment and tools:**

-   Attacker machine: Kali Linux
-   Target machine: TryHackMe Mr Robot
-   Network access: TryHackMe VPN connection
-   Network scanning: Nmap
-   Web enumeration: Gobuster, cURL
-   Web application: WordPress
-   Shell interaction: Netcat
-   Hash analysis: Hashcat / hash-cracking utilities
-   Privilege escalation: Linux SUID enumeration and Nmap

The target machine was accessed through its assigned lab IP address. All
testing activities were restricted to the authorized CTF environment.

## Reconnaissance

The assessment started with network reconnaissance to identify the
target's exposed services and understand its attack surface.

Nmap was used to scan the target and identify accessible ports.

The scan revealed web services running over HTTP and HTTPS, indicating
that the web application was the primary entry point for further
investigation.

Instead of immediately attempting exploitation, the focus was shifted
towards understanding the services and identifying possible weaknesses.

The web application was opened in a browser to inspect its initial
interface and understand what was running on the target.

**Key observations:**

-   A web server was accessible.
-   The website contained a custom interface inspired by the Mr. Robot
    series.
-   The web server became the primary target for further enumeration.

## Enumeration

After identifying the web services, directory enumeration was performed
using Gobuster.

The objective was to discover hidden directories, files, and potentially
sensitive information that was not directly accessible through the
homepage.

During enumeration, several interesting resources were discovered.

One particularly important finding was the `robots.txt` file.

Inspection of this file revealed references to a custom dictionary file
and a hidden key file.

The discovered dictionary appeared relevant to the authentication
mechanism and was retained for further investigation.

Another interesting discovery was the `/license` resource, which
contained an encoded string.

Using cURL and Base64 decoding techniques, the encoded content was
examined and identified as credential-related information.

These findings demonstrated how seemingly harmless web resources can
unintentionally expose sensitive information.

**Key observations:**

-   Hidden resources were discovered through directory enumeration.
-   `robots.txt` exposed useful information about files hosted on the
    server.
-   A custom dictionary was identified for potential password testing.
-   The `/license` resource contained Base64-encoded information.
-   WordPress was identified as the underlying content management
    system.

## Initial Access

The next stage involved investigating the WordPress authentication
mechanism.

Using the information collected during enumeration, the WordPress login
interface became the focus of the investigation.

The discovered information helped establish access to the WordPress
administrative interface.

After obtaining administrative access, the WordPress dashboard was
examined to identify functionality that could potentially be abused.

The WordPress Theme Editor became particularly important because it
allowed modification of PHP theme files.

This functionality was used to investigate an authenticated remote code
execution path.

A PHP reverse-shell approach was used to establish a connection back to
the attacking machine through a Netcat listener.

After triggering the modified theme functionality, a shell connection
was established.

The obtained shell operated under a low-privileged system account rather
than root.

This provided the initial foothold needed for local enumeration.

## Hash Cracking

After obtaining shell access, the investigation moved towards local
system enumeration.

The home directories and accessible files were examined to identify
potentially sensitive information.

During this process, a password hash associated with another local user
account was discovered.

The hash format was identified as MD5, and a password-cracking approach
was used to recover the corresponding password.

A wordlist-based cracking technique was applied to test possible
password candidates.

After successfully recovering the password, it became possible to switch
to the corresponding local user account.

This stage demonstrated the importance of understanding password-storage
mechanisms and the risks associated with weak hashing algorithms and
weak passwords.

The newly obtained user access also provided the opportunity to continue
searching for the next hidden key.

## Privilege Escalation

This was the most educational stage of the entire CTF for me.

Initially, I did not know about SUID-based privilege escalation or how
specially permissioned Linux binaries could potentially be abused to
obtain higher privileges.

After gaining access to the lower-privileged account, I started
investigating Linux permissions and looking for files with unusual or
potentially dangerous permissions.

During this investigation, I learned about the SUID (Set User ID)
permission.

SUID allows an executable to run with the effective privileges of its
file owner rather than the privileges of the user executing it.

While investigating SUID-enabled files, an Nmap binary with unusual
permissions was discovered.

Further investigation revealed that this configuration could be abused
because the installed Nmap version supported an interactive mode that
allowed shell command execution.

This created a privilege-escalation opportunity because the binary was
executing with elevated privileges.

I used this discovery to understand how a misconfigured SUID binary
could lead to root-level access.

**Important learning experience:**

I had not previously studied or practically performed SUID-based
privilege escalation. I learned the concept during this CTF with the
assistance of AI.

AI helped me understand the permission mechanism, identify relevant
commands, and write commands and scripts required during the
investigation.

However, the overall attack logic, the reasoning behind each stage, the
interpretation of findings, and the decisions about what to investigate
next were my own.

This was a valuable experience because it introduced me to a Linux
privilege-escalation technique that I had not encountered before.

## Lessons Learned

This CTF provided several important practical learning experiences:

1.  **Reconnaissance matters:** Understanding exposed services before
    attempting exploitation makes the assessment more structured.
2.  **Web enumeration can reveal sensitive information:** Files such as
    `robots.txt` and publicly accessible resources can expose
    information that helps an attacker understand the application.
3.  **WordPress security is important:** Administrative functionality,
    especially the ability to modify PHP files, can become dangerous
    when improperly secured.
4.  **Reverse shells provide an initial foothold:** Understanding
    listeners, network connectivity, and shell interaction is essential
    during exploitation.
5.  **Weak password storage creates security risks:** Weak passwords and
    outdated hashing algorithms make credential recovery easier.
6.  **Linux permissions deserve attention:** Understanding SUID, SGID,
    file ownership, and executable permissions is important for Linux
    security assessments.
7.  **Privilege escalation requires enumeration:** Obtaining a
    low-privileged shell is not the end of an assessment. The local
    environment must also be investigated.
8.  **AI can support practical learning:** AI helped me understand
    unfamiliar concepts and write commands and scripts, but validating
    the results and understanding the underlying logic remained
    essential.

## Defensive Perspective

The vulnerabilities demonstrated in this challenge highlight several
important security weaknesses and defensive opportunities.

### 1. Network Exposure

-   Disable unnecessary network services.
-   Restrict access to administrative interfaces.
-   Apply firewall rules based on actual service requirements.
-   Regularly audit exposed ports.

### 2. Web Application Security

-   Avoid exposing sensitive files through public web directories.
-   Review `robots.txt` and other publicly accessible resources for
    unintended information disclosure.
-   Keep WordPress, themes, and plugins updated.
-   Restrict access to the Theme Editor and disable file editing where
    appropriate.

### 3. Authentication Security

-   Enforce strong passwords.
-   Implement rate limiting and account lockout protections.
-   Use multi-factor authentication for administrative accounts.
-   Avoid exposing usernames through authentication error messages.

### 4. Password Storage

-   Avoid weak hashing algorithms such as plain MD5 for password
    storage.
-   Use modern password-hashing algorithms such as Argon2id or bcrypt.
-   Apply appropriate password salting and work factors.

### 5. Linux Privilege Management

-   Regularly audit SUID and SGID binaries.
-   Remove unnecessary SUID permissions.
-   Avoid granting elevated permissions to utilities that provide shell
    execution capabilities.
-   Monitor unexpected privilege changes and suspicious execution of
    system binaries.

### 6. Detection Opportunities

-   Monitor unusual WordPress theme modifications.
-   Detect unexpected outbound connections and reverse-shell-like
    network activity.
-   Monitor repeated authentication failures.
-   Audit execution of unusual SUID-enabled binaries.
-   Investigate unexpected root-shell creation and privilege
    transitions.

## What I Would Do Differently

If I attempted this CTF again, I would make several improvements:

1.  **More structured reconnaissance:** Perform a complete port and
    service enumeration before focusing on individual services.
2.  **Better enumeration documentation:** Maintain a clear record of
    discovered directories, files, services, and potentially useful
    information.
3.  **Understand tools before executing commands:** Spend more time
    understanding the options and purpose of each command rather than
    relying on commands without fully understanding them.
4.  **Improve Linux privilege-escalation knowledge:** Study SUID, SGID,
    Linux capabilities, cron jobs, sudo misconfigurations, and
    file-permission weaknesses before attempting similar machines.
5.  **Improve shell handling:** Learn more about reverse-shell
    stabilization, interactive terminals, and troubleshooting network
    connectivity.
6.  **Reduce dependency on AI:** Use AI as a learning assistant rather
    than a source of commands to copy. First attempt to understand the
    problem independently, then use AI to clarify unfamiliar concepts
    and verify possible approaches.
7.  **Document findings throughout the assessment:** Record the
    methodology, reasoning, mistakes, and lessons learned at every stage
    instead of preparing documentation only after completing the
    challenge.

Overall, this CTF helped me connect several individual cybersecurity
concepts into one practical penetration-testing workflow. The biggest
takeaway was not simply gaining access to the machine, but understanding
how reconnaissance, enumeration, exploitation, hash cracking, and
privilege escalation work together during a real-world security
assessment.
