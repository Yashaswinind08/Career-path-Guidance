# Profile paste & store tool

This workspace includes a small CLI tool to let users paste a student profile and store it for later analysis.

Files added:
- `scripts/profile_tool.py` — Interactive CLI. Run with Python 3.
- `data/profiles.json` — Stored profiles (appended as users submit).
- `reports/` — Generated markdown reports will be written here when a profile is submitted.
- `reports/` — Generated markdown, JSON and HTML reports will be written here when a profile is submitted. A small CSS file is written to `reports/assets/style.css` for the HTML view.

Quick usage (Windows PowerShell):

```powershell
python "c:/xampp/htdocs/carreier builder/scripts/profile_tool.py"
```

You can either paste a JSON object when prompted or enter fields interactively. The script will:
- validate and normalize the profile
- append it to `data/profiles.json`
- compute a basic Career Alignment Score (heuristic)
- write a short markdown report to `reports/`
- write a short markdown report to `reports/`, a structured JSON report, and an HTML report with basic styling

Example JSON you can paste when prompted:

```json
{
  "current_syllabus": ["Python", "SQL", "Pandas", "Intro Statistics", "Supervised ML"],
  "target_career": "Data Scientist",
  "education_level": "Bachelor's",
  "timeframe": "6 months",
  "weekly_hours": 12
}
```

If you want, I can now:
- run the script here with a sample profile (requires you to confirm the sample), or
- update the script to produce the full detailed roadmap (skill-gap, projects, milestones) per the earlier template.

Which would you like me to do next?
