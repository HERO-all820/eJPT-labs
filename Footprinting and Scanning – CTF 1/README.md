# INE eJPT – Assessment Methodologies

## Footprinting and Scanning – CTF 1

**Author:** hero  
**Platform:** INE  
**Certification Path:** eJPT  
**Category:** Assessment Methodologies  
**Module:** Footprinting and Scanning  
**Lab:** CTF 1  
**Difficulty:** Practical Lab

---

## Table of Contents

1. Overview
2. Flag 1 – HTTP Header Enumeration
3. Flag 2 – Robots.txt Enumeration
4. Flag 3 – Anonymous FTP Access
5. Flag 4 – MySQL Database Enumeration
6. Tools Used
7. Key Takeaways

---

## 1. Overview

The objective of this lab was to perform footprinting and scanning against a target machine to identify exposed services, gather information from different network protocols, and discover sensitive information through service enumeration.

During this assessment, I used Nmap to identify open ports and running services, inspected HTTP response headers, enumerated the robots.txt file, investigated anonymous FTP access, and explored an exposed MySQL database.

The assessment consisted of four challenges, each providing a hint that guided the enumeration process.

**Target:**

`target.ine.local`

---

## 2. Flag 1 – HTTP Header Enumeration

**Hint:**

"The server proudly announces its identity in every response. Look closely: you might find something unusual."

### Methodology

This hint suggested that the web server might reveal interesting information through its HTTP response headers.

Before investigating the web application, I performed an initial Nmap scan to identify open ports and running services.

```bash
nmap -sCV target.ine.local
```

The scan revealed the following open ports:

- 21 – FTP
- 22 – SSH
- 143 – IMAP
- 3306 – MySQL

After identifying the available services, I inspected the HTTP response headers using cURL.

```bash
curl -I http://target.ine.local
```

The response headers revealed the first flag in clear text.

<img width="491" height="206" alt="flag1" src="https://github.com/user-attachments/assets/61d75de9-3b15-40ef-8f4c-ad80fb64cd3e" />

**FLAG 1 – CAPTURED**

---

## 3. Flag 2 – Robots.txt Enumeration

**Hint:**

"The gatekeeper's instructions often reveal what should remain unseen. Don't forget to read between the lines."

### Methodology

This hint pointed toward the robots.txt file.

The robots.txt file provides crawling instructions to search engine bots and may contain references to directories or resources that administrators do not want indexed.

I accessed the robots.txt file through the browser:

```text
http://target.ine.local/robots.txt
```

The file revealed an interesting directory:

```text
/secret-info/
```

I investigated the discovered directory:

```text
http://target.ine.local/secret-info/
```

The directory listing revealed another interesting resource:

```text
flag.txt
```

I accessed the file directly:

```text
http://target.ine.local/secret-info/flag.txt
```

The response revealed the second flag.

<img width="942" height="405" alt="flag2" src="https://github.com/user-attachments/assets/4d23175a-cdd7-4960-b9a7-0bddb89e98dd" />

**FLAG 2 – CAPTURED**

---

## 4. Flag 3 – Anonymous FTP Access

**Hint:**

"Anonymous access sometimes leads to forgotten treasures. Connect and explore the directory; you might stumble upon something valuable."

### Methodology

During the initial Nmap scan, I identified FTP running on port 21.

This hint suggested investigating whether the FTP service allowed anonymous authentication.

I connected to the FTP server:

```bash
ftp target.ine.local
```

When prompted for credentials, I used:

```text
Username: anonymous
Password: anonymous
```

Authentication was successful.

I listed the available files:

```ftp
ls
```

The FTP directory contained two interesting files:

```text
creds.txt
flag.txt
```

I downloaded the available files using:

```ftp
mget *
```

After downloading the files, I inspected the flag locally:

```bash
cat flag.txt
```

The file revealed the third flag.

<img width="604" height="161" alt="flag3" src="https://github.com/user-attachments/assets/09f6d8c3-b0fc-4faa-80df-776b7a937575" />

**FLAG 3 – CAPTURED**

---

## 5. Flag 4 – MySQL Database Enumeration

**Hint:**

"A well-named database can be quite revealing. Peek at the configuration to discover the hidden treasure."

### Methodology

This hint suggested investigating the credentials discovered through FTP and using them to access the exposed database service.

From the previous step, I had downloaded the `creds.txt` file.

I inspected its contents:

```bash
cat creds.txt
```

The file revealed database login information.

Since the initial Nmap scan had already identified MySQL running on port 3306, I used the discovered credentials to connect to the database server.

```bash
mysql -u db_admin -p -h target.ine.local
```

I entered the discovered password when prompted:

```text
password@123
```

Authentication was successful, and I gained access to the MySQL server.

I listed the available databases:

```sql
SHOW DATABASES;
```

The database enumeration revealed the location of the fourth flag.
<img width="564" height="665" alt="flag4" src="https://github.com/user-attachments/assets/f3188c95-904e-4026-a801-065129754835" />

**FLAG 4 – CAPTURED**

---

## 6. Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Port scanning and service/version detection |
| cURL | Inspecting HTTP response headers |
| Web Browser | Investigating robots.txt and exposed web resources |
| FTP Client | Testing anonymous FTP access and downloading files |
| MySQL Client | Connecting to and enumerating the database server |
| Linux CLI | Local file inspection and enumeration |

---

## 7. Key Takeaways

This lab demonstrated several important footprinting and scanning techniques used during penetration testing assessments.

- **Service and Version Detection:** Using Nmap to identify open ports and discover running network services.
- **HTTP Header Enumeration:** Inspecting HTTP response headers to identify server information and potentially exposed data.
- **Robots.txt Enumeration:** Discovering hidden directories and resources through website crawling instructions.
- **Anonymous FTP Access:** Identifying misconfigured FTP services that allow unauthenticated access to exposed files.
- **Credential Discovery:** Extracting database credentials from files exposed through FTP.
- **MySQL Enumeration:** Using discovered credentials to access and enumerate an exposed database server.

These techniques demonstrate how footprinting and scanning can uncover valuable information, exposed services, weak access controls, and sensitive resources before moving toward exploitation.

---

## Assessment Results

| Metric | Result |
|---|---|
| Total Flags | 4 |
| Captured Flags | 4 |
| Completion Status | Completed |
| Assessment Category | Footprinting and Scanning |

**4 / 4 FLAGS CAPTURED – LAB COMPLETED**

**Author: hero**
