# Splunk Enterprise SIEM — Home Lab

A hands-on home lab using **Splunk Enterprise 10.9** as a SIEM to collect, search, and analyze Windows Event Logs on a Windows 11 host — including a controlled failed-logon test to verify end-to-end detection of Event ID 4625.

## Objective

Build a working local SIEM from scratch: install Splunk Enterprise, ingest Windows logs, write SPL searches to hunt for failed logons, and read a real security event field by field the way a SOC analyst would during triage.

## Tools Used

- Splunk Enterprise 10.9
- SPL (Search Processing Language)
- Windows Event Logs (Application, Security, System)
- Windows 11

## What I Did

### 1. Installed Splunk Enterprise
Installed Splunk Enterprise 10.9 on Windows 11 and signed in to the local Splunk Web interface.

![Step 1 - Splunk Enterprise installed and running](screenshots/01-splunk-installed-home-labeled.jpg)

### 2. Configured Windows Event Log ingestion
Used **Settings → Add Data → Monitor → Local Event Logs** and selected exactly three sources — **Application, Security, and System** — to stay within the free-tier daily indexing limit.

![Step 2 - Selecting Windows Event Logs (Application, Security, System)](screenshots/02-select-event-logs-labeled.jpg)

Reviewed the input settings (host and default index) before submitting.

![Step 3 - Reviewing input settings (host and index)](screenshots/03-review-settings-labeled.jpg)

The input was created successfully.

![Step 4 - Event log input created successfully](screenshots/04-input-created-success-labeled.jpg)

### 3. Verified log flow
A first search against `index=main` returned **56,326 events**, confirming the Windows logs were flowing into Splunk, including **34,273 Security log events**.

![First search - 56,326 events indexed](screenshots/05-first-search-56326-events.jpg)

### 4. Controlled failed-logon detection test
To prove the pipeline could catch a real security event, I locked the machine and deliberately entered a wrong password, then searched:

```
index=main source="WinEventLog:Security" EventCode=4625
```

Splunk returned the two resulting **Event ID 4625 (failed logon)** events with the correct timestamps — the full chain worked: failed logon → Windows Security log → Splunk detection.

![Failed logons detected - Event ID 4625](screenshots/06-failed-logons-4625.jpg)

### 5. Field-by-field analysis of a 4625 event
Expanded one 4625 event and read it line by line, including:

- **Logon Type 2** — an interactive logon at the keyboard/sign-in screen
- **Status 0xC000006D** — the logon failed
- **Sub Status 0xC0000380** — the logon process errored during the lock-screen attempt
- **Source Network Address 127.0.0.1** — the attempt came from the same machine, not from the network
- **Logon Process: User32** and **Authentication Package: Negotiate**

## SPL Searches Practiced

```
index=main source="WinEventLog:Security" EventCode=4624
index=main source="WinEventLog:Security" (EventCode=4624 OR EventCode=4625)
index=main source="WinEventLog:Security" | stats count by EventCode | sort - count
index=main source="WinEventLog:Security" EventCode=4625 | stats count by Account_Name
index=main source="WinEventLog:Security" EventCode=4625 | table _time, Account_Name, Logon_Type, Status, Sub_Status
index=main source="WinEventLog:Security" EventCode=4625 | timechart count
```

## Key Event IDs Studied

| Event ID | Meaning |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 / 4647 | Logoff |
| 4672 | Special (admin) privileges assigned at logon |
| 4740 | Account locked out |
| 4720 | User account created |
| 1102 | Audit log cleared (high severity) |

## Skills Demonstrated

- SIEM installation and data ingestion (Windows Event Logs)
- SPL search writing — filtering, `stats`, `table`, and `timechart`
- Log analysis and alert triage fundamentals
- Failed-logon detection and brute-force pattern awareness
- Windows authentication event analysis (logon types, status/sub-status codes)

## Next Steps

- Save the 4625 search as a scheduled alert for repeated failed logons
- Build a small monitoring dashboard (logons over time, top event codes)

## Author

**Sibiri Yakubu** — SOC Analyst candidate
Portfolio: [cee4gh.github.io](https://cee4gh.github.io) · LinkedIn: [linkedin.com/in/sibiri-yakubu-485b6b27](https://www.linkedin.com/in/sibiri-yakubu-485b6b27)
