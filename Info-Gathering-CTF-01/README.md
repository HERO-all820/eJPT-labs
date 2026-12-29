# INE eJPT – Assessment Methodologies
## Information Gathering – CTF 1

**Author:** hero  
**Platform:** INE  
**Certification Path:** eJPT  
**Category:** Assessment Methodologies  
**Module:** Information Gathering  
**Lab:** CTF 1  
**Difficulty:** Practical Lab

---

## Table of Contents

1. [Overview](#1-overview)
2. [Flag 1 – Robots.txt Enumeration](#2-flag-1--robotstxt-enumeration)
3. [Flag 2 – Service and Version Detection](#3-flag-2--service-and-version-detection)
4. [Flag 3 – Directory Enumeration](#4-flag-3--directory-enumeration)
5. [Flag 4 – Backup File Discovery](#5-flag-4--backup-file-discovery)
6. [Flag 5 – Website Mirroring](#6-flag-5--website-mirroring)
7. [Tools Used](#7-tools-used)
8. [Key Takeaways](#8-key-takeaways)

---

## 1. Overview

The objective of this lab was to perform information gathering against a target web server and identify sensitive information exposed through different web technologies and misconfigurations.

During this assessment, I used several enumeration techniques to discover hidden files, identify the running web application and its version, locate exposed backup files, and mirror the website to inspect its contents locally.

The assessment consisted of five challenges, each providing a hint that guided the enumeration process.

**Target:**

```text
target.ine.local
```

---

## 2. Flag 1 – Robots.txt Enumeration

**Hint:**

"This tells search engines what to and what not to avoid."

### Methodology

This hint pointed toward the `robots.txt` file.

The `robots.txt` file is used by websites to provide crawling instructions to search engine bots. It can contain references to directories or files that administrators do not want search engines to crawl.

However, these restrictions do not prevent users from accessing the referenced resources.

I investigated the target website and checked its robots.txt file.

```bash
curl http://target.ine.local/robots.txt
```

The response revealed the first flag.

<img width="1227" height="668" alt="flag1" src="https://github.com/user-attachments/assets/59d92089-329b-42f9-82b3-a86ba51e56e6" />

<badge color="success">FLAG 1 – CAPTURED</badge>

---

## 3. Flag 2 – Service and Version Detection

**Hint:**

"What website is running on the target, and what is its version?"

### Methodology

This hint suggested that the required information could be obtained through service and version detection.

I used Nmap to identify the running services and retrieve their version information.

```bash
nmap -sC -sV target.ine.local
```

The scan identified the web service and revealed information about the website and its running version.

The version information provided the second flag.

<img width="1258" height="374" alt="flag2" src="https://github.com/user-attachments/assets/d5f34afd-c583-4259-a828-0d8778676529" />

<badge color="success">FLAG 2 – CAPTURED</badge>

---

## 4. Flag 3 – Directory Enumeration

**Hint:**

"Directory browsing might reveal where files are stored."

### Methodology

This hint suggested that interesting information might be exposed through accessible directories.

I used Dirsearch to enumerate directories and files on the target web server.

```bash
dirsearch -u http://target.ine.local
```

During enumeration, I discovered an interesting directory:

```text
/wp-content/uploads/
```

This directory is commonly used by WordPress to store uploaded media and other files.

I accessed the discovered directory directly:

```text
http://target.ine.local/wp-content/uploads/
```

The directory listing revealed a file named:

```text
flag.txt
```

I accessed the file and retrieved the third flag.

<img width="1218" height="662" alt="flag3" src="https://github.com/user-attachments/assets/603b39e6-0e67-471e-b2d9-ca7bf713a5d6" />

<badge color="success">FLAG 3 – CAPTURED</badge>

---

## 5. Flag 4 – Backup File Discovery

**Hint:**

"An overlooked backup file in the webroot can be problematic if it reveals sensitive configuration details."

### Methodology

This hint directed my attention toward potentially exposed backup files in the web root.

Backup files are often overlooked by administrators and may expose sensitive information, including database credentials, configuration settings, and other application details.

During directory enumeration, I discovered an interesting backup file:

```text
wp-config.bak
```

This was particularly interesting because WordPress configuration files commonly contain sensitive application and database configuration information.

I investigated the exposed backup file to retrieve the fourth flag.

<img width="1214" height="530" alt="fal4" src="https://github.com/user-attachments/assets/a59f557e-ed10-4df1-a215-2c683495b0f4" />

<badge color="success">FLAG 4 – CAPTURED</badge>

---

## 6. Flag 5 – Website Mirroring

**Hint:**

"Certain files may reveal something interesting when mirrored."

### Methodology

This hint suggested that I should download a local copy of the website for further inspection.

Website mirroring allows an assessor to retrieve website resources and inspect downloaded files locally.

For this task, I used **HTTrack**, a website copying and mirroring tool.

I started by mirroring the target website:

```bash
httrack http://target.ine.local -O result.ine
```

After the download completed, I navigated to the generated directory:

```bash
cd result.ine
cd target.ine.local
```

I listed the downloaded files:

```bash
ls -la
```

During local inspection, I discovered an interesting PHP file:

```text
xmlrpcdb.php
```

I inspected its contents:

```bash
cat xmlrpcdb.php
```

The file revealed the fifth flag, completing the assessment.

<img width="1213" height="600" alt="flag" src="https://github.com/user-attachments/assets/8e838209-6e5f-4b71-af69-bd198a843bca" />

<badge color="success">FLAG 5 – CAPTURED</badge>

---

## 7. Tools Used

| Tool | Purpose |
|---|---|
| cURL | Retrieving web resources and inspecting robots.txt |
| Nmap | Service and version detection |
| Dirsearch | Directory and file enumeration |
| HTTrack | Website mirroring |
| Linux CLI | Local file inspection and enumeration |

---

## 8. Key Takeaways

This lab demonstrated several important information-gathering techniques used during web application assessments.

- **Robots.txt Enumeration:** Identifying potentially interesting paths through crawling instructions.
- **Service and Version Detection:** Using Nmap to identify running services and application versions.
- **Directory Enumeration:** Discovering hidden directories and exposed files using Dirsearch.
- **Backup File Discovery:** Identifying potentially sensitive backup files exposed in the web root.
- **Website Mirroring:** Using HTTrack to download website resources for offline inspection.
- **Local File Inspection:** Reviewing downloaded PHP files to identify exposed information.

These techniques demonstrate how information gathering can reveal sensitive resources and potential security weaknesses before attempting exploitation.

---

## Assessment Results

<escape>| Metric | Result |
|---|---|
| Total Flags | 5 |
| Captured Flags | 5 |
| Completion Status | Completed |
| Assessment Category | Information Gathering |</escape>

<badge color="success" size="lg">5 / 5 FLAGS CAPTURED – LAB COMPLETED</badge>

**Author: hero**
