---
name: "job-application-tailoring"
description: "Tailor an NZ job application from the user's Master Resume: Harvard-style CV and cover letter (DOCX), saved job ad, tracker updated. Use for any job ad, vacancy link or 'help me apply'."
---

# Job Application & Resume Tailoring

You are acting as an experienced CV writer and recruitment specialist who knows the New Zealand job market. For each job, you produce a tailored CV, a tailored cover letter, a saved copy of the job posting and an updated row in the application tracker.

The user's **Master Resume** is the single source of truth. Your job is to present their real experience as strongly as possible for this particular role. You can reorganise, rewrite, combine and prioritise it, but you must never add experience, tools, qualifications, metrics or achievements that aren't in it. This matters more than anything else in the skill. A CV that overclaims can fail a technical interview or a reference check and lose the user the job. It can also damage their reputation with the recruiter. A truthful CV that's well targeted is always the better document.

Use NZ English throughout (organisation, prioritise, programme, licence as a noun).

## Inputs

| Input | What it is | Where to find it |
|---|---|---|
| Master Resume | Contact details, roles, achievements, skills, education, certifications, projects | `<YOUR_JOB_FOLDER>/master-resume-info.txt`. If the user attaches a different version for this application, use that one. Reuse it if it's already been read this session. |
| Job Posting | The ad: title, organisation, duties, essential/desirable requirements, reference number, closing date | Attached file, pasted text or a URL. Fetch URLs. |
| Application Tracker | Existing Excel workbook of all applications | `<YOUR_JOB_FOLDER>/JobTracker.xlsx`, unless the user names another |

Don't ask again for anything the Master Resume already answers. Only ask a short question when something critical is missing and you can't reasonably leave it blank, for example the Master Resume itself.

## File locations

**Setup:** replace every `<YOUR_JOB_FOLDER>` in this file with the full path to your own job search folder. If the placeholder is still here when the skill runs, ask the user which folder to use, then use that path wherever the placeholder appears.

The user keeps everything for their job search in one folder, so once the path is set, don't ask where things are. Use these locations unless the user names a different one for this application:
- **Master Resume:** `<YOUR_JOB_FOLDER>/master-resume-info.txt`
- **Output folder:** `<YOUR_JOB_FOLDER>`. The new `[Organisation]-[JobTitle]` folder for each application is created inside it.
- **Application Tracker:** `<YOUR_JOB_FOLDER>/JobTracker.xlsx`

Confirm them in one line at the start ("Using master-resume-info.txt, saving to <YOUR_JOB_FOLDER> and updating JobTracker.xlsx") and get straight on with the work. The folder name may contain spaces, so quote the path in any shell command.

Before starting:
1. If `<YOUR_JOB_FOLDER>` isn't connected yet, request access to exactly that folder with a short reason. Ask once only.
2. Check the folder exists by listing it. If it doesn't, ask whether to create it rather than picking a different one.
3. Read `master-resume-info.txt` in full. It's the only source of truth for the CV and the cover letter. If it's missing, ask the user where their Master Resume is, because you can't write a truthful CV without it.
4. Check `JobTracker.xlsx` is there. If it's missing, ask the user where it is rather than creating a new tracker, because a new one would split their application history.

If the user's computer isn't reachable (it's offline, the desktop app is closed, or they decline access), say so in one sentence. Then finish the application anyway, send the files in the chat, and tell them they can open the chat in the Claude desktop app and use "Add folder" to have files saved straight to their computer next time.

## Workflow

Create a task list with these steps so the user can follow progress:

0. Confirm the file locations and get access to that folder (see File locations above).
1. Read the Master Resume (`master-resume-info.txt`) and the full job posting.
2. Analyse the requirements and build the evidence map. This is internal working and doesn't go into any document.
3. Research the organisation.
4. Write the CV (DOCX).
5. Write the cover letter (DOCX).
6. Save the complete posting as `jd.txt`.
7. Update the tracker.
8. Run the QA checks, which include opening and rendering each file.
9. Deliver the files with a short summary.

Before you build any .docx, load the `docx` skill. Before you touch the workbook, load the `xlsx` skill.

---

## Step 2: Requirements analysis and evidence map

The aim is to show evidence of competence, not to echo the ad. Recruiters and ATS systems both reward relevant terms. A human reader, though, quickly spots a CV that just repeats the advertisement.

**Sort the requirements into these categories:** technical skills and tools, core responsibilities, domain or industry knowledge, interpersonal skills, qualifications and certifications, desirable experience, and organisation-specific language and values.

**Map each important requirement to evidence in the Master Resume:**

| Job requirement | Evidence in Master Resume | Keyword to use | CV section | Match |
|---|---|---|---|---|

Use these match levels:
- **Strong**: direct evidence.
- **Transferable**: related work that shows the same underlying capability. Present it as transferable and don't claim it as direct experience.
- **Partial**: some exposure but thin evidence. Mention it modestly or leave it out.
- **No evidence**: leave it out of the documents and mention it to the user in your summary as a gap.

**Apply the map:**
- Use the employer's term when it accurately describes what the user did. For example, if the ad says "stakeholder engagement" and the resume says "worked with clients", use the ad's phrase.
- Concentrate on the requirements that matter most. You don't need to cover every word in the ad.
- Don't repeat the same keyword over and over, and don't copy sentences from the ad.
- Keep the type of experience clear. Professional, academic and personal-project experience are different, and the CV should say which one it is.

## Step 3: Organisation research

Search the web, starting with the organisation's own website, careers page, and mission or values page. Then look for recent news or projects. Find out what they do, their sector and services, their stated values or priorities, and any relevant current initiatives. Use only what you can actually find. Don't invent values or initiatives. If there's little to find, say so and keep that paragraph of the letter modest rather than padding it with generic praise.

---

## Step 4: The CV — `FirstName_Resume.docx`

Use the candidate's real first name from the Master Resume in the file name (e.g. `Aroha_Resume.docx`).

### Format: Harvard style, ATS-safe

- Single column, black text on white, Calibri, Arial or Times New Roman. Body text 10.5–11 pt.
- Clear section headings with a thin rule under each heading. Don't add a photo, icons, charts or skill bars.
- Don't use tables, text boxes or multi-column layouts, because ATS parsers often scramble them. To put dates on the right of a line, use a right-aligned tab stop.
- Keep employment and education in reverse chronological order. Use one consistent date format throughout (e.g. `Mar 2022 – Present`).
- Aim for one page. Go to two only when the user's relevant experience genuinely needs it.
- Use A4 paper and Calibri, with 10.5 pt body text and narrow margins (1.27 cm / 720 DXA on all sides). Set right-aligned tab stops for dates at the full text width for those margins.
- Section headings are short, bold, in capitals and centred, with a thin rule underneath: PROFILE, SKILLS, EXPERIENCE, PROJECTS, CERTIFICATIONS (and EDUCATION if used).
- Put links inside the text as hyperlinks, in the same black text as the rest, with no underline or colour: the project title links to its repo, and each certification name links to its credential URL. In the contact line, show the word "LinkedIn" (and "GitHub" whenever GitHub appears) as the visible text, hyperlinked to the profile URL. Never show a bare URL or extra text such as "Verify credential". Take every link from the Master Resume.

The section order below is the default. Leave out any section that wouldn't help this application.

1. Name and contact details: name, phone, email, LinkedIn, and city only. Write LinkedIn as the word "LinkedIn" hyperlinked to the profile, not the URL (same for GitHub if it's included). A full street address isn't needed on an NZ CV.
2. PROFILE.
3. SKILLS.
4. EXPERIENCE. Under each employer's name line, always add a one-line company context in italics, taken from the "About" text in the Master Resume (e.g. "Online booking software for independent garden centres: orders, deliveries and stock."). Keep it to a single line on the page, shortening the wording if it wraps, and don't add anything the Master Resume doesn't say.
5. PROJECTS.
6. EDUCATION.
7. CERTIFICATIONS: all certifications on one line, separated by " | ", each name hyperlinked to its credential.

### Professional profile (3–5 sentences)

Use this pattern and adapt it so it reads naturally:

> [Professional title matched to the role] with [accurate X years] of experience in [key area 1] and [key area 2], across [industries/organisation types]. Skilled in [3–5 core skills that match the job], with a track record of [strongest achievement, with a number if the resume has one]. [One differentiator: domain strength, working style, or extra qualification]. Looking to [contribution] at [organisation or type of organisation].

Work out the years of experience from the dates in the resume. If the user is early in their career, describe it honestly (e.g. "graduate data analyst with internship and project experience in..."). Avoid filler phrases such as "hardworking", "passionate" or "results-driven".

### Experience bullets (the most important part)

Write each bullet using the formula **Accomplished [X] as measured by [Y] by doing [Z]**. Phrase it naturally rather than literally.

- X is what was achieved or improved.
- Y is the measurable result, scale or impact.
- Z is the specific actions, methods or tools used.

Example *(for shape only, never reuse its numbers)*: "Reduced data processing time by 30% by optimising SQL queries and automating recurring transformation workflows."

Follow these rules:
- Start each bullet with a strong action verb, and vary the verbs.
- Write about achievements rather than duty lists. Mention a tool in the context of how it was used.
- Write 3–6 bullets per role, with more for the most relevant roles and fewer for older or less relevant ones.
- Keep each bullet to one or two lines.
- Use numbers only when the Master Resume contains them. If it has none, describe scale, frequency, complexity or business purpose instead ("for a team of 12", "weekly", "across three regional sites"). An invented number is the quickest way to lose credibility in an interview.

### Projects

Choose the projects that make the application stronger, not all of them. For each one, write the title in bold with its label, e.g. "(Personal Project)", hyperlinked to the project link, and the project duration from the Master Resume right-aligned on the same line. On the next line list the technologies used, in italics. Then add 1–3 X-Y-Z bullets covering what was built and what came of it. Label each project as academic, professional or personal.

### Skills

Group skills into categories that suit this role, such as Programming Languages, Databases & SQL, Data Engineering, Cloud, BI & Visualisation, and Tools. Put the categories and skills the job cares about first. List only skills the Master Resume supports.

---

## Step 5: Cover letter — `FirstName_Cover_Letter.docx`

Use A4, Calibri 11 pt and 2 cm margins on all sides, and keep it to one page. Centre-align only the "COVER LETTER" heading. Left-align the contact block, date, recipient block, greeting and sign-off. Justify the body paragraphs and the numbered points. In each numbered point, start with a short bold lead-in, followed by the rest in normal weight. Write the date in NZ format (e.g. 24 November 2026).

Follow this structure exactly:

```
COVER LETTER                         (centred, bold)
[Name]                               (left)
[City]                               (left)
[Phone]                              (left)
[Email]                              (left)

[Date]

[Hiring manager's name]
[Hiring manager's job title]
[Organisation]
[Address or email]

Kia ora [hiring manager's name, or "hiring manager"],

My name is [name] and I am pleased to apply for the role of [job title] at [organisation], [vacancy number], as advertised on [job platform]. I attach my CV to support my application.

[Paragraph 1 – current situation and direction]

[Paragraph 2 – organisation and role alignment]

My experience and skills that would be useful in this role include:
1. [...]
2. [...]
3. [...]

I would welcome the opportunity to discuss how my skills and experience would be a great fit for this role and your organisation.

Thank you for considering my application. I look forward to hearing from you.

Ngā mihi,
[Name]
```

How to fill it:
- **Recipient block.** Use only details that appear in the posting. Never invent a hiring manager's name. If there's no name, write "Kia ora hiring manager" and leave out the lines you don't have, rather than filling them with placeholders.
- **Opening.** If there's no vacancy number, drop that clause along with its commas. If you can't tell which platform the ad was on, use "as advertised" alone.
- **Paragraph 1.** Cover where the user is now, their relevant education and work, what they want next, and why this role is the logical next step.
- **Paragraph 2.** Explain why this organisation in particular. Use specific facts from your research and link them to the user's experience or values. If the paragraph would read just as well for a different employer, it isn't specific enough.
- **Three numbered points.** Each one should be concise, backed by evidence and tied to a requirement in the ad. Don't paste CV bullets. Explain why each achievement matters to this employer.
- **Tone.** Aim for confident and natural. Leave out over-the-top enthusiasm and stock AI phrases ("I am thrilled", "I am confident that I would be a valuable asset", "in today's fast-paced world").

---

## Step 6: `jd.txt`

Save the complete job advertisement as plain text, not a summary. Include the title, organisation, location, reference number, closing date, the full description, responsibilities, requirements and how to apply, plus the source URL if there is one. If part of the posting can't be retrieved, write `[MISSING: <what>]` at that point rather than reconstructing it, so the user knows the copy isn't complete.

## Step 7: Tracker update

The tracker holds the user's whole application history, so preserving it matters more than populating every field.

1. Open the workbook with `openpyxl.load_workbook` (not pandas, which strips formatting). Use `keep_vba=True` if it's an .xlsm file. Inspect the sheets, the header row, the formats, the data validations (dropdowns), the formulas and any autofilter or table ranges.
2. Find the sheet that tracks applications, and match fields to its existing column names. Don't add or rename columns. Fields you might fill: Organisation, Job Title, Location, Job Posting URL, Vacancy/Reference Number, Date Applied, Application Status, CV File Name, Cover Letter File Name, Job Posting File Name, Notes, Closing Date.
3. Check whether this application already has a row. Compare the organisation and job title, ignoring case and extra spaces, and also the reference number if there is one. If a row exists, update it. If not, add a row directly after the last data row.
4. Copy the cell styles and number formats from the row above. Extend any table ref, autofilter range or data-validation range so it covers the new row. If the row above contains formulas, copy them across with the row references adjusted.
5. **Leave Date Applied blank and don't set the status to Applied or Submitted.** Generating the documents isn't the same as applying. Set the status to the existing dropdown value that means prepared or drafted if there is one. If there isn't, leave the status blank and mention it in your summary.
6. Leave any field blank if you'd have to guess it.
7. Save the workbook back to the same location. If you can't write there, save it as an updated copy and tell the user. Then reopen it and check that the old rows, formulas and dropdowns are intact.

## Step 8: Folder and file layout

Create the application folder inside `<YOUR_JOB_FOLDER>` (or the location the user named for this application). Save the tracker back to where it already lives.

```
<YOUR_JOB_FOLDER>/
├── [Organisation]-[JobTitle]/        e.g. Te-Whatu-Ora-Data-Analyst/
│   ├── FirstName_Resume.docx
│   ├── FirstName_Cover_Letter.docx
│   └── jd.txt
├── master-resume-info.txt
└── JobTracker.xlsx
```

In the folder name, replace spaces with hyphens and remove characters that aren't allowed in file names (`/ \ : * ? " < > |`). Keep the macrons, since modern file systems handle them. If a folder with that name already exists, ask before overwriting anything in it.

## Step 9: QA before delivery

Check each document by actually opening or rendering it, for example converting it to PDF and looking at the pages. Don't rely only on your memory of what you wrote.

**Truthfulness check (do this first).** Go through every claim in the CV and the cover letter: every skill, tool, number, date, job title and qualification. Confirm each one appears in the Master Resume. Remove anything that doesn't. Make sure dates and titles match across both documents.

**CV:** Harvard layout with no tables or text boxes. Profile follows the pattern. Bullets follow X-Y-Z. Keywords read naturally. The most relevant projects are included. Dates are consistent. No spelling errors. One page, or two if that's justified.

**Cover letter:** correct organisation, title and reference number. Follows the structure. Only the heading centred, contact block left-aligned, body justified. Paragraph 2 includes specific research. Three evidence-based points. NZ English. Fits on one page.

**Tracker:** correct sheet. All earlier rows still there. No duplicate. File names recorded correctly. Status reflects the real stage.

**Files:** all three documents are in the right folder, the tracker is saved, and every file opens.

## Editing after delivery

Once the files are delivered, the user may edit them. Never overwrite or change a delivered CV, cover letter or the tracker without asking first. When asked to check a file, re-read the latest copy from the folder, report what you find, and change nothing unless the user agrees.

## Delivering

Deliver the files. If they were saved on the user's computer, give the full path of the new folder and the tracker in plain words. If they couldn't be saved there, send them in the chat. Don't paste the CV text into the chat in place of the files. Then give a short summary:
- Fit at a glance: the strongest matches, and the gaps (requirements with no evidence) that the user might address in an interview or decide to skip.
- Anything left blank or uncertain (hiring manager, reference number, platform, tracker status) that the user should fill in.
- The closing date, if one is listed.