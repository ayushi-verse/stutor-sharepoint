# Setup guide: rebuild Stutor in your own Microsoft 365 tenant

You need a Microsoft 365 account with SharePoint Online, Power Apps and Power Automate.

## 1. Create the site
1. SharePoint start page → **+ Create site → Team site** → name it `Stutor`.
2. Settings → **Change the look** → apply a custom theme using the colours in [design-system.md](design-system.md).

## 2. Create the lists
For each CSV in [`sharepoint/lists`](../sharepoint/lists):
1. Site → **+ New → List → From CSV** → upload the file.
2. Check the column types against [data-model.md](data-model.md). Make `Status` a **Choice** column (Pending, Approved, Rejected) and `SlotTime` a **single line of text**.

## 3. Add the approval buttons
Paste [`status-column.json`](../sharepoint/column-formatting/status-column.json) into the Tutor List Status column (**Format this column → Advanced mode**).

## 4. Import the Power Apps
1. make.powerapps.com → **Apps → Import canvas app** → upload each package from [`power-apps`](../power-apps).
2. During import, connect each app to **your** site's lists.
3. Save and **Publish**.

## 5. Import the flow
1. make.powerautomate.com → **My flows → Import → Import package (legacy)** → upload the package from [`power-automate`](../power-automate).
2. Map the SharePoint and Outlook connections to your own account, then **Turn on**.

## 6. Embed the apps in pages
Edit each page → **+ → Power Apps** web part → paste the app's web link → set the width to full.

## 7. Test
Submit a tutor application, approve it in Tutor List, and check that the welcome email arrives and the tutor appears in Book a Session.
