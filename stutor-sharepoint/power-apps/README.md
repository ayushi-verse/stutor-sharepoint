# Power Apps source

The final source of Stutor's three canvas apps, one YAML file per screen, copied from Power Apps Studio (**Tree view → right-click screen → View code**).

> The app packages (`.msapp` / `.zip`) are not included. The Power Apps trial ended before they could be exported, and packages can carry tenant and connection details anyway. The screen YAML below is the full logic and layout of every screen.

| Folder | App | Screens |
| --- | --- | --- |
| `book-a-session/` | **Stutor Booking**: students pick a tutor, day and slot and send a request | `ScrBook` (booking form) → `scrSent` (confirmation) |
| `tutor-application/` | **Register yourself as Tutor**: four-step tutor application with optional evidence upload | `stuRegister` (application) → `scrRegSent` (confirmation) |
| `stutor-portal/` | **Stutor Portal**: role picker plus student and tutor dashboards | `scrSignUp` → `scrStudentHome` / `scrTutorHome` |

## Data sources

Add these SharePoint lists to each app (**Data → Add data → SharePoint**). See [`../docs/data-model.md`](../docs/data-model.md) for their columns.

| App | Lists |
| --- | --- |
| Stutor Booking | Tutor List, Availability, Bookings, Feedback |
| Tutor Application | Tutor List, Availability |
| Stutor Portal | Tutor List, Student List, Availability, Bookings, Feedback |

## Named formulas (App → Formulas)

The screens use shared colour and link names that are defined once on the **App** object. Set these up before pasting the screens. The colours match [`../docs/design-system.md`](../docs/design-system.md).

```
cPrimary = ColorValue("#0F4D57");   // deep teal: buttons, headings, hero band
cAccent  = ColorValue("#2A6E73");   // teal: hover / secondary
cTint    = ColorValue("#E3EEEC");   // pale teal: chips, selected states
cPage    = ColorValue("#F6F4EF");   // warm off-white page background
cInk     = ColorValue("#13262F");   // body text
cMuted   = ColorValue("#56676C");   // captions, labels
cLine    = ColorValue("#E2DED5");   // card borders
cTaken   = ColorValue("#F2F0EA");   // booked / disabled slots

urlBookSession = "<link to the Book a session page>";
urlBecomeTutor = "<link to the Become a tutor page>";
urlBookings    = "<site>/Lists/Bookings/AllItems.aspx";
urlTutorList   = "<site>/Lists/Tutor List";
```

Background images (`stutor-*-bg`) are media files uploaded to each app and are not included here.

## Rebuilding an app

1. Create a blank canvas app (tablet layout, 1200 × 1500 or similar) and add the data sources above.
2. Paste the named formulas into **App → Formulas** and upload the background images under **Media**.
3. For each screen, add a new blank screen, right-click it in Tree view → **Paste code**, and paste the matching `.pa.yaml` file.
4. Set the first screen as the start screen, then save and publish.
5. Embed the published app on the SharePoint page with the **Power Apps** web part.

## Notes

- Portal login is bypassed for the demo: the **Continue as Student / Tutor** buttons on `scrSignUp` sign you in as the current Microsoft 365 user.
- Uploading evidence (a transcript) on the tutor application is optional for now. Admins use it to decide whether to approve a tutor.
- Tutor status accepts both `Approved` and `Accepted` because the values changed during development.
- `scrRegSent → btnHome` still has the placeholder link `PASTE-YOUR-SITE-HOME-LINK-HERE`; replace it with your site's home page URL.
