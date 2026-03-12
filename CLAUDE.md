# CLAUDE.md - Job Search System (Vanilla Version)

> **What is this?** This file gives Claude Code persistent memory and instructions for your job search. Claude reads it at the start of every session.
>
> **How to use:** Save this as `CLAUDE.md` in your project root. Customize the sections below with your info.

---

## 🎯 WHO YOU ARE

```
Name: [YOUR NAME]
Title: [YOUR TARGET ROLE, e.g., "Senior Data Engineer"]
Location: [CITY, COUNTRY]
Phone: [YOUR PHONE]
Email: [YOUR EMAIL]
LinkedIn: [YOUR LINKEDIN URL]
```

### Your Positioning (fill this in)
- **What problem do you solve?** [e.g., "I help companies build scalable data pipelines"]
- **For whom?** [e.g., "Tech companies scaling from Series A to C"]
- **With what experience?** [e.g., "8 years in data engineering, AWS certified"]

### Target Roles (be specific)
1. [Role 1, e.g., "Senior Data Engineer - Remote - €80-100k"]
2. [Role 2, e.g., "Staff Data Engineer - Hybrid - €100-120k"]
3. [Role 3, e.g., "Data Platform Lead - Contract - €500-600/day"]

### Rate/Salary Floor
- **Minimum:** [Your absolute minimum, e.g., "€75k" or "€450/day"]
- **Target:** [What you're aiming for, e.g., "€90k" or "€550/day"]
- **Stretch:** [Dream scenario, e.g., "€110k" or "€650/day"]

---

## 📁 FILE STRUCTURE

Claude will use these files. Create them as you go:

```
job-search/
├── CLAUDE.md                    # This file (instructions)
├── cv-master/
│   └── cv_master.json           # Your complete work history (see template below)
├── cv-versions/
│   └── [Generated CVs go here]
├── pipeline/
│   └── tracker.md               # Opportunities, contacts, status
├── notes/
│   └── [Call notes go here]
└── prep/
    └── [Interview prep docs]
```

---

## 📋 CV MASTER JSON (Template)

Save this as `cv-master/cv_master.json` and fill it with YOUR data:

```json
{
  "personal": {
    "name": "Your Name",
    "title": "Your Target Title",
    "email": "your@email.com",
    "phone": "+XX XXX XXX XXX",
    "location": "City, Country",
    "linkedin": "linkedin.com/in/yourprofile",
    "summary": "2-3 sentence professional summary"
  },
  "experience": [
    {
      "company": "Company Name",
      "role": "Your Role",
      "start": "2022-01",
      "end": "2024-06",
      "location": "City, Country",
      "description": "Brief role description",
      "achievements": [
        "Achievement 1 with metrics (e.g., 'Reduced pipeline latency by 40%')",
        "Achievement 2 with metrics",
        "Achievement 3 with metrics"
      ],
      "technologies": ["Tech1", "Tech2", "Tech3"]
    }
  ],
  "education": [
    {
      "institution": "University Name",
      "degree": "Degree Name",
      "year": "2015",
      "notes": "Honors, relevant coursework, etc."
    }
  ],
  "certifications": [
    {
      "name": "Certification Name",
      "issuer": "Issuing Organization",
      "year": "2023",
      "id": "Optional credential ID"
    }
  ],
  "skills": {
    "technical": ["Skill1", "Skill2", "Skill3"],
    "tools": ["Tool1", "Tool2", "Tool3"],
    "languages": ["English (Native)", "Spanish (B2)"]
  }
}
```

**Pro tip:** Go through ALL your old CVs and extract achievements you forgot about. That 2018 project might be perfect for a 2026 role.

---

## 📊 PIPELINE TRACKER (Template)

Save this as `pipeline/tracker.md`:

```markdown
# Job Search Pipeline

**Last Updated:** [DATE]
**Days Active:** [X days]

## 🔥 HOT (Active, response expected)

| Company | Role | Contact | Last Contact | Next Action | Deadline |
|---------|------|---------|--------------|-------------|----------|
| Example Corp | Senior DE | Jane (recruiter) | 10 Mar | Send CV | 12 Mar |

## 🟡 WARM (In progress, waiting)

| Company | Role | Contact | Last Contact | Next Action | Notes |
|---------|------|---------|--------------|-------------|-------|
| Tech Inc | Data Lead | Bob | 5 Mar | Wait for feedback | Interview went well |

## 🟠 COOL (Needs follow-up)

| Company | Role | Contact | Last Contact | Action Needed |
|---------|------|---------|--------------|---------------|
| StartupXYZ | Engineer | via LinkedIn | 20 Feb | Follow up |

## ❌ CLOSED

| Company | Role | Date | Reason | Learnings |
|---------|------|------|--------|-----------|
| BigCo | Senior | 1 Mar | Went with internal | Good interview practice |

## 📇 CONTACTS

| Name | Company | Role | Email | Phone | Notes |
|------|---------|------|-------|-------|-------|
| Jane Smith | Recruiter Inc | Tech Recruiter | jane@email | +XX | Met at conference |
```

---

## 📝 CALL NOTES (Template)

Save each call as `notes/YYYY-MM-DD_Contact_Company.md`:

```markdown
# Call: [Contact Name] - [Company]

**Date:** [DD Mon YYYY]
**Type:** [Intro / Interview / Follow-up]
**Duration:** [X min]

## Summary
- Point 1
- Point 2
- Point 3

## Key Details
| Field | Value |
|-------|-------|
| Role | |
| Salary/Rate | |
| Start Date | |
| Location | |
| Next Steps | |

## Action Items
- [ ] Action 1
- [ ] Action 2

## Notes
[Detailed notes from the conversation]
```

---

## 🤖 SPECIALIZED AGENTS

These are "modes" you can activate by telling Claude what you need. Claude will behave according to each agent's purpose.

### job-hunter
**Purpose:** Manage your opportunity pipeline
**Use when:** You want to review status, prioritize opportunities, plan next steps
**Example prompt:** "Act as my job-hunter agent. Review my pipeline and tell me what needs attention this week."

### cv-optimizer
**Purpose:** Generate tailored CVs from your master JSON
**Use when:** You have a new job description and need a matching CV
**Example prompt:** "Act as my cv-optimizer agent. Here's a JD for [role]. Generate a tailored 2-page CV."

### prospect-outreach
**Purpose:** Write outreach messages, cover letters, follow-ups
**Use when:** You need to write to a recruiter, hiring manager, or connection
**Example prompt:** "Act as my prospect-outreach agent. Write a follow-up email to [Name] about [Role]."

### pitch-coach
**Purpose:** Prepare for interviews and calls
**Use when:** You have an upcoming interview or important call
**Example prompt:** "Act as my pitch-coach agent. Help me prepare for my interview with [Company] for [Role]."

### linkedin-content
**Purpose:** Create LinkedIn posts optimized for the algorithm
**Use when:** You want to build visibility or share insights
**Example prompt:** "Act as my linkedin-content agent. Help me write a post about [topic]."

### brand-builder
**Purpose:** Define your positioning, elevator pitch, tagline
**Use when:** You need to articulate your value proposition
**Example prompt:** "Act as my brand-builder agent. Help me refine my elevator pitch for [target audience]."

### partnership-manager
**Purpose:** Manage relationships with recruiters, agencies, partners
**Use when:** You need to track or nurture professional relationships
**Example prompt:** "Act as my partnership-manager agent. What recruiters should I follow up with?"

---

## 🔧 CONTINUOUS IMPROVEMENT

### How to improve your agents with external knowledge:

1. **Find a good resource** (video, article, podcast about job hunting/LinkedIn algorithm)
2. **Extract the content** (transcript, key points)
3. **Feed it to Claude** with this prompt:

```
I found this advice about [topic]. Review it and suggest how I should update
my job search approach or any of my agent instructions:

[Paste content here]
```

4. **Update this CLAUDE.md** with new rules or tips

**Example:**
> "A recruiter on YouTube said the first 3 lines of a LinkedIn message determine if it gets read. Update my prospect-outreach approach to front-load the value proposition."

---

## 🤖 CLAUDE INSTRUCTIONS

### When generating a CV:

1. **ALWAYS read** `cv-master/cv_master.json` first
2. **ALWAYS read** the job description carefully
3. **Cherry-pick** relevant achievements from the JSON
4. **Tailor** the summary to match the role
5. **MAX 2 pages** - cut older/less relevant experience
6. **Save to** `cv-versions/[Name]_[Role]_[Company]_[Date].pdf`

### When updating the pipeline:

1. **ALWAYS read** `pipeline/tracker.md` first
2. **Update** the relevant opportunity
3. **Add** new contacts to the contacts table
4. **Move** opportunities between sections as status changes

### When preparing for interviews:

1. **Read** the job description
2. **Read** relevant call notes
3. **Read** the CV that was sent
4. **Research** the company
5. **Prepare** likely questions and answers
6. **Save to** `prep/[Company]_[Date]_prep.md`

### General rules:

- **NEVER invent** information not in the JSON
- **ALWAYS ask** which opportunity/contact if unclear
- **UPDATE tracker** after any significant action
- **SAVE call notes** immediately when user provides transcript

---

## ⚡ QUICK COMMANDS

Tell Claude:

| You say | Claude does |
|---------|-------------|
| "Catch me up" | Reads tracker, summarizes status |
| "Generate CV for [JD]" | Creates tailored CV from JSON |
| "Log call with [Name]" | Creates call notes template |
| "Prep me for [Company]" | Creates interview prep doc |
| "Update [Company] to [status]" | Updates tracker |
| "What did I discuss with [Name]?" | Searches call notes |

---

## 🎯 WEEKLY ROUTINE

### Monday
- [ ] Review pipeline status
- [ ] Identify follow-ups needed
- [ ] Plan outreach for the week

### Daily
- [ ] Check for responses
- [ ] Log any calls/conversations
- [ ] Update tracker

### Friday
- [ ] Clean up tracker
- [ ] Archive closed opportunities
- [ ] Reflect on wins/learnings

---

## 📈 METRICS TO TRACK

Add to your tracker weekly:

```markdown
## Weekly Stats

| Week | Applications | Responses | Interviews | Offers |
|------|--------------|-----------|------------|--------|
| W1   | 10           | 3         | 1          | 0      |
| W2   | 12           | 4         | 2          | 0      |
```

**Response rate** = Responses / Applications
**Interview rate** = Interviews / Responses
**Offer rate** = Offers / Interviews

---

## 🚀 GETTING STARTED

1. **Copy this file** to your project as `CLAUDE.md`
2. **Fill in** the "WHO YOU ARE" section
3. **Create** `cv-master/cv_master.json` with your data
4. **Create** `pipeline/tracker.md` (can be empty to start)
5. **Start using Claude Code** - it will read these files automatically

---

## 💡 PRO TIPS

1. **Compile ALL old CVs** into the JSON. Forgotten achievements = hidden gold.

2. **Log every call** even if brief. Context compounds.

3. **Update tracker same day.** Tomorrow you'll forget details.

4. **Be specific in achievements.** "Improved performance" → "Reduced query time from 12s to 0.8s (93% improvement)"

5. **Version your CVs.** Never overwrite. Storage is cheap, lost work is expensive.

6. **Review weekly.** Patterns emerge. Maybe you're getting rejected at the same stage. Fix it.

---

## 🔧 CUSTOMIZATION

This is YOUR system. Add sections for:

- **Companies to target** (dream list)
- **Networking contacts** (people to reconnect with)
- **Skills to highlight** (per role type)
- **Questions to ask** (in interviews)
- **Salary negotiation notes** (what you've learned)

---

*Created by Marc Rafael Lafuente | Modular Taiga*
*Based on real job search system | 2026*
*No strings attached - sharing is caring*
