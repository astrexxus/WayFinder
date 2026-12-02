# WayFinder

**Career and School Mapper — Static Version**

A simple after-high-school planning app for a high school senior who is still exploring. WayFinder helps you browse careers across the whole spectrum, compare schools and programs, follow a step-by-step senior plan, and estimate what college will actually cost after grants and benefits — all in one place, with no single school or career path assumed.

> This is the **static version** of WayFinder. It is a single HTML file made for GitHub Pages. It runs entirely in the browser — no account, no server, and no build step.

## Who it's for

- High school seniors who feel stuck choosing a major or career path
- Students interested in business, real estate, land ownership, property management, commercial property, or franchising — and students whose interests may still change
- California students comparing community college, public university, private school, and specialty / certificate options
- Families who need a realistic cost picture, including state grants and VA education benefits

Undecided is treated as a strategy, not a failure. You can explore first and narrow down as you go.

## Features

### Dashboard

- Countdown to the FAFSA / Cal Grant deadline — **March 2, 2027**
- Overall progress ring based on the steps you have checked off
- One clear "Do this next" step, so you always know where to start

### Explore — career fields across the spectrum

- Dropdown tree: **field → career → pathway**
- **43 careers across 11 fields**, with search
- For each career: typical pay, education needed, what to do right now as a senior, and a 5-step pathway in the order you would actually do it — senior year, training / school, first step after graduation, first job, and how to level up
- Check off pathway steps as you complete them

### Plan — 13-step senior plan

- Steps organized as **Do First / Next / Later**
- Covers FAFSA, applications, comparing offers, and deciding — in order
- Check steps off as you finish them and watch your progress grow

### Schools — compare by type

Browse and compare schools grouped by type:

- Community colleges
- Public universities (UC / CSU)
- Private schools
- Specialty and concentrated programs / schools that offer credits or certificates

Compare tuition and location side by side, and add a school of your own to your shortlist.

### Money — cost calculator

- Pick a school and a living situation (for example, living at home in Elk Grove, on-campus dorm, or off-campus)
- Enter tuition, housing, and living expenses
- Stack the aid you may be eligible for:
  - Pell Grant
  - Cal Grant
  - Chapter 35 — VA dependents' education benefits
  - CalVet tuition waiver
- See your estimated net cost per year, with realistic income examples for target careers

Amounts in the calculator are current published maximums / estimates. Your real award letters decide the final numbers.

### Careers & Majors

- Compare majors, programs, and degrees alongside careers
- See how different paths connect to property and land ownership, property management, commercial property, and franchise ownership goals — without locking in one fixed path

## Quick start

### Run it locally

1. Download `wayfinder-static-version.html` from this repository.
2. Open it in any modern browser (Chrome, Safari, Firefox, or Edge).

That's it. No install, no server, and no internet connection needed after download.

### Host it on GitHub Pages

1. Create a new GitHub repository and upload the HTML file.
2. Rename the file to `index.html` so GitHub Pages serves it as the homepage — or keep its original name and link directly to that file.
3. Add this `README.md` to the same repository.
4. In the repository, go to **Settings → Pages**, choose **Deploy from a branch**, select your main branch and the `/ (root)` folder, and save.
5. GitHub will publish the site at `https://<your-username>.github.io/<your-repository>/`.

Replace `<your-username>` and `<your-repository>` with your own GitHub username and repository name.

## How your data is saved

- All progress — checked-off plan steps, career pathway steps, saved schools, and calculator inputs — is saved **only in your browser's local storage** on that device.
- Nothing is sent to a server, and nothing syncs between devices or browsers.
- Clearing your browser data, using a different browser, or using a different device will start you fresh on that browser.
- Use the in-app **JSON backup / download** option, if you want to save a copy of your progress or move it to another device.
- In Settings in the app, you can choose between WayFinder app storage and browser / local storage where that option is offered. For the static HTML version, browser / local storage is the option that persists.

Because your data stays in your browser, do not enter sensitive personal information such as Social Security numbers, bank details, or VA file numbers into the app.

## File structure

```text
.
├── index.html                      # The app — rename wayfinder-static-version.html to this for GitHub Pages
├── wayfinder-static-version.html   # Original static file name, if you keep it as-is
└── README.md                       # This file
```

The app is self-contained: HTML, CSS, and JavaScript are all in the single HTML file. There are no separate assets, dependencies, or build files to upload.

## Customizing

All content lives inside the single HTML file, so you can edit it with any text editor:

- **Add a school:** Use the "Add a school" form in the Schools section in the app, or edit the schools data in the file.
- **Explore a career that is not listed:** Start from the closest field in the Explore tree — the pathway format (what to do now, training, first job, level up) works for most careers.
- **Update costs or aid amounts:** Edit the calculator defaults in the file when tuition, grant, or Chapter 35 amounts change for a new school year.
- **Update deadlines:** Change the FAFSA / Cal Grant deadline on the dashboard when a new cycle begins.

Save a backup copy of the file before making edits.

## Design

WayFinder uses a neon punk palette on a black background — hot pink, lime green, cyan, and purple — with calmer borders and collapsible, dropdown-tree sections to keep the broad lists organized and easy to scan.

## Important notes

- **Estimates only:** Tuition, living costs, grant amounts, Chapter 35 payments, and career pay figures are estimates for planning. Always confirm current amounts on the school's official site, on the FAFSA and California Student Aid Commission sites, and on VA.gov.
- **Deadlines change:** Application, FAFSA, Cal Grant, and benefits deadlines can change by school and by year. Check the official deadline for your school and program.
- **Specialty / certificate programs:** These are usually priced per program, not per year, and the CalVet tuition waiver does not apply to private or specialty schools. Compare total program cost, accreditation, and completion / placement information before enrolling.
- **Not financial or benefits advice:** This app is a planning tool. For aid and VA benefits decisions, talk to your school counselor, the school's financial aid office, or a VA education counselor.

## Tech

- Single-file static HTML, CSS, and vanilla JavaScript
- Browser `localStorage` for saved progress
- No framework, no backend, no database, no tracking, and no accounts

## License

For personal and family use. If you share or adapt WayFinder, please keep the notes above about verifying costs, aid, and deadlines with official sources.
