# Automated Form-to-Email Flow · Make + Google Sheets + Gmail

## What it does
This flow automatically captures Google Form submissions, 
logs them to Google Sheets, and sends a personalized 
confirmation email to each submitter via Gmail — 
with zero manual intervention.

## Architecture
Form → Google Sheets → Make (Watch New Rows) → Gmail

<img width="1365" height="883" alt="image" src="https://github.com/user-attachments/assets/3187d1d6-8c07-4245-8bb5-fb67c7fe178a" />

The Google Form collects user submissions and automatically stores them in Google Sheets. 
Make monitors the spreadsheet for new rows and triggers a workflow whenever a new submission is detected. 
The workflow then sends a personalized confirmation email through Gmail using the submitted data.

## How it works
1. A user submits a Google Form.
2. Google Forms automatically stores the response in Google Sheets.
3. Make monitors the spreadsheet for newly added rows.
4. When a new row is detected, Make retrieves the submitted information.
5. Gmail generates and sends a personalized confirmation email using the user's name and message.
6. The process runs automatically without any manual intervention.

## Enterprise context
In VMO and programme management environments, status updates, RAID inputs, action items, and governance requests are often collected manually through email, 
Teams messages, or meeting notes. A PMO/VMO coordinator then has to copy the information into trackers, follow up for missing details, and send confirmations 
back to stakeholders. This creates delays, inconsistent data quality, and a dependency on one person to keep the process moving.

This automation replicates a simple programme intake workflow: stakeholders submit structured updates through a form, the data is logged automatically 
in Google Sheets, and a confirmation email is sent immediately. In a real VMO context, the same pattern could support weekly status collection, 
RAID log updates, governance submissions, or benefits tracking, reducing manual coordination effort and improving visibility across programmes.

## What I learned
- I learned how to connect multiple SaaS applications (Google Forms, Google Sheets, Gmail, and Make) into a single automated workflow without writing code.
- During testing, I encountered an "empty email recipient" error because the Email field was not correctly mapped from Google Sheets to Gmail.
  This taught me the importance of validating field mappings and testing with real data before activating an automation.
- I learned that automation design requires considering operational limitations, such as polling intervals, error handling, and data quality checks,
  to ensure reliable execution in production environments.

## Known limitations
- Email body lacks line breaks (Raw HTML without br tags)
- Make free plan polls every 15 minutes, not real-time
