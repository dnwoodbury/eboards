# eboards

Dynamic boards for testing.

## Academic Calendar board (`index.html`)

A 16:9 landscape digital-signage board for NC State's academic calendar. It shows a live clock, a countdown, an "Up Next" card and a list of upcoming dates.

- **Dates** come from the Registrar's [Three-Year Academic Calendar](https://studentservices.ncsu.edu/calendars/three-year-academic-calendar/). Only terms marked *Approved* are included (currently Fall 2026 – Summer II 2030). To add a term, add an entry to `ACADEMIC_TERMS` in the script.
- **Switches terms automatically.** The countdown goes to the first day of classes, then to the end of final exams, then to commencement.
- **Scales to any landscape screen** (1080p, 4K, …) while staying 16:9.
- **Preview another day** by adding `?date=YYYY-MM-DD` to the URL, e.g. `index.html?date=2027-03-16`.
