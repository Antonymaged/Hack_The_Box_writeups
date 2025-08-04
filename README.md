# 🛡️ Hack The Box Writeups

This repository contains personal walkthroughs and reports for Hack The Box (HTB) challenges, specifically focused on web exploitation and real-world vulnerability chaining.

---

## 📄 Included Writeups

### 🔍 Pentest Notes – HTB Challenge Report

A detailed PDF report documenting the full exploitation chain of the **Pentest Notes** challenge from HTB, including:

- ✅ SQL Injection via the `/api/note` endpoint
- 💣 Exploitation of H2 in-memory database features (`CREATE ALIAS`)
- 🧨 Remote Code Execution using Java-based `Runtime.getRuntime().exec()`
- 🪪 Exfiltration of sensitive system data via `EXE_CMD()`
- 🛡️ Recommendations for remediation and secure coding practices

> The report is written in a professional format suitable for penetration testing deliverables.

---

## 📁 Repository Structure

```
Hack_The_Box_writeups/
├── Pentest Notes.pdf      # Professional HTB exploitation report
└── README.md              # This file
```

---

## ✍️ Author

Maintained by **Antony Maged**  
For educational purposes and offensive security learning only.