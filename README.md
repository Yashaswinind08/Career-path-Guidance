# Career Roadmap Platform - Setup & Usage Guide

## 📁 Project Structure

```
carreier builder/
├── index.html                    # Landing page with hero section
├── dashboard.html                # Personalized roadmap dashboard
├── assets/
│   ├── styles.css               # Main styling (landing page)
│   ├── dashboard.css            # Dashboard-specific styling
│   ├── script.js                # Landing page interactivity
│   ├── dashboard.js             # Dashboard logic & data handling
│   └── style.css                # (Optional) Report styling
├── scripts/
│   └── profile_tool.py          # Python backend CLI tool
├── data/
│   └── profiles.json            # Stored student profiles
├── reports/
│   └── assets/
│       └── style.css            # CSS for HTML reports
├── README_PROFILE_TOOL.md       # Python tool documentation
└── README.md                     # This file
```

---

## 🚀 Quick Start

### Option 1: Web Interface (Recommended)

1. **Open the landing page:**
   ```
   http://localhost/carreier%20builder/index.html
   ```
   Or with spaces:
   ```
   http://localhost/carreier builder/index.html
   ```

2. **Click "Start Your Journey"** button

3. **Fill in your profile:**
   - Current Syllabus (comma-separated topics)
   - Target Career (e.g., Data Scientist, Front-End Engineer)
   - Education Level
   - Timeframe (e.g., 6 months)
   - Weekly hours available

4. **Click "Generate Roadmap"**

5. **Dashboard appears with:**
   - Career Alignment Score (%)
   - Skill Gap Analysis table with resources
   - 3 Career-specific projects
   - Monthly progress milestones
   - Download/Print options

---

### Option 2: Python CLI Tool

For advanced users who want to generate reports directly:

```powershell
# Interactive mode
python "c:/xampp/htdocs/carreier builder/scripts/profile_tool.py"

# Pipe JSON profile
@'
{
  "current_syllabus": ["Python", "SQL", "Pandas"],
  "target_career": "Data Scientist",
  "education_level": "Bachelor's",
  "timeframe": "6 months",
  "weekly_hours": 12
}
'@ | python "c:/xampp/htdocs/carreier builder/scripts/profile_tool.py"
```

This generates:
- Markdown report: `reports/report_<career>_<timestamp>.md`
- JSON report: `reports/report_<career>_<timestamp>.json`
- HTML report: `reports/report_<career>_<timestamp>.html`

---

## ✅ What's Included

### Landing Page Features
- ✓ Hero section with gradient background
- ✓ Feature cards (4 key benefits)
- ✓ How It Works section (3-step process)
- ✓ Profile submission modal
- ✓ Responsive mobile design
- ✓ Smooth scroll navigation

### Dashboard Features
- ✓ Career Alignment Score with progress bar
- ✓ Skill Gap Analysis table
  - Skills ranked by priority (High/Medium/Low)
  - Estimated learning timeline
  - Free/low-cost resource recommendations
- ✓ 3 Career-specific projects with tech stacks
- ✓ Monthly progress milestones (6-12 months)
- ✓ Download as Markdown/JSON
- ✓ Print-friendly layout
- ✓ Responsive design for all devices

---

## 🎨 Design System

### Colors
- **Primary Blue**: `#0b4a6f` (Headers, accents)
- **Cyan/Secondary**: `#00a9ce` (Interactive elements)
- **Magenta/Accent**: `#d80099` (Buttons, highlights)
- **Green/Success**: `#00c9a7` (Progress indicators)
- **Light Gray**: `#f7f8fb` (Backgrounds)
- **Dark**: `#111827` (Text)

### Typography
- **Font Family**: System fonts (Segoe UI, Roboto, etc.)
- **Sizes**: 12px - 48px (responsive)
- **Weights**: 400, 500, 600, 700, 800

---

## 🛠️ Troubleshooting

### Issue: Page not loading
**Solution:**
1. Check that XAMPP is running
2. Verify all files are in `C:\xampp\htdocs\carreier builder\`
3. Clear browser cache: `Ctrl+Shift+Delete`
4. Try opening: `http://localhost/carreier%20builder/index.html`

### Issue: "Start Your Journey" button doesn't work
**Solution:**
1. Open browser console: `F12`
2. Check for JavaScript errors
3. Verify `assets/script.js` is loaded
4. Ensure `profileModal` element exists in HTML

### Issue: Form submission doesn't redirect to dashboard
**Solution:**
1. Check localStorage is enabled in browser
2. Verify `dashboard.html` exists in root folder
3. Check browser console for errors
4. Try filling all form fields (marked as `required`)

### Issue: Dashboard shows "Loading..." forever
**Solution:**
1. Open browser console: `F12`
2. Check if profile is saved: `localStorage.getItem('studentProfile')`
3. Manually set a profile: 
   ```javascript
   localStorage.setItem('studentProfile', JSON.stringify({
     current_syllabus: ["Python"],
     target_career: "Data Scientist",
     education_level: "Bachelor's",
     timeframe: "6 months",
     weekly_hours: 12
   }));
   ```
4. Refresh the page

---

## 📊 Supported Career Paths

### Pre-configured with detailed roadmaps:
1. **Data Scientist**
   - Skills: Python, Statistics, SQL, Pandas, ML, Visualization, Deployment
   - Projects: Predictive pipeline, Dashboard, CI/CD model
   - Timeline: 6-12 months

2. **Front-End Engineer**
   - Skills: HTML/CSS, JavaScript, React, Performance, Testing
   - Projects: E-commerce app, Dashboard UI, Full-stack project
   - Timeline: 6-12 months

3. **Full-Stack Developer**
   - Skills: Programming, Data Structures, System Design, Cloud, DevOps
   - Projects: Core systems, Architecture, Production app
   - Timeline: 9-12 months

### Custom careers:
Any other career will receive generic technical roadmap with adaptable guidance.

---

## 📥 Downloading Reports

From the dashboard, you can:

1. **Download as Markdown** (.md)
   - Use in GitHub, notebooks, documentation
   - Format: Clean markdown with tables and lists

2. **Download as JSON** (.json)
   - Programmatic access to data
   - Integrate with other tools

3. **Print Roadmap**
   - Optimized for paper/PDF
   - Removes navigation, keeps content
   - Professional layout

---

## 🔧 Customization

### Change Color Scheme
Edit `assets/styles.css` CSS variables:
```css
:root {
    --color-primary: #0b4a6f;      /* Change header color */
    --color-secondary: #00a9ce;    /* Change button color */
    --color-accent: #d80099;       /* Change accent color */
    /* ... more variables */
}
```

### Add More Career Paths
Edit `assets/dashboard.js` function `generateMockRoadmap()`:
```javascript
else if (career.includes('devops')) {
    skillGaps = [ /* DevOps-specific skills */ ];
    projects = [ /* DevOps projects */ ];
}
```

### Modify Skill Resources
Edit the `resources_map` in `scripts/profile_tool.py`:
```python
resources_map = {
    "your_skill": ("recommended resource", "estimated time"),
}
```

---

## 📱 Responsive Design

- ✓ Desktop (1200px+): Full layout
- ✓ Tablet (768px - 1199px): Adapted grid
- ✓ Mobile (<768px): Stacked layout
- ✓ Touch-friendly buttons (48px minimum)

---

## 🔐 Data Privacy

- All data is stored **locally** in browser's localStorage
- No data is sent to external servers
- Profiles are stored in `data/profiles.json` (local)
- Reports are generated locally

---

## 📞 Support

If you encounter issues:
1. Check the console: `F12` → Console tab
2. Verify all files exist in the correct folders
3. Try clearing browser cache and localStorage
4. Refresh the page with `Ctrl+Shift+R` (hard refresh)

---

## 📄 License

© 2025 AI-Powered Career Roadmap Platform. All rights reserved.
