# Yellavu — AI-Powered Finance Automation

> **Smarter Finance. Faster Decisions.**

---

## 🏢 About Yellavu

Yellavu is an AI-powered finance automation and analytics consulting business. We help startups, SMEs, and finance teams automate reporting, build intelligent dashboards, deploy AI agents, and transform manual finance operations into smart, automated workflows.

**Founded by:** Ashwin  
**Model:** Zero-investment consulting + automation business  
**Stack:** Python · Power BI · SQL · AI Agents · Excel Automation  

---

## 📁 Project Structure

```
yellavu/
│
├── index.html          ← Main website (single-page)
├── README.md           ← This file
├── ROADMAP.md          ← Full website & business roadmap
│
├── assets/             ← (Create this folder later)
│   ├── images/         ← Logo, screenshots, portfolio images
│   ├── css/            ← If you split styles out later
│   └── js/             ← If you split scripts out later
│
├── portfolio/          ← (Create this folder later)
│   ├── dashboard-1/    ← Power BI project screenshots
│   ├── automation-1/   ← Python automation demos
│   └── ai-agent-1/     ← AI workflow demos
│
└── blog/               ← (Create this folder later)
    └── posts/          ← Markdown blog posts
```

---

## 🚀 Quick Start — Getting the Site Live

### Prerequisites
- A GitHub account
- Git installed on your PC (optional — you can use GitHub's web UI)

### Step 1 — Push to GitHub
Your repo: `https://github.com/ashwin-fintech/ashwin-fintech.git`

```bash
# If using Git on your PC:
git clone https://github.com/ashwin-fintech/ashwin-fintech.git
cd ashwin-fintech

# Copy all files from D:\yellavu\ into this folder
# Then:
git add .
git commit -m "Add Yellavu website v1.0"
git push origin main
```

Or simply upload files via GitHub web UI:
1. Go to your repo → **Add file → Upload files**
2. Drag and drop all files from `D:\yellavu\`
3. Commit changes

### Step 2 — Enable GitHub Pages
1. Repo → **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** | Folder: **/ (root)**
4. Save → wait 2-3 minutes

### Step 3 — Live URL
```
https://ashwin-fintech.github.io/ashwin-fintech/
```

---

## 🛠️ Tech Stack

| Layer        | Technology              |
|--------------|-------------------------|
| Frontend     | HTML5, CSS3, JavaScript |
| Fonts        | Syne (display), DM Sans (body) — Google Fonts |
| Hosting      | GitHub Pages (free)     |
| Contact Form | Formspree (free tier)   |
| Analytics    | Google Analytics (add later) |
| Domain       | yellavu.in (buy when ready, ~₹800/yr) |

---

## 📋 Sections in the Website

| Section         | Purpose                                      |
|-----------------|----------------------------------------------|
| Navigation      | Fixed top bar with smooth scroll links       |
| Hero            | Headline, subtext, CTA buttons, key stats    |
| Services        | 6 service cards (Finance, AI, Power BI, etc) |
| Why Yellavu     | Differentiators + animated terminal demo     |
| Process         | 6-step client workflow                       |
| Pricing         | 3 tiers (Starter, Growth, Retainer)          |
| Contact Form    | Lead capture form (Formspree integration)    |
| Footer          | Logo, links, copyright                       |

---

## 🎨 Brand Guidelines

| Element        | Value                          |
|----------------|--------------------------------|
| Primary Color  | `#00E5FF` (Electric Cyan)      |
| Background     | `#050A14` (Deep Navy Black)    |
| Text           | `#F0F4FF` (Off White)          |
| Muted Text     | `#7A8BA8` (Steel Blue)         |
| Display Font   | Syne (800 weight for headings) |
| Body Font      | DM Sans (300/400 weight)       |
| Tagline        | Smarter Finance. Faster Decisions. |

---

## 📞 Contact Form Setup (Formspree)

1. Sign up free at [formspree.io](https://formspree.io)
2. Create a new form → copy the endpoint
3. In `index.html`, find:
   ```html
   <form class="contact-form" onsubmit="handleSubmit(event)">
   ```
4. Replace with:
   ```html
   <form class="contact-form" action="https://formspree.io/f/YOUR_ID" method="POST">
   ```
5. Push the update to GitHub

---

## 📊 Google Analytics Setup (Phase 2)

1. Create a GA4 property at [analytics.google.com](https://analytics.google.com)
2. Get your Measurement ID (format: `G-XXXXXXXXXX`)
3. Add before `</head>` in index.html:
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

---

## 🔗 Important Links

| Resource              | URL                                                    |
|-----------------------|--------------------------------------------------------|
| GitHub Repo           | https://github.com/ashwin-fintech/ashwin-fintech       |
| Live Website          | https://ashwin-fintech.github.io/ashwin-fintech/       |
| LinkedIn              | (Add your LinkedIn URL here)                           |
| Formspree Dashboard   | https://formspree.io/forms                             |

---

## 📝 License

This project and all its contents are proprietary to Yellavu.  
© 2025 Yellavu. All rights reserved.
