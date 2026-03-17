#  GA4 Weekly Traffic Report — Automated with n8n

An automated workflow that pulls 90-day website traffic data from Google Analytics 4, 
builds a structured weekly analysis report, and delivers it to stakeholders via Gmail — 
on a scheduled basis with zero manual effort.

---

##  Background

During my internship at a stationery and corporate gift company, I identified a recurring 
pain point: tracking weekly website performance required manually pulling data from GA4, 
formatting it into a report, and verifying accuracy — a process that took 2–3 hours weekly.

I built this automation to eliminate that bottleneck. After a ~2-hour setup, the 
report now arrives in stakeholders' inboxes automatically every week.

---

##  What the Report Includes

**90-Day Overview**
- Organic search users
- Paid search users
- Combined total users & sessions

**Weekly Breakdown Table (per week)**
| Metric | Description |
|---|---|
| Week | Week number + start date |
| Users | Total unique visitors |
| User growth | Week-over-week change (%) |
| Sessions | Total sessions |
| Session growth | Week-over-week change (%) |
| Avg. bounce rate | Color-coded: green/orange/red |
| Avg. session duration | Color-coded by engagement level |
| Diagnosis & recommendations | Automated insights per week |

**Color-coded diagnosis labels:**
- GREEN  Positive signal
- ORANGE Watch closely
- RED    Requires action

---

##  Workflow Architecture (n8n)
```
Schedule Trigger → Edit Fields → HTTP Request (GA4 API) → Code Node (JS) → Send Gmail
```

1. **Schedule Trigger** — fires automatically on a set date/time
2. **Edit Fields** — injects GA4 Property ID and recipient email
3. **HTTP Request** — calls the GA4 Data API to fetch raw traffic data
4. **Code Node** — JavaScript processes data, computes metrics, builds HTML report with color logic
5. **Gmail Node** — delivers the formatted report via Gmail API

---

##  Tools & Technologies

- **n8n** — low-code workflow automation
- **Google Analytics 4 API** — data source
- **JavaScript (Node.js)** — for data transformation and dynamic HTML templating
- **Gmail API** — email delivery

---

##  Impact

- Reduced weekly reporting time from **2–3 hours/week → ~0** (fully automated)
- Report is distributed to the **information director and key decision-makers**
- Enables consistent, error-free tracking without manual intervention

---

##  Report Preview

> *Note: Data in the preview below has been anonymized.*

[Insert screenshot here]

---

##  Setup Overview

1. Import the workflow JSON into your n8n instance
2. Connect your GA4 property via HTTP credentials
3. Authorize Gmail via OAuth2
4. Set your Property ID, recipient email, and schedule
5. Activate the workflow

---
Note on Implementation:
This project follows a low-code development approach. I designed the workflow architecture and data logic using n8n, while leveraging AI-assisted tools to optimize the JavaScript snippets for data formatting and report rendering. This allowed me to focus on the business logic and the actionability of the analytics insights.

---

*Built during internship — 2026*
