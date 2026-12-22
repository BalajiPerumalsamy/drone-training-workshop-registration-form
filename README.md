# Participant Registration Form

A web registration form that saves each entry to Google Sheets and sends a confirmation email.

**Live link:** `https://balajiperumalsamy.github.io/registration-form/`

## Features

- Field validation with error messages that clear once corrected
- Age calculated automatically from date of birth
- Data saved to Google Sheets
- Confirmation email to the participant
- Success toast message

## Fields

| Required | Optional |
|---|---|
| First name, Last name, Date of birth, Email, Mobile number, School, Qualification, Batch, Declaration | Gender, Address, City, State, PIN code |

## Built with

- HTML, CSS and JavaScript
- Google Apps Script
- GitHub Pages

## Setup

1. Create a Google Sheet with these headings in `Sheet1`: Submitted At, First Name, Last Name, Date of Birth, Age, Gender, Email, Mobile Number, Address, City, State, PIN Code, School, Qualification, Batch.
2. Open **Extensions > Apps Script**, add the `doPost` script and authorize it.
3. Deploy it as a **Web app** (Execute as: **Me**, Who has access: **Anyone**).
4. Set the Web app URL as `URL_SHEET` in `index.html`.
5. In the GitHub repository, open **Settings > Pages** and deploy from the `main` branch.
