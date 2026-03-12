# Claude Code Job Search Template

> Use Claude Code (a coding tool) as an intelligent CRM for your job search.

![Architecture](architecture.gif)

## What is this?

A ready-to-use `CLAUDE.md` template that turns Claude Code into a job search system with:

- **CV Master JSON** - Your entire work history in one structured file
- **Pipeline Tracker** - Track opportunities, contacts, next steps
- **Call Notes** - Document every recruiter conversation
- **7 Specialized Agents** - Modes for different tasks

## The Agents

| Agent | Purpose |
|-------|---------|
| `job-hunter` | Manage your opportunity pipeline |
| `cv-optimizer` | Generate tailored CVs in minutes |
| `prospect-outreach` | Write outreach messages, cover letters |
| `pitch-coach` | Prepare for interviews |
| `linkedin-content` | Create optimized LinkedIn posts |
| `brand-builder` | Define your positioning, elevator pitch |
| `partnership-manager` | Manage recruiter relationships |

## Quick Start

1. Install [Claude Code](https://claude.ai/code)
2. Create a folder for your job search
3. Copy `CLAUDE.md` to that folder
4. Fill in the "WHO YOU ARE" section
5. Create your `cv-master/cv_master.json` using the template inside
6. Start using Claude Code

## Why this works

Claude Code was built for developers to manage code. But job searching IS a workflow problem:

- **Tracking** (opportunities, contacts)
- **Versioning** (CVs, cover letters)
- **Prioritization** (what needs attention)
- **Context management** (remembering conversations)

This template gives Claude the external memory and instructions it needs to help you systematically.

## The trick: External Memory

Vanilla Claude starts every conversation "from zero". This template solves that with artifacts:

```
job-search/
├── CLAUDE.md              # Instructions (Claude reads this first)
├── cv-master/
│   └── cv_master.json     # Your complete work history
├── pipeline/
│   └── tracker.md         # All opportunities
└── notes/
    └── [call notes]       # Conversation context
```

Claude reads these files at the start of each session and knows exactly where you stand.

## Continuous Improvement

Every time a recruiter or career guru shares tips about the algorithm, you can:

1. Extract the content
2. Feed it to Claude
3. Update your agents

The system gets smarter over time.

## License

MIT - Do whatever you want with it.

## Credits

Created by [Marc Rafael Lafuente](https://www.linkedin.com/in/marcrafaellafuente/) at [Modular Taiga](https://modulartaiga.com)

Sharing is caring. Good luck with the hunt! 🎯
