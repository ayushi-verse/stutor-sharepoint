# Data model

Stutor stores all of its data in five SharePoint lists. The lists are linked by **university email** (text columns) rather than lookup columns, because lookup columns cannot be delegated from Power Apps to SharePoint.

| List | One row per | Key columns |
| --- | --- | --- |
| **Tutor List** | Tutor application | Name, Email, Course, YearOfStudy, Subjects (multi-choice), Levels, Modes, Bio, Status (Pending / Approved / Rejected), LastEmailed |
| **Availability** | Weekly slot | TutorEmail, Day, SlotTime |
| **Bookings** | Session request | Topic, TutorEmail, TutorName, StudentEmail, StudentName, SessionDate, SlotTime, Subject, Notes, Mode, Status (Pending / Confirmed / Declined / Cancelled), TeamsLink |
| **Feedback** | Rating | SessionTopic, TutorEmail, Rating (1–5), Comment |
| **Student List** | Registered student | Name, Email, Course, YearOfStudy |

Sample data for each list is in [`sharepoint/lists`](../sharepoint/lists). All emails in the samples are placeholders.

## Notes and gotchas

- **Internal names:** renaming a SharePoint column keeps its original internal name. The Status column in Tutor List is internally called `Choice`, and that name is what JSON formatting and Power Automate use.
- **Text, not date, for slot times:** `SlotTime` is a single line of text. An Excel import once turned it into a date (`01/01/1900`).
- **No spaces in column names:** names such as `YearOfStudy` avoid quoting problems in Power Fx formulas.
- **Delegation:** non-delegable queries in Power Apps only process the first 500–2,000 rows, which is fine at prototype scale.
