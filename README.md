## Our team website

Website URL: https://solutions-journalism-network.github.io/sil-team/

The database is a Google Sheet with two tabs: People and Contracts. This allows us to add zero, one, or multiple contracts per person.

Admin can edit the data using the website OR edit the spreadsheet directly. If adding a new people or contract record, use the website so it will auto-generate the ID numbers.

## Day to day use

- **Add a contractor or a contract:** use **+ Add contractor** / **+ Add contract** on the site, or type into the Sheet. On *Contracts*, pick the person in the *Name* column (it's a dropdown). IDs fill in by themselves: don't edit them.
- **Edits made by hand in the Sheet** show up on the site right away. If you use File > Import or a script to change lots of rows, run Contractors > Refresh the website's data.
- **Two people editing at once:** if someone saves a person or contract that another person changed in the meantime, the site refuses the second save, shows the latest version, and asks them to try again. Nothing is overwritten silently. If two saves collide at the same moment, the site says it's busy: try again in a moment.
- **Check data** (Contractors menu): lists contracts with no matching person, people listed twice, people with no role or country, end dates before start dates, and so on.
- **Deleting a person** also deletes their contracts. Undo with File > Version history in the Sheet.
- **Change the password:** Script Properties. Do this when someone with the password leaves the team. No redeploy needed.
- **After editing Code.gs:** Deploy > Manage deployments > pencil icon > Version: New version > Deploy. The URL stays the same.
- **Columns:** you can reorder columns and add your own on either tab. The script finds columns by their headings, so don't rename these: Person ID, Name, Role, City/State, Country, Language, Bio, CV link, Email, Phone, Notes (People) and Contract ID, Name, Projects, Start date, End date, Payment terms, Notes, Person ID (Contracts). It only ever writes to those columns, so your own columns and formulas are left alone.
- **Lists in a cell** (roles, languages, projects) are separated with semicolons or commas. The site writes them as `Interviewer; Editor`.
- **Dates** are real dates formatted `yyyy-mm-dd`. The site writes them the same way.
- The role, country, language and project lists on the site (filters and quick-pick buttons) come from what's already in the Sheet, so keep spellings consistent (for example "United States", not "USA").

## Good to know
- **No CSV export.** The site has no download or export button, so there's no one-click way to put the list on a personal computer. People who can see the list can still copy text from the screen, so the password and who you give it to are the real protection.
- After 10 wrong passwords, everyone is locked out for 10 minutes.
- The "Ends in N days" flag appears for people on contract within 60 days of their contract's end date (`ENDING_SOON_DAYS` in `index.html`). If someone has several active contracts, it uses the last one to end.
- The site is hidden from search engines (`noindex`), but the password is what protects the data.

## How status works

Each person's status (the row colour on the site) is worked out from their contracts, so it never goes stale:

| Colour | Status | When |
|---|---|---|
| Teal | **On contract** | they have a contract that is active today (no end date counts as ongoing), or one that starts in the future (the row and the contract card show an amber "Upcoming" note) |
| Grey | **Past** | they have contracts, and all of them have ended |
| White | **No contract** | they have no contracts yet |

For a renewal, add a *new* contract row with the new dates. The old one stays as history, and shows as Ended.

## Missing bio

An interviewer is a person whose *Role* includes "Interviewer". An interviewer with an empty *Bio* shows a red **No interviewer bio** tag on the row. The **No interviewer bio** button above the list shows only those people. People with other roles never get this tag.

# Setup and maintenance

**Parts**
- **Google Sheet**: the database. It has two tabs.
  - *People*: one row per person (name, role, city/state, country, language, bio, CV link, email, phone, notes).
  - *Contracts*: one row per contract, linked to a person by **Name** (projects, start date, end date, payment terms, notes).
- **Code.gs** (Apps Script, lives inside the Sheet): checks the password and reads/writes the Sheet.
- **index.html**: the website. It only ever talks to Code.gs.

> **Keep the data private.** Only `index.html` goes in the GitHub repo (the repo is public).
> `Contractors.xlsx` and `preview.html` contain real names and pay terms. Never upload them to GitHub or a website.

## One-time setup (about 30 minutes)

1. **Make it a Google Sheet.** Upload `Contractors.xlsx` to Google Drive, open it, and choose File > Save as Google Sheets. Ideally the Sheet is owned by your colleague or a shared account, not just one person.
2. **Add the script.** In the Sheet: Extensions > Apps Script. Delete the sample code, paste in `Code.gs`, save. Choose the `setup` function in the toolbar and click Run. Approve the permissions (it may say "unverified app": Advanced > Go to project). Setup:
   - gives every person and contract a short ID (like `p3f9a1c2`) in the *Person ID* and *Contract ID* columns,
   - adds a *Person ID* column at the right end of *Contracts* (it keeps each contract linked to its person even if someone is renamed: you can hide that column),
   - adds a dropdown of people's names to the *Name* column on *Contracts*.

   Nothing else in your Sheet is changed. After this, the Sheet has a **Contractors** menu (reload the page to see it).
3. **Run the data check.** Contractors menu > Check data. It lists anything to fix.
4. **Set the password.** Apps Script > Project Settings (gear icon) > Script Properties > Add:
   - `PASSWORD` = the team password (required). Everyone who has it can view, add, edit and delete.
5. **Deploy.** Deploy > New deployment > type **Web app**. Execute as: **Me**. Who has access: **Anyone**. Deploy, then copy the URL ending in `/exec`.
6. **Connect the page.** In `index.html`, near the top of the script, replace `PASTE_WEB_APP_URL_HERE` with that URL. This is the only line to edit.
7. **Publish on GitHub.** Create the repo. Upload `index.html` only. Settings > Pages > deploy from the `main` branch, root folder. The site will work at the `github.io` address GitHub shows you, so you can test everything there before touching the subdomain.
8. **Point the subdomain, if desired.**