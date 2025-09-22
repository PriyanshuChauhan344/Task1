# Nmap Scan Report

This document contains the results of an Nmap scan performed on the target **10.82.97.109**.

---

## 📌 Scan Details
- **Scan Date:** Mon Sep 22 18:20:22 2025  
- **Nmap Version:** 7.98  
- **Scan Type:** SYN Scan (`-sS`)  
- **Output File:** `scan_results.txt`  
- **Target:** 10.82.97.109  

---

## ⚡ Host Information
- **Host Status:** Up (0.00057s latency)  
- **Scanned Ports:** 1000 (default)  
- **Closed Ports:** 995  
- **Open Ports:** 5  

---

## 🔎 Open Ports & Services
| Port   | State | Service       |
|--------|-------|---------------|
| 135/tcp  | open  | msrpc         |
| 139/tcp  | open  | netbios-ssn   |
| 445/tcp  | open  | microsoft-ds  |
| 2869/tcp | open  | icslap        |
| 3306/tcp | open  | mysql         |

---

## 📝 Summary
- The host **10.82.97.109** is **online**.  
- Common Windows networking services (MSRPC, NetBIOS, SMB) are exposed.  
- **MySQL (3306)** is also open, which could be a potential entry point if misconfigured.  

---

## ⚠️ Security Recommendations
1. **Restrict access** to services like SMB (139, 445) to trusted IPs only.  
2. **Check MySQL (3306)** for strong authentication and disable remote access if unnecessary.  
3. **Regular patching** of Windows services (MSRPC, NetBIOS) to avoid known vulnerabilities.  
4. Consider running a **version scan (`-sV`)** and a **vulnerability scan (`--script vuln`)** for deeper insights.  

---

