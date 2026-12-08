<p align="center">
  <img src="docs/images/banner.png" alt="IT Help Desk: tickets, machines and QR labels for a school IT office" width="100%" />
</p>

<p align="center">
  <img src="docs/images/badges/google-apps-script-4285f4-ed1934.svg" alt="Google Apps Script" />
  <img src="docs/images/badges/javascript-v8-f7df1e-ae288c.svg" alt="JavaScript V8" />
  <img src="docs/images/badges/google-sheets-34a853-4c2951.svg" alt="Google Sheets" />
  <img src="docs/images/badges/google-drive-1a73e8-6204b7.svg" alt="Google Drive" />
  <img src="docs/images/badges/google-chat-00ac47-666958.svg" alt="Google Chat" />
  <img src="docs/images/badges/ui-english-and-thai-0f1e35-958e20.svg" alt="UI: English and Thai" />
</p>

IT Help Desk is a mobile-first web app for running a school IT office from one place. Teachers scan a QR sticker on a machine or beside a classroom door to report a problem; the IT team works the queue, keeps a register of every machine with its full history, prints the QR labels, tracks spare parts and purchase requests, walks room checks and ticks its daily, monthly and school-break routines. Every closed job carries proof. It was built for a school's IT operations on Google Workspace, and this repository is a demo copy: the school name, people, rooms and records shown are fictional.

The source code is private. This repository presents the project: what it does, how it is built, and screenshots.

## Screenshots

<table>
  <tr>
    <td colspan="2"><img src="docs/images/todo.png" alt="To do: counts for today, filter chips and the open ticket queue with priority, status, owner and age" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/machine.png" alt="Machine card: QR code, open tickets, quick actions and the machine's history" /></td>
    <td width="50%"><img src="docs/images/ticket.png" alt="Ticket detail: status, reporter, room, linked machine and the status trail" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/checklists.png" alt="Daily checklist: items ticked by hand and automatic checks for the website, urgent tickets and the nightly backup" /></td>
    <td width="50%"><img src="docs/images/purchase.png" alt="Purchase request cart: item catalogue by category, quantities and a cart bar" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/labels.png" alt="QR sticker printing on A4 sticker sheets with offset and scale calibration" /></td>
    <td width="50%" align="center"><img src="docs/images/teacher-report.png" alt="Teacher on a phone after scanning a machine's QR code: one-tap symptoms and Send" width="300" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Screenshots use invented demo data.</sub></td>
  </tr>
</table>

## Features

| Area | What it does |
|---|---|
| QR reporting | A QR sticker on each machine and room door opens a short form on the teacher's phone: one-tap symptoms, "can you still teach with it?", optional photo. A second report on the same machine joins the open ticket instead of opening a new one; teachers are limited to five reports an hour |
| Teacher view | Teachers see the machine's condition and their own reports with status, and answer IT's questions on their ticket. Serial numbers, hostnames, IP and MAC addresses, prices and vendors are never sent to them |
| To do | Reported today, closed in the last 7 days, closed without proof and machines without a QR sticker; the open queue with filters for mine, not taken, teacher answered and over 3 days |
| Tickets | Take, release, assign, wait for parts or for the reporter, reopen. Closing needs a real solution (a listed fix or at least 10 characters), the time spent, a linked machine or room, and an after photo or screenshot; account cases can close on the reporter's confirmation instead |
| Machine register | Codes such as `IT-PRN-0001` with a running number per type that is never reused; duplicate serial numbers are refused; old tags, hostnames and serial numbers still find the machine |
| Machine history | Move, assign, internal repair, send to a shop and back, maintenance, check, lend and return, damage and retire. Each entry type has its own rules, for example a shop repair needs the shop name and a photo, and getting it back needs a photo and the cost |
| QR labels | Print queue and A4 sticker sheets in six layouts for machines and rooms, with a calibration page, start position and offset and scale settings; machines are marked as labelled after printing |
| Stock | Receive, issue and count spare parts and ink. Issuing must name the ticket or machine it is for; levels show enough, low and out |
| Purchasing | A shop-style cart from the item catalogue (pictures fetched from product pages) creates the purchase request documents from Google Docs templates and a log row; each request is followed from ordered to received (delivery note photo) to every machine registered and labelled |
| Room checks | Monthly or end-of-term rounds over the room list; a problem found in a room opens a ticket automatically |
| Checklists | Daily, monthly and school-break routines with done, problem or skipped (with a reason), photos as evidence, automatic checks for the school website, urgent tickets left open and last night's backup, and a yearly view of what was done, skipped or missed |
| Reports | A one-page A4 monthly report of work and results, without names or system details |
| Nightly job | Flags duplicate ticket and machine numbers and closed tickets without proof, and saves a dated copy of the spreadsheet, keeping the newest 30 |
| Admin | First-time setup inside the web page, import of starting data from Drive, export of the register in the school's central layout, and retiring old spreadsheet tabs (renamed, locked and hidden, never deleted, and restorable) |
| Notifications | New reports go to a Google Chat space, with e-mail as the fallback; a failed notice never blocks the work |

## Highlights

- **One server door with role checks.** The pages call a single API function. Every call checks the signed-in Google account against three roles (admin, IT, staff), and functions the browser must not reach are kept private to the server.
- **Safe on a live spreadsheet.** The app reads and writes columns by header name, never by position, and only ever appends new columns at the end. Other tools that read the existing tabs by position kept working while the new system was added on top.
- **No duplicate numbers.** Ticket, machine, evidence and log numbers are issued under a script lock, so two people saving at the same moment never get the same number.
- **Proof built into the workflow.** The rules for closing a ticket or recording a repair are enforced on the server, not just in the form. Photos are shrunk in the browser to about 1600 px before upload and stored in dated Drive folders, one row per file.
- **Audit trail and privacy guards.** Every write is logged with who, what, before and after. Text that looks like a password is refused in notes, solutions and other free-text fields, and the monthly report carries no names or e-mail addresses.
- **Tested without Google.** An automated self-check runs the real server code against in-memory stand-ins for Sheets, Drive, Docs, locks and triggers, and covers 33 scenarios (roles, numbering, evidence rules, stock, purchasing, rounds, checklists, export and page script syntax). It runs before every deployment. The same stand-ins power a local browser preview, which is how these screenshots were made.
- **Built for phones and for everyone.** Mobile-first layout that switches to a table view on desktops, English and Thai in one switch, 44 px touch targets, a skip link, labelled controls and live status messages.

## Tech stack

- **Platform:** Google Apps Script (V8 runtime) web app, on a Google Workspace domain
- **Data:** Google Sheets as the database, Google Drive for photos, backups and exports, Google Docs templates for purchase requests
- **Front end:** HTML templates with plain JavaScript and CSS, no framework; an embedded QR code library for labels
- **Integrations:** Google Chat incoming webhook and Apps Script mail for notices; time-driven trigger for the nightly job
- **Testing:** Node.js self-check with in-memory fakes of the Apps Script services

## Architecture

```mermaid
flowchart LR
    T["Teacher phone<br/>scans QR"] --> W["Web app pages<br/>To do, tickets, machines,<br/>stock, purchasing, checklists"]
    I["IT team<br/>phone or desktop"] --> W
    W -->|google.script.run| API["Single API door<br/>role check per call"]
    API --> MOD["Modules<br/>tickets, assets, stock and rounds,<br/>purchasing, routines, admin"]
    MOD --> DATA["Data layer<br/>columns by header name,<br/>locked numbering, audit log"]
    DATA --> SHEET[("Google Sheet<br/>IT log")]
    MOD --> DRIVE[("Google Drive<br/>evidence, backups, exports")]
    MOD --> DOCS["Google Docs<br/>purchase request templates"]
    MOD --> CHAT["Google Chat / e-mail<br/>notices"]
    TRIG["Nightly trigger"] --> MOD
```

The server side is split by responsibility: an entry module (page routing, roles and the API table), a data layer (sheet access, numbering, audit), and one module each for tickets, the machine register and history, evidence files, notifications and the nightly job, stock and room rounds, purchasing, routine checklists and admin tools. The browser side has one shared helper script plus one script per area, and separate print pages for QR labels and the monthly report.

## Rollout

The project started as a design for a single intake flow for the IT office: one place for every request, a QR code per room so a ticket always says where the problem is, and status updates so nobody has to chase. That first design was based on Google Forms and was not deployed; its ideas carried into this web app, which added the machine register, QR labels and proof rules.

The app was rolled out in phases (machine register and labels, then tickets with proof, then stock, purchasing and room checks, then retiring the old tabs). It was built and tested against a copy of the IT log spreadsheet first, and moving to the live sheet is a settings change in the admin page with no redeployment. The web app keeps one fixed deployment that is updated in place, so QR labels that are already printed keep working.

## Notes

Demo copy: the school name, people, e-mail addresses, rooms, machines and tickets in the screenshots are invented.

## Author

Built by **Waramet Densaimat** ([@MIDBEER](https://github.com/MIDBEER)).
