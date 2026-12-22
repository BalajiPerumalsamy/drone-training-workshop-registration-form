# Drone Training Workshop - Registration Form

Online registration form for the Drone Training Workshop organised by araCreate Academy.

Live form: https://balajiperumalsamy.github.io/drone-training-workshop-registration-form/

## Workshop details

- **Location:** Mettukadai, Erode
- **Age group:** 10–16 years
- **Duration:** 4 days
- **Timing:** 10 AM – 1 PM
- **Batch 1:** December 24, 26, 27 & 28
- **Batch 2:** December 30, 31, January 2 & 3

## Features

- Mandatory field validation with error messages
- Parent / guardian consent checkbox
- Duplicate check using student name and contact number
- Registration data saved to Google Sheets
- Confirmation email when an email address is given
- Toast messages at the bottom right
- Submit and Clear form buttons

## Fields

| Required | Optional |
|---|---|
| Student's name, Age, School name, Class / Grade, Parent / guardian name, Contact number, Area / town, Preferred batch, Consent | Email address |

## Built with

- HTML, CSS and JavaScript
- Google Apps Script
- GitHub Pages

## Setup

1. Open the Google Sheet, go to **Extensions > Apps Script** and add the `doPost` script.
2. Run `authorize` and allow the permissions.
3. Deploy as a **Web app** (Execute as: **Me**, Who has access: **Anyone**).
4. Set the Web app URL as `URL_SHEET` in `index.html`.
5. In the GitHub repository, open **Settings > Pages** and deploy from the `main` branch.

The `Workshop` tab is created in the sheet on the first registration.

## Contact

Balaji Perumalsamy – 9360978306
