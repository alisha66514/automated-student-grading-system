Auto Grading System — Student Result Generator

An automated grading system built using n8n, Google Sheets, and Gmail API that calculates student results, assigns grades, generates AI feedback, and sends professional result emails.

Features

Automatically reads student data from Google Sheets
Calculates total marks, percentage, and grade (A–F)
Generates AI-based performance feedback
Updates results back into Google Sheets
Sends professionally formatted result emails to students
Fully automated workflow running hourly

Tech Stack

n8n for workflow automation
Google Sheets API
Gmail API
JavaScript used in n8n Code Node

Workflow Overview

Google Sheets Trigger
↓
Calculate Grades and Feedback (Code Node)
↓
Update Sheet
Check Email
Send Email

Grading Criteria

Assignment: 10 marks
Quiz: 20 marks
Mid Exam: 20 marks
Final Exam: 50 marks
Total: 100 marks

Grade System

80 and above: Grade A — Excellent
70 to 79: Grade B — Good
60 to 69: Grade C — Average
50 to 59: Grade D — Below Average
Below 50: Grade F — Fail

Input Format (Google Sheet)

The sheet must include the following fields:

Name
Email
Assignment Marks
Quiz Marks
Mid Marks
Final Marks


Setup Instructions

Step 1: Import Workflow
Open n8n
Go to Import Workflow
Paste the JSON file named auto_grading_workflow_updated.json

Step 2: Connect Google Sheets
Add your Google Sheets credentials
Replace YOUR_GOOGLE_SHEET_ID and YOUR_GOOGLE_CREDENTIAL_ID

Step 3: Connect Gmail
Add your Gmail OAuth credentials
Replace YOUR_GMAIL_CREDENTIAL_ID

Step 4: Configure Sheet
Ensure the sheet name is correct (default is Sheet1)
Data should start from row 2, with headers in row 1

Step 5: Run Workflow
Activate the workflow
The system will read student data, calculate results, update the sheet, and send emails automatically


Email Output

Each student receives a complete result summary including:

Grade display
Marks breakdown
Percentage
AI-generated feedback
Professionally styled result card

Example AI Feedback

Grade A: Outstanding performance
Grade B: Good work, with room for improvement
Grade C: Passed, but needs improvement
Grade D: Performance is below expectations
Grade F: Encouragement to improve and retry


Notes

Emails are only sent if the Email field is not empty
Missing marks are automatically treated as zero
Workflow runs every hour but can be customized

Author

Alisha
BS Computer Science Student
Aspiring AI and Full Stack Developer

Support

If you find this project useful, consider starring the repository, sharing it, or using it in academic work


