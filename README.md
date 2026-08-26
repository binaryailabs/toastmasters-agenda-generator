# 🎙️ Toastmasters Agenda Generator

> Build a polished, time-accurate Toastmasters meeting agenda in minutes—no spreadsheet formulas, manual time calculations, or design work required.

The **Toastmasters Agenda Generator** is a single-page browser utility that turns meeting details, role-player names, speeches, evaluations, and custom activities into a professional live agenda. As you type, the agenda preview and every start time update automatically.

---

## ✨ Why you’ll love it

- ⚡ **Instant live preview** — every edit appears immediately.
- 🕒 **Automatic scheduling** — each activity starts when the previous one ends.
- 🚨 **Overtime warning** — know instantly when the agenda exceeds the target end time.
- 🎤 **0–5 prepared speeches** — add the exact number needed for the meeting.
- 🧩 **Flexible custom activities** — place networking, education sessions, breaks, games, or special roles exactly where they belong.
- 📋 **One-click text copy** — ideal for WhatsApp, email, or meeting-group announcements.
- 🖨️ **Print-ready output** — print the agenda or save it as a polished PDF.
- 👥 **Optional officer directory** — include the Executive Committee, with or without contact details.
- 📱 **Responsive design** — works on desktop, tablet, and mobile browsers.
- 📦 **No installation or build process** — the utility is one HTML file.

---

## 🚀 Quick start — your first agenda in 3 minutes

### 1. Open the utility

1. Locate `index(1).html` on your computer.
2. Double-click it, or right-click and choose **Open with** → Chrome, Edge, Firefox, or Safari.
3. Keep internet access enabled while opening the file. The page loads its styling and font from online content-delivery services.

> **Tip:** For a cleaner filename, you may rename `index(1).html` to `toastmasters-agenda-generator.html`. The utility will continue to work normally.

### 2. Replace the sample information

The utility opens with demonstration content such as sample member names, District 41, Division A, and the theme “The Power of Laughter.” Replace every sample value that does not apply to your meeting.

Start with these essentials:

1. Club name and meeting date
2. Start time and target end time
3. Meeting theme and Word of the Day
4. Leadership roles and functionaries
5. Speakers, speech titles, and evaluators

### 3. Watch the live agenda

The panel on the right is the final agenda preview. There is no **Generate** or **Save** button—changes appear as soon as you type.

Check the estimated end time at the top. If an **Overtime Warning** appears, shorten one or more activity durations until the warning disappears.

### 4. Share it

- Select **📋 Copy Text** for a WhatsApp- and email-friendly version.
- Select **🖨️ Print / PDF** for the formatted agenda. In the browser print window, choose **Save as PDF** to create a PDF file.

That’s it—your agenda is ready. 🎉

---

## 🧭 How the screen works

On a wide screen, the page has two panels:

| Panel | Purpose |
|---|---|
| **Left: Configuration Form** | Enter meeting information, people, durations, speeches, custom sessions, and officer details. |
| **Right: Live Preview** | Review the branded agenda, calculated start times, estimated end time, and optional officer directory. |

On smaller screens, the panels stack vertically. Fill the form first, then scroll down to review the preview.

The top bar contains the two output actions: **Copy Text** and **Print / PDF**.

---

## 📝 Complete field-by-field guide

## 1. Meeting Details

| Field | What to enter | Example |
|---|---|---|
| **Club Name** | Official club name | Goregaon Speakers Community |
| **Date** | Date of the meeting | 29 August 2026 |
| **District** | District number only | 226 |
| **Division** | Division letter/name | A |
| **Area** | Area number or code | A1 |
| **Start Time** | Scheduled call-to-order time | 6:30 PM |
| **Target End** | Latest planned finish time | 8:30 PM |
| **Meeting Theme** | Theme chosen by the Toastmaster of the Day | Small Steps, Big Change |

District, Division, and Area appear together above the club name. Blank values are omitted cleanly.

### Start Time vs. Target End

- **Start Time** is the base time from which the complete agenda is calculated.
- **Target End** is the deadline used for overtime checking.
- **Est. End** is calculated automatically from every included duration.

Changing the start time shifts the entire agenda. Changing the target end time does not alter activities; it only changes the point at which the overtime warning appears.

---

## 2. Educational Elements

| Field | Use | Behaviour |
|---|---|---|
| **Word of the Day** | Enter the Grammarian’s chosen word. | Shown in the educational block and Grammarian introduction. If blank, the preview displays `TBA`. |
| **Idiom of the Day** | Add an optional idiom. | Its preview section disappears when blank. |
| **Challenge** | Add an optional participation challenge. | Its preview section disappears when blank. |

Keep these short so the printed agenda remains easy to scan.

Examples:

- Word: **Resilient**
- Idiom: **Go the extra mile**
- Challenge: **Use the Word of the Day twice**

---

## 3. Leadership Roles & Time

Enter the member assigned to each role and the minutes allocated to that role’s agenda segment.

| Role | Duration field(s) | What the time covers |
|---|---|---|
| **Sergeant at Arms** | One duration | Call to order and welcome |
| **President** | Open + Close | Opening remarks/guest introductions; later guest feedback, awards, and announcements |
| **Toastmaster** | Intro | Theme introduction and meeting-flow briefing |
| **Table Topics Master** | Session | Entire impromptu-speaking session |
| **General Evaluator** | Intro + Report | Evaluation-session introduction and final overall report |

The displayed default durations are useful starting points, but they are not locked. Adjust them to match your club format.

> **Timing tip:** Allocate the Table Topics duration for the *whole session*, not per participant.

---

## 4. Functionaries

Each functionary has separate time for the role introduction and report.

| Functionary | Intro | Report(s) |
|---|---|---|
| **Timer** | Explains timing rules and signals | Total time for all Timer reports in the meeting |
| **Ah-Counter** | Explains filler-word tracking | Presents the Ah-Counter report |
| **Grammarian** | Explains the role and Word of the Day | Presents language observations and Word-of-the-Day usage |

Enter the **total** Timer reporting allowance in the Reports field. The utility creates one Timer’s Report row using that duration.

---

## 5. Prepared Speeches

Use the dropdown to select **0, 1, 2, 3, 4, or 5 speeches**. A card appears for every selected slot.

For each slot, enter:

- Speaker name
- Speech duration in minutes
- Speech title or Pathways project
- Evaluator name
- Evaluation duration in minutes

Example:

| Item | Value |
|---|---|
| Speaker | Aisha Mehta |
| Speech duration | 7 minutes |
| Title / Pathway | “The Courage to Begin” — Presentation Mastery |
| Evaluator | Kabir Shah |
| Evaluation duration | 3 minutes |

The utility automatically adds:

- A **1-minute Prepared Speeches Session** header
- A **1-minute written-evaluation interval after each speech**
- The speech evaluations later in the General Evaluation section

These automatic minutes count toward the estimated end time.

> **Important:** Changing the number of speeches regenerates the speech cards. If you reduce or change the count after entering details, recheck all visible speech information.

---

## 6. Custom Activities

Custom activities let the agenda match your club’s personality and special meeting format.

Select **+ Add Custom**, then enter:

1. **Activity Name** — for example, Joke Master, Education Session, Networking Break, Induction Ceremony, Quiz, or Special Announcement.
2. **Min** — total activity duration.
3. **Role Player** — member or guest leading it.
4. **Insert Position** — where the activity should appear.

Available positions:

| Position | Where it appears |
|---|---|
| **After Opening** | After the President’s opening remarks |
| **Before Speeches** | After role introductions and before prepared speeches |
| **After Speeches** | After the prepared-speech block and before Table Topics |
| **Before Evals** | After Table Topics and before General Evaluation |
| **Before Closing** | After evaluation reports and before control returns to the President |

The utility starts with a sample **Joke Master** activity. Edit it for your meeting or select **×** on its card to remove it.

If several custom activities use the same position, they appear in the order in which they are shown/added.

---

## 7. Club Officers (Optional)

Enable **Show Officers on Agenda** to display the Executive Committee below the agenda table.

Supported roles:

- President
- Vice President Education
- Vice President Membership
- Vice President Public Relations
- Secretary
- Treasurer
- Sergeant at Arms

Enable **Include Contacts** to show the entered phone numbers or email addresses. A role with no officer name is omitted from the final officer grid.

> **Privacy reminder:** Include personal phone numbers or email addresses only when the agenda’s audience should receive them. For agendas shared publicly, leave **Include Contacts** off or use official club contact details.

---

## ⏱️ How automatic timing works

The generator begins at the selected Start Time and adds every visible agenda item sequentially.

For example:

| Activity | Duration | Calculated start |
|---|---:|---|
| Call to Order | 2 min | 6:30 PM |
| Opening Remarks | 3 min | 6:32 PM |
| Toastmaster Introduction | 4 min | 6:35 PM |

The estimated end is the time immediately after the final **Meeting Adjourned** row.

In addition to the durations you enter, the utility automatically reserves:

- 1 minute for the Prepared Speeches Session header, when speeches exist
- 1 minute for written evaluations after each prepared speech
- 1 minute to return control to the President
- 1 minute to adjourn the meeting

Activities with a duration of `0` or less are omitted from the agenda. Use this carefully: setting a segment to zero removes the entire row, not merely its time allocation.

### Overtime warning

When **Est. End** is later than **Target End**:

- A red Overtime Warning appears above the preview.
- The estimated end time changes to red.
- Both the calculated and target end times are shown.

To fix an overrun, reduce one or more durations, remove an unnecessary custom activity, reduce the number of speeches, or set a later target end time if the official meeting slot allows it.

Meetings that cross midnight are supported by the time comparison.

---

## 📋 Copying the agenda as text

Select **Copy Text** in the top bar. The button briefly changes to **Copied!**

The copied version contains:

- Club name
- Date
- Start and estimated end times
- Meeting theme
- Word of the Day, when provided
- Agenda rows with time, minutes, activity, and role player

Paste it into WhatsApp, email, a document, or a notes app using `Ctrl + V` on Windows/Linux or `Command + V` on macOS.

The copied output is intentionally plain text. The styled header, Idiom, Challenge, and Executive Committee block are best shared through **Print / PDF**.

---

## 🖨️ Printing or saving as PDF

1. Finish the agenda and clear any overtime warning.
2. Select **Print / PDF**.
3. Choose your printer, or select **Save as PDF** / **Microsoft Print to PDF**.
4. Review the preview.
5. Use portrait orientation first; switch to landscape only if your browser compresses a particularly long agenda.
6. Enable **Background graphics** if your browser offers the option and you want the full Toastmasters-inspired colours.
7. Save or print.

The editing panel, buttons, help note, and overtime warning do not appear in printed output. The agenda table and footer are formatted specifically for printing.

> **Best practice:** Always review the browser’s print preview before distributing the PDF, especially for long agendas or agendas with the officer directory enabled.

---

## 💡 A smooth weekly workflow

For the Vice President Education, Toastmaster of the Day, or agenda coordinator:

1. Collect role-player and speaker confirmations.
2. Open the generator and immediately replace all demo content.
3. Enter fixed meeting details and target end time.
4. Add leadership roles and functionaries.
5. Select the correct speech count and enter speech/evaluation details.
6. Add special activities and place them in the correct section.
7. Tune durations until the overtime warning disappears.
8. Verify spelling, titles, role assignments, and contact privacy.
9. Copy the text version to the internal group for confirmation.
10. Export the approved version as PDF and circulate it.

### Final 30-second checklist

- [ ] All sample names and sample club details replaced
- [ ] Meeting date, start time, and target end correct
- [ ] Word of the Day confirmed with the Grammarian
- [ ] Every speaker paired with the correct evaluator
- [ ] Speech and evaluation timings match the projects
- [ ] Custom sample activity edited or removed
- [ ] No `TBA`, `Name / Role`, or placeholder text remains unintentionally
- [ ] Estimated end time fits the meeting slot
- [ ] Officer contacts safe to share with the intended audience
- [ ] PDF print preview checked

---

## 🛠️ Troubleshooting

### The page looks plain or unformatted

The utility loads Tailwind CSS and the Inter font from the internet. Confirm that you are online, refresh the page, and check whether your organisation’s network or browser extension blocks CDN resources.

### My changes disappeared

The current utility does not save form data between sessions. Refreshing, closing, or reopening the page restores the demonstration content. Export or copy the final agenda before leaving the page.

### The copied text did not reach my clipboard

Clipboard behaviour can vary for locally opened HTML pages. Keep the page active, allow clipboard access if the browser asks, and try **Copy Text** again. If needed, print to PDF and copy from the PDF.

### The agenda ends later than expected

Remember that the estimate includes all role introductions, reports, custom activities, evaluations, written-evaluation intervals, return of control, and adjournment. Review each minute field, including the automatic timing rules described above.

### A row has disappeared

Any activity whose duration is zero, blank, invalid, or negative may be omitted. Enter a positive whole number of minutes.

### Optional Idiom or Challenge is missing

This is expected when its field is blank. Enter a value and the section will reappear automatically.

### Officer fields cannot be edited

Turn on **Show Officers on Agenda** first. This unlocks the officer-entry section.

### Officer contacts do not appear

Confirm all three conditions: **Show Officers on Agenda** is enabled, **Include Contacts** is enabled, and the relevant officer has both a name and contact value.

### The PDF colours are missing

In the browser print dialog, enable **Background graphics** or **Print backgrounds**. The exact label varies by browser.

### The layout is split awkwardly across pages

Try reducing print scale slightly, using standard margins, shortening long activity names, or disabling the officer directory. Check the print preview after every adjustment.

---

## 🔐 Data and privacy

The utility runs as an HTML page in your browser and does not include a form-submission or server-storage feature. However, its visual libraries are loaded from external CDNs, and the form is not a secure record-management system.

- Avoid entering sensitive personal information.
- Use official club contact details for publicly distributed agendas.
- Do not assume that entered content will be saved or recoverable.
- Close the page after exporting when using a shared computer.

---

## 🌐 Browser and device notes

For the smoothest experience, use a current version of Google Chrome, Microsoft Edge, Mozilla Firefox, or Safari.

- **Desktop/laptop:** Best for editing and PDF export.
- **Tablet:** Comfortable for editing and previewing.
- **Mobile:** Supported, with the form and preview stacked vertically; long agendas require more scrolling.

No Node.js, Python, database, account, or command-line setup is required.

---

## 📌 Current limitations

- Form content is not automatically saved.
- There is no import/export format for editing a previous agenda.
- Durations use whole minutes rather than seconds.
- Only 0–5 prepared-speech slots are available through the selector.
- The standard agenda sequence is fixed, apart from the five custom-activity insertion positions.
- The copied plain-text version is more compact than the printed agenda and does not include every decorative/optional block.
- The utility does not validate whether names, contacts, or Pathways information are factually correct.

---

## 🎯 One-line operating rule

**Fill on the left → verify on the right → clear the overtime warning → copy or export.**

Have a powerful, well-paced meeting! 🎙️✨
