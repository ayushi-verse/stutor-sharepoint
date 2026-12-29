# Tutor approval and email flow

When a student applies to tutor, a row is created in **Tutor List** with `Status = Pending`. The admin approves or rejects it in one click, and Power Automate emails the applicant.

```mermaid
sequenceDiagram
    participant S as Student
    participant A as Tutor Application app
    participant L as Tutor List
    participant Ad as Admin
    participant F as Power Automate
    S->>A: Submits application
    A->>L: Patch row (Status = Pending)
    Ad->>L: Clicks Accept / Reject (JSON setValue)
    L-->>F: Item modified
    F->>F: Switch on Status
    F->>S: Welcome or rejection email
    F->>L: Update LastEmailed = Status
```

## 1. One-click approval (JSON column formatting)

The Status column uses [`status-column.json`](../sharepoint/column-formatting/status-column.json):

- coloured pills: amber **Pending**, green **Approved**, red **Rejected**
- **Accept** and **Reject** buttons that only appear on Pending rows
- buttons use `customRowAction` → `setValue`, so the admin never opens a form

To apply it: Tutor List → click the **Status** column → **Column settings → Format this column → Advanced mode** → paste the JSON → **Save**.

## 2. Notification flow (Power Automate)

**Stutor – Email Notification** (automated cloud flow)

| Step | Action | Settings |
| --- | --- | --- |
| Trigger | SharePoint: *When an item is created or modified* | Site: Stutor · List: Tutor List |
| 1 | **Switch** | On: `Status Value` |
| 1a | Case `Approved` → *Send an email (V2)* | To: `Email` · welcome message |
| 1b | Case `Approved` → *Update item* | `LastEmailed` = `Status Value` |
| 2a | Case `Rejected` → *Send an email (V2)* | To: `Email` · polite rejection |
| 2b | Case `Rejected` → *Update item* | `LastEmailed` = `Status Value` |
| Default | none | Pending rows do nothing |

**Trigger condition** (Settings → Trigger conditions), so the flow skips Pending rows and does not loop after its own update:

```
@and(not(equals(triggerOutputs()?['body/Choice/Value'],'Pending')),not(equals(triggerOutputs()?['body/Choice/Value'],triggerOutputs()?['body/LastEmailed/Value'])))
```

## Lessons learned

- The first version never ran: its Condition read the wrong field, and the Update item step wrote the status into the **Email** column. Rebuilding it with a **Switch** fixed both.
- The Accept button saved **"Approved"** while the flow and apps checked for **"Accepted"**, so no case matched. Keep one status vocabulary everywhere.
- Without a trigger condition, the flow's own *Update item* re-triggers it in a loop.
