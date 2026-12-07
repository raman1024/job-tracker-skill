# Job Application Tailoring: a Claude skill

A skill for Claude that prepares New Zealand job applications from one master resume. Give it a job ad and it produces:

- a tailored, ATS-friendly CV (`.docx`)
- a one-page cover letter (`.docx`)
- a saved copy of the full job ad (`jd.txt`)
- a new or updated row in your Excel application tracker

**It doesn't invent experience.** The skill tells Claude to use only what's in your master resume, and to report any requirements you don't meet as gaps. Always read the documents yourself before you send them.

## What you need

- Claude, with skills and file creation available
- The `docx` and `xlsx` skills, which this skill uses to build the files
- Web access, for reading job links and researching the organisation
- A job search folder containing these two files:

| File | Contents |
|---|---|
| `master-resume-info.txt` | Contact details, work history with dates, a short "About" line for each employer, achievements, skills, education, certifications and projects, with any links |
| `JobTracker.xlsx` | Your application tracker, with a header row. The skill matches your existing columns and doesn't add or rename any |

Useful tracker columns: Organisation, Job Title, Location, Job Posting URL, Reference Number, Closing Date, Date Applied, Application Status, CV File Name, Cover Letter File Name, Job Posting File Name and Notes.

## Setup

1. Download this repository.
2. Open `job-application-tailoring/SKILL.md` and replace every `<YOUR_JOB_FOLDER>` with the full path to your job search folder.
3. Add the skill:
   - **Claude app:** zip the `job-application-tailoring` folder and upload it as a skill.
   - **Claude Code:** copy the `job-application-tailoring` folder into `~/.claude/skills/`.

For the Claude app to save straight to your computer, the folder needs to be connected through the desktop app. Otherwise, you get the files in the chat.

## Use

Paste a job ad or link, or attach the ad as a file, and ask:

> Help me apply for this job: [link]

Each application gets its own folder:

```
<YOUR_JOB_FOLDER>/
├── Organisation-Job-Title/
│   ├── FirstName_Resume.docx
│   ├── FirstName_Cover_Letter.docx
│   └── jd.txt
├── master-resume-info.txt
└── JobTracker.xlsx
```

The skill doesn't submit applications. It leaves Date Applied blank for you to fill in once you've applied.

## Adapting it

The defaults suit New Zealand: NZ English, A4 paper, and "Kia ora" and "Ngā mihi" in the cover letter. To use it elsewhere, edit those parts of `SKILL.md`.

## Privacy

Don't commit your master resume, tracker or finished applications to a public repository. They contain personal information, and deleted files stay in the Git history.
