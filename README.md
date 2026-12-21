# recruiter-outreach

A Claude skill that turns a recruiter's email address and an optional job ad into a Gmail draft, with the right version of your CV attached.

It only creates drafts. You review and send them yourself.

## What it does

1. Picks the CV that fits the role from a Google Drive folder with one subfolder per type of role
2. Checks whether you have already written to this recruiter or company
3. Learns your tone from similar emails you have sent
4. Writes a short email in the language of the ad, using only facts from your CV, your earlier emails and what you tell it
5. Creates the Gmail draft, attaches the CV and checks the result
6. Tells you about any requirements in the ad that your CV does not cover

## Requirements

- Claude with skills and file handling enabled
- The Gmail and Google Drive connectors

## Setup

1. Organize your CVs in Google Drive:

   ```
   My CVs/
   ├── Role_A/
   │   └── CV.pdf
   ├── Role_B/
   │   └── CV.pdf
   └── general/
       └── CV.pdf
   ```

2. Open `recruiter-outreach/SKILL.md`, fill in the **Settings** table, and replace the example subfolders in Step 1 with your own.
3. Zip the `recruiter-outreach` folder that contains `SKILL.md`, and add it to Claude as a skill.

Keep your filled-in copy out of any public repository, since it contains personal details.

## Usage

> Write to recruiter@example.com about this job: [paste the ad or a link]

Or just paste a job ad that includes a contact email. The draft is created right away, without asking you to confirm anything first.
