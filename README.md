# IT Help Desk & Technical Support Portfolio

**Kudakwashe Pondani** | Dubai, United Arab Emirates | Available immediately

L1/L2 troubleshooting scenarios and support notes, drawn from hands-on technical support experience and lab work.

## 🛠️ Core IT Support Skills

- **Help desk and ticketing:** L1/L2 triage, plain-language user support, root-cause diagnosis and clear escalation notes.
- **Identity and access:** Active Directory basics (password resets, account lockouts), MFA prompts and VPN troubleshooting.
- **Endpoints and hardware:** Windows and Windows Server configuration, patching, software deployment, hardware diagnostics (RAM, CPU, PSU, HDD/SSD), printers and scanners.
- **Networking:** LAN/WAN, TCP/IP, DNS, DHCP, wired and Wi-Fi troubleshooting, CAT5/6 cabling, `ping`, `ipconfig`, `nslookup`, `tracert`.
- **Security awareness:** Microsoft Sentinel and Defender XDR basics, Windows Event Logs and endpoint hardening.

## 📂 Troubleshooting Scenarios

| Case | Category | Issue and resolution | Tools and commands |
|---|---|---|---|
| 01 | Identity and access | Traced repeated Active Directory lockouts to cached credentials on a second workstation. | ADUC, Event Viewer (4740, 4625), Credential Manager |
| 02 | Networking | Resolved an internal web app outage caused by a missing DNS A record and a stale client cache. | `ipconfig`, `ping`, `nslookup`, `Test-NetConnection` |
| 03 | Remote and Wi-Fi | Resolved Wi-Fi drops and VPN authentication errors for hybrid staff. | Network adapter reset, DNS flush, VPN client logs |
| 04 | Endpoint support | Triaged a slow workstation, checked disk and memory, and applied security patches. | Task Manager, Resource Monitor, `sfc /scannow`, DISM |

## 🧭 Common Ticket Runbooks

Step-by-step guides for everyday helpdesk requests.

### Password reset or account lockout
1. Verify the user’s identity using the company’s process.
2. In ADUC, check whether the account is locked, disabled or expired.
3. Unlock or reset, and require a new password at next sign-in.
4. If it locks again, check for saved old credentials on phones, mapped drives and Credential Manager.
5. Confirm the user can sign in, then record the cause.

### No internet or network
1. Ask who else is affected, and check the cable or Wi-Fi.
2. Run `ipconfig /all`. An address starting 169.254 points to a DHCP problem.
3. Ping the gateway, then a public IP address, then run `nslookup` to test DNS.
4. Fix at the failed step, or escalate with these results.

### Printer not printing
1. Check power, paper, toner and error messages.
2. Confirm the correct default printer and clear stuck jobs.
3. Restart the Print Spooler service.
4. Print a test page, and reinstall the driver if needed.

### Slow computer
1. Ask when it started and what changed.
2. Check CPU, memory and disk use in Task Manager.
3. Review startup apps, free disk space and pending updates.
4. Run `DISM /Online /Cleanup-Image /RestoreHealth`, then `sfc /scannow`.

## 🔐 Web Security Labs

- **[SQL injection](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data):** used Burp Suite to modify a product category filter request and display hidden products.
- **Server-side template injection (SSTI):** PortSwigger Web Security Academy practice on how unsafe user input in server templates can be exploited, and how to prevent it.

## 📜 Certifications

- CompTIA A+ (Core 1 and Core 2)
- CompTIA Network+
- CompTIA Security+
- CompTIA PenTest+
- Microsoft Certified: Security Operations Analyst Associate (SC-200)

## 📫 Contact

- Email: kudakwashepondani27@gmail.com
- Phone: +971 54 542 0453
- LinkedIn: Kudakwashe Pondani
