Domain Name System

This repository contains a DNS (Domain Name System) Lab designed to help understand how DNS works in networking and cybersecurity.
The lab demonstrates how domain names are translated into IP addresses and explores common
DNS queries using command-line tools.

📌 Overview

The Domain Name System (DNS) is a fundamental component of the internet that converts human-readable domain names (like google.com)
into machine-readable IP addresses (like 142.250.183.14).

In this lab, we explore:

DNS resolution process
DNS record types
DNS enumeration techniques
Practical DNS queries using Linux tools

🎯 Objectives
Understand how DNS works
Learn different DNS record types
Perform DNS lookups using command-line tools
Analyze DNS responses

🛠️ Tools Used
Linux / Ubuntu
nslookup
dig
host
Wireshark (optional)
Nmap DNS scripts

🧠 DNS Record Types
Record Type	Description
A	Maps a domain name to an IPv4 address
AAAA	Maps a domain name to an IPv6 address
MX	Mail server responsible for email
NS	Name server for the domain
CNAME	Canonical name (alias for another domain)
TXT	Stores text information

Example:

dig google.com
🔍 DNS Lookup Commands
1️⃣ Using nslookup
nslookup google.com

Output shows the IP address associated with the domain.

2️⃣ Using dig
dig google.com

Displays detailed DNS query results including:

Query time
DNS server
Record types
TTL values
3️⃣ Using host
host google.com

Simple command used to find IP addresses for domains.

🔎 DNS Enumeration with Nmap

Nmap can also be used to enumerate DNS information.

nmap --script dns-brute example.com

This script attempts to discover subdomains of a target domain.

📸 Screenshots

Add screenshots of DNS queries here.

Example:

screenshots/dns-query.png
screenshots/dig-output.png
📂 Repository Structure
dns-lab/
│
├── screenshots/
│   ├── dns-query.png
│   └── dig-output.png
│
├── notes/
│   └── dns-notes.md
│
└── README.md
📚 Learning Outcomes

After completing this lab you will:

Understand DNS resolution
Identify DNS record types
Perform DNS enumeration
Use networking tools for DNS analysis

🔗 References
TryHackMe DNS Labs
DNS Documentation
Linux Networking Tools Guide
👨‍💻 Author     Saurabh 

Cybersecurity & Networking Enthusiast
