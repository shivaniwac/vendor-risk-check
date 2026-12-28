# Vendor Risk Check

An n8n workflow that checks the companies you share customer data with every Monday, marks each one High, Medium, Low or No data, and suggests one question to ask them.

**Built with:** n8n, JavaScript, Gemini API, Google Sheets API, Telegram Bot API, Gmail API, Have I Been Pwned

[![Watch the 68-second demo](docs/images/cover.png)](docs/demo.mp4)

**This is a project page. The workflow file is not public.** Want this for your company? [Message me on LinkedIn](https://www.linkedin.com/in/shivaniwhachal24/).

## The problem

Companies share customer details with outside tools, agencies and suppliers. It's easy to check a supplier once and never look again. If that supplier leaks the data, the customers come to you.

## Who it is for

Small companies that hold private details and share them with others: clinics, accountants, payroll teams and online shops. Use it before you sign with a supplier, before you renew a contract, and every week for the ones you already have.

## How it works

```mermaid
flowchart LR
  M[Monday, 10 AM IST] --> R[Read the<br/>Vendors sheet]
  R --> W[Website check]
  W --> A[Domain age]
  A --> L[Known data leaks]
  L --> S[Fixed rules<br/>set the level]
  S --> G[Gemini writes the<br/>meaning and a question]
  G --> K[Code checks<br/>its numbers]
  K --> T[Telegram report]
  K --> E[Email report]
  K --> H[(Results sheet)]
```

![The n8n workflow after a successful run](docs/images/workflow.png)

A final check turns the run red and names the problem if a step failed.

It reads only public pages and lists. It does not test, attack or log in to any website.

## The main design choice

**A failed check never counts as a pass.** If a website does not open, or its age cannot be found, the vendor is marked No data and the report says what is missing. The only exception is a vendor that already has enough points for High. It stays High.

## How the level is set

Fixed rules add up the points. The AI cannot change the level.

| Warning sign | Points |
| --- | --- |
| Website certificate problem | 40 |
| Data leak in the last 3 years | 35 |
| Domain under 1 year old | 25 |
| Uses a shared address, so its own age is unknown | 15 |
| Older data leak | 10 |
| Domain 1 or 2 years old | 10 |
| No privacy page found on the home page | 10 |
| Each missing website safety setting (5 checked) | 5 |

High starts at 50 points and Medium at 25. Both limits are 10 points lower when the vendor holds personal or sensitive data.

## First live run

On 28 December 2026, with 5 invented vendor names and public test websites: 2 High, 1 Medium, 1 Low and 1 No data.

![Results in Google Sheets](docs/images/results-sheet.png)

<img src="docs/images/telegram-high.png" alt="Report on Telegram" width="480">

<details>
<summary>A vendor that could not be checked</summary>

<img src="docs/images/telegram-no-data.png" alt="No data result on Telegram" width="480">

</details>

<details>
<summary>Part of the email report</summary>

![Part of the email report](docs/images/email-report.png)

</details>

## Problems solved along the way

- **AI can write a wrong number.** If its text uses a number that is not in the check results, the text is removed. The level and reasons still arrive.
- **Shared addresses.** A site on a free hosting address borrows the age of its host, so the workflow does not treat that age as the vendor's own.
- **Running it twice in a day.** The second run updates the same rows instead of adding new ones.

## The sheet

[`template/vendor-sheet-example.xlsx`](template/vendor-sheet-example.xlsx) shows the columns the workflow reads and fills in, with the 5 sample vendors.

## Limits

- A demo with invented vendor names. No real company has used it yet.
- **Low does not mean safe.** In the live run, a Low vendor still had 4 of 5 website safety settings missing. This is a first look, not a security audit.
- The public leak list has only leaks that are already known and added to it.
- The live run used version 1, where the AI explanation often repeated the warning signs. Version 1.1 explains what the signs could lead to. It has been tested with stand-in services only.

## Credits

The idea started from a public tutorial. Data leak information comes from [Have I Been Pwned](https://haveibeenpwned.com/). This version has its own workflow file, rules, checks and channels, built with help from Claude.

By [Shivani Whachal](https://shivaniwac.github.io/my-portfolio/)
