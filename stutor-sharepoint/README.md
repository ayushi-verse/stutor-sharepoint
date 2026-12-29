<div align="center">

# Stutor

### Peer Tutoring & Skills Exchange Hub, built on SharePoint Online

*Learn Together. Grow Together.*

![SharePoint](https://img.shields.io/badge/SharePoint_Online-0F4D57?style=for-the-badge&logo=microsoftsharepoint&logoColor=white)
![Power Apps](https://img.shields.io/badge/Power_Apps-2A6E73?style=for-the-badge&logo=powerapps&logoColor=white)
![Power Automate](https://img.shields.io/badge/Power_Automate-13262F?style=for-the-badge&logo=powerautomate&logoColor=white)
![Low-code](https://img.shields.io/badge/Low--code-Power_Fx_·_JSON-56676C?style=for-the-badge)

![Stutor home page](screenshots/01-home.png)

</div>

---

## About

**Stutor** connects University of Greenwich students with peer tutors who have already passed the same modules. Students find an approved tutor, book a free 60-minute slot and rate the session afterwards. Strong students apply to tutor, and an admin approves them in one click, which triggers an automatic email.

It runs entirely on **Microsoft 365**: no extra servers, no separate passwords. Everyone signs in with their university account.

> Built as the COMP1612 *Web and Intranet Content Management* group project (2026–27) by a six-person Scrum team.

## Key features

| | Feature | How it works |
| --- | --- | --- |
| 📅 | **Book a Session** | Canvas app shows only approved tutors and free weekly slots, so **double booking is impossible by design**. Requests are saved as *Pending*. |
| 🎓 | **Register yourself as Tutor** | Validated 4-step form: university email check, subject and level chips, weekly slots, bio, and optional proof of academic background. |
| ✅ | **One-click approval** | JSON column formatting puts **Accept / Reject** buttons and coloured status pills directly in the SharePoint list. No admin app needed. |
| ✉️ | **Automatic decision emails** | Power Automate sends a welcome or rejection email the moment the status changes, and records it so nobody is emailed twice. |
| 🧭 | **Role-based Stutor Portal** | One entry point that recognises the signed-in user and opens the **student** or **tutor** dashboard, or a Get started screen for new users. |
| 📊 | **Dashboards** | Students see upcoming sessions, cancel bookings and rate tutors. Tutors confirm or decline requests, manage slots and read feedback. |
| 🗓️ | **Calendar view** | Bookings shown by date in a SharePoint calendar view. |

## Architecture

```mermaid
flowchart LR
    subgraph UI["Presentation · SharePoint pages"]
        H[Home] --- B[Book a Session]
        H --- T[Tutor Registration]
        H --- P[Log In / Portal]
    end
    subgraph APPS["Interaction · Power Apps"]
        A1[Book a Session app]
        A2[Tutor Application app]
        A3[Stutor Portal]
    end
    subgraph DATA["Data · SharePoint lists"]
        L1[(Tutor List)]
        L2[(Availability)]
        L3[(Bookings)]
        L4[(Feedback)]
        L5[(Student List)]
    end
    F{{Power Automate<br/>Email Notification}}
    B --> A1
    T --> A2
    P --> A3
    A1 <--> L2 & L3
    A2 --> L1 & L2
    A3 <--> L1 & L3 & L4 & L5
    L1 -- status changed --> F
    F -- welcome / rejection --> E[✉️ Applicant]
```

Pages present content and host the apps, the apps handle all data entry, the lists store everything (linked by university email), and Power Automate reacts to changes. More detail: [data model](docs/data-model.md) · [approval and email flow](docs/approval-and-email-flow.md).

## Screenshots

| Get started (log in) | Book a Session | Request sent |
| :---: | :---: | :---: |
| ![Get started](screenshots/02-get-started.png) | ![Book a Session](screenshots/03-book-a-session.png) | ![Request sent](screenshots/04-request-sent.png) |
| **Tutor application** | **Tutor dashboard** | **Welcome email** |
| ![Tutor application](screenshots/05-tutor-application.png) | ![Tutor dashboard](screenshots/06-tutor-dashboard.png) | ![Welcome email](screenshots/09-welcome-email.png) |

<details>
<summary><b>More screenshots</b></summary>

**Student dashboard**
![Student dashboard](screenshots/07-student-dashboard.png)

**Bookings calendar view**
![Bookings calendar](screenshots/08-bookings-calendar.png)

**Rejection email**
![Rejection email](screenshots/10-rejection-email.png)

</details>

## Tech stack

| Layer | Technology | Used for |
| --- | --- | --- |
| Site | **SharePoint Online** (modern team site) | Pages, navigation, web parts, lists, calendar view |
| Apps | **Power Apps** (canvas) + **Power Fx** | Booking, tutor application, role-based portal |
| Automation | **Power Automate** (automated cloud flow) | Decision emails with a trigger condition to prevent loops |
| Admin UX | **SharePoint JSON column formatting** | Status pills and one-click Accept / Reject |
| Identity | **Microsoft Entra ID** (university sign-in) | No separate accounts or passwords |

## Design system

A single deep-teal palette, a serif-and-sans type pairing and shared components (pill buttons, cards, status pills, step bars) are used across pages, apps and emails. Every text colour passes **WCAG 2.2 AA** contrast.

| Deep teal | Teal | Pale teal | Off-white | Ink | Muted |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `#0F4D57` | `#2A6E73` | `#E3EEEC` | `#F6F4EF` | `#13262F` | `#56676C` |

Full details: [docs/design-system.md](docs/design-system.md)

## Repository structure

```
stutor-sharepoint/
├── README.md
├── docs/
│   ├── setup-guide.md              # rebuild Stutor in your own tenant
│   ├── data-model.md               # the five lists and their columns
│   ├── approval-and-email-flow.md  # JSON approval + Power Automate flow
│   └── design-system.md            # palette, type, components
├── power-apps/                     # canvas app source: one .pa.yaml per screen
├── power-automate/                 # exported flow package (.zip)
├── sharepoint/
│   ├── column-formatting/
│   │   └── status-column.json      # Accept / Reject buttons + status pills
│   └── lists/                      # sample data (placeholder emails only)
└── screenshots/
```

## Getting started

1. Create a SharePoint team site and the five lists from the CSVs in [`sharepoint/lists`](sharepoint/lists).
2. Apply [`status-column.json`](sharepoint/column-formatting/status-column.json) to the Tutor List **Status** column.
3. Rebuild the apps from the screen YAML in [`power-apps`](power-apps) (steps in its README) and the flow from [`power-automate`](power-automate), then connect them to your lists.
4. Embed each app on its page with the **Power Apps** web part.

Step-by-step instructions: **[docs/setup-guide.md](docs/setup-guide.md)**

## Challenges and what I learned

| Challenge | Fix |
| --- | --- |
| Renamed columns kept their old internal name (Status is `Choice`) | Used the internal name in JSON formatting and the flow |
| Excel import turned slot times into dates | Recreated `SlotTime` as a text column |
| Galleries were unstable to build and resize | Replaced them with fixed buttons reading from collections |
| Email flow never ran, then never matched | Rebuilt with a Switch, aligned "Approved" across apps and flow, added a trigger condition |
| "See my bookings" link with a URL filter would not render | Pointed it to a dedicated Calendar view |
| The site's pages were deleted after completion | Restored the home page, recreated the pages and re-embedded the apps |

## Roadmap

- [ ] Restrict approval to an admin group with item-level permissions
- [ ] Responsive layout for phones
- [ ] Booking confirmation emails with automatic Teams meeting links
- [ ] Reminders 24 hours before each session
- [ ] Move bookings to Dataverse for scale

## Team

| Member | Role |
| --- | --- |
| Saleha Munir Malik | Product Owner |
| Quang Minh Nguyen | Scrum Master |
| **Ayushi Kumari** | **SharePoint Specialist**: site, lists, Power Apps, approval flow |
| Ayush Chandane | UX/UI Designer |
| Thin Yadanar Su | Test Engineer |
| Vannapha Phommathansy | QA Manager |

---

<div align="center">

Made with 💚 at the **University of Greenwich** · COMP1612 coursework, 2026–27

*This repository is shared for portfolio purposes. Sample data uses placeholder names and emails.*

</div>
