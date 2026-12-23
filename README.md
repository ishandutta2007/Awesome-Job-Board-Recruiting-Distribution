# Awesome-Job-Board-Recruiting-Distribution

# Top Job Board & Recruiting Distribution Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Multi-Board Posting, Applicant Tracking & Self-Hosted Job Board Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Job Board & Recruiting Distribution**. These tools help employers publish job openings across multiple boards—Indeed, LinkedIn, niche sites—and capture applications into a pipeline, without manually re-entering the same job posting on every platform.

**Examples** include Indeed, LinkedIn Talent Solutions, ZipRecruiter, Greenhouse, Lever, Workable, JazzHR, Breezy HR, Ashby, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the WordPress plugin layer**, though enterprise multi-board distribution remains a commercial capability. **Rannx Job** is the most complete open-source artifact surfaced—a WordPress plugin that turns a site into a careers site with a built-in ATS: job postings, application forms, Kanban pipeline, interview scheduling, team roles, and CSV/XLSX export, all with no paid add-ons or external accounts . **Vakanssi** offers a similar WordPress ATS with a build-free React Kanban board, ICS calendar invites, and candidate data controls . **LlamaHire** provides both company careers and multi-employer job board modes . The gap versus SaaS is **native multi-board distribution**—Workable connects to 200+ boards , while open-source WordPress plugins publish to your own site and rely on Google Jobs structured data for discoverability .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Workable](https://www.workable.com/)**  
  **Broad recruiting engine with 200+ job board integrations**—publishes to free and paid boards and social sites worldwide; premium placements carry separate spend, and some routes require connected employer accounts . **Pricing**: public employee-band pricing; Enterprise at **$719/month** (unlimited active jobs subject to fair use) . **Best for**: teams wanting broad distribution breadth, sourcing depth, and visible pricing.

- **[Greenhouse](https://www.greenhouse.io/)**  
  **Structured hiring platform**—job board publishing built in; applications land directly in the pipeline with source tracking. Positioned for mid-market and enterprise companies wanting consistent interview kits and scorecards.

- **[Lever](https://www.lever.co/)**  
  **Talent acquisition suite combining ATS and CRM**—job distribution and candidate nurturing in one platform. Positioned for building talent pipelines alongside active applications.

- **[Ashby](https://www.ashbyhq.com/)**  
  **All-in-one recruiting platform**—ATS, scheduling, analytics, and sourcing with native job board posting. Positioned as a modern alternative to Greenhouse and Lever.

- **[JazzHR](https://www.jazzhr.com/)**  
  **Affordable ATS for small businesses**—job posting, candidate tracking, and interview scheduling without enterprise complexity.

- **[Breezy HR](https://breezy.hr/)**  
  **Visual recruiting pipeline**—drag-and-drop Kanban stages, video interviewing, and career site builder.

- **[ZipRecruiter](https://www.ziprecruiter.com/)**  
  **Job distribution marketplace**—posts to 100+ job sites and distributes to a large candidate network. Positioned for SMBs wanting broad reach without multiple board contracts.

- **[LinkedIn Talent Solutions](https://business.linkedin.com/talent-solutions)**  
  **Professional network job distribution**—job postings reach LinkedIn's member base; Apply Connect integrates applications into ATS pipelines.

- **[Indeed](https://www.indeed.com/)**  
  **The largest job board by traffic**—free and sponsored job postings; native integration with most ATS platforms for application flow.

## Open-Source GitHub Projects

- **[Rannx Job](https://wordpress.org/plugins/rannx-job/)**  
  **WordPress plugin that turns a site into a careers site with a built-in ATS**—everything included, no paid add-ons, license keys, or external accounts . **Job postings**: custom post type with categories, locations, and job types; `[rannx_jobs]` shortcode with keyword/category/location/type filters, pagination, and screen-reader announcements; filled and expired positions hidden from listings and stop accepting applications; **JobPosting structured data** for open positions . **Applications**: configurable form with conditional fields, privacy consent, duplicate prevention, and per-job limits; resume upload (PDF, DOC, DOCX) with content-signature check and random file names stored in a private folder outside the web root . **ATS pipeline**: statuses, ratings, read/unread, private notes, activity timeline, bulk actions, print view, filters, saved presets, and CSV/XLSX export including background exports with CSV formula-injection protection . **Interviews**: schedule with panelists, structured evaluations, and calendar view . **Job alerts**: `[rannx_job_alerts]` subscription form with honeypot/rate limit, daily alerts, one-click unsubscribe, and email log . **Team access**: Recruiter, Hiring Manager, and Interviewer roles with optional job/department/location scopes . **Privacy**: WordPress personal-data exporter/eraser, configurable retention, and option to delete all data on uninstall . **Best for**: organizations wanting a self-hosted WordPress careers site with a full ATS pipeline—accepting that distribution is to your own site and Google Jobs, not external boards.

- **[Vakanssi](https://wordpress.org/plugins/vakanssi/)**  
  **Complete applicant tracking system for WordPress**—branded job listings with Google-for-Jobs structured data, native application form, applications inbox with **configurable drag-and-drop pipeline board**, templated emails, and candidate data tools (export, erasure, scheduled retention), all on your own server with **no per-seat SaaS fees** . **Pipeline**: sortable, filterable inbox plus a build-free React Kanban board with candidate profile drawer; configurable stages; bulk move/delete . **Interviews**: schedule from the candidate record and send real `.ics` invites with no OAuth or connected account . **Application data**: export to CSV, print or save as PDF, edit details from the inbox . **Email**: templated confirmation/recruiter/rejection/offer emails with personalization tags and SMTP-compatible sender, logged and de-duplicated . **Data controls**: consent capture, WordPress core data export/erase integration with complete cascade, retention-purge cron, and audit log . **REST API**: `vakanssi/v1` with per-route permission checks . **Best for**: teams wanting a self-hosted WordPress ATS with a modern Kanban pipeline and ICS interview scheduling—accepting no native multi-board distribution.

- **[LlamaHire](https://wordpress.org/plugins/llamahire/)**  
  **Job publishing, careers page, and application management in WordPress**—use for one company's hiring or a **multi-employer job board** . **Publishing**: jobs with departments, physical/remote locations, employment details, salary ranges, deadlines, and organization info; careers page built with WordPress blocks and patterns (job search, filters, directory, job cards, featured jobs); open jobs appear in RSS feed and XML sitemaps; **JobPosting structured data** from the same saved fields; closed/expired jobs remain as historical pages without accepting applications . **Applications**: form on published jobs or as a block; phone/resume/cover letter fields configurable as required/optional/hidden; optional Turnstile or reCAPTCHA; searchable, filterable inbox with statuses, private notes, CSV export, and granular permissions . **Multi-employer mode**: email-verified employer registration, optional operator approval, frontend job submission/editing, "My Jobs" and "Employer Account" pages, employer workspace for applications to their own jobs, configurable active-listing limits and listing duration . **Best for**: organizations wanting a WordPress job board with both company-careers and multi-employer modes—accepting that distribution is site-native plus Google Jobs.

### Additional Strong Open-Source Options

- **Jobus** — WordPress plugin for job boards, recruitment portals, and hiring platforms—unlimited job postings, company profiles, verified badges, candidate profiles, employer/candidate dashboards, social login, messaging, application tracking, Elementor widgets, and Google Jobs schema . **Best for**: WordPress sites wanting a job board with employer and candidate dashboards—no ATS pipeline depth.
- **Jobs Portal** — WordPress plugin for job portals with separate candidate, recruiter, and admin panels—unlimited jobs, multiple recruiters, CV registration, search/filter, and admin dashboard . **Best for**: WordPress job boards needing multi-recruiter support—simpler ATS than Rannx Job or Vakanssi.
- **Workeera** — WordPress plugin with AI applicant match scoring, resume parsing, candidate resume builder, front-end dashboards, and custom database tables . **AI add-ons require an API key** from the Workeera AI service . **Best for**: WordPress job boards wanting AI-assisted screening—accepting external AI service dependency.
- **Humera Job Board** — Lightweight WordPress job board with custom post type, search form, customizable application form with CV upload, employer dashboard, email notifications, and PDF applications . **Best for**: simple WordPress job listings with email-based applications—no ATS pipeline.
- **SeekTalent** — Local-first recruiter workbench (AGPL-3.0) with CLI and local browser UI—turns a job title, description, and sourcing notes into a deterministic multi-round shortlist using requirement extraction, CTS retrieval, per-resume scoring, reflection, and finalization . **Best for**: recruiters wanting local-first, agent-assisted sourcing—not a job board distribution platform.

**Frameworks for building custom systems**: For **a self-hosted WordPress careers site with a full ATS pipeline**, **Rannx Job** provides job postings, application forms, Kanban pipeline, interview scheduling, and CSV/XLSX export with no paid add-ons . For **a modern Kanban board with ICS interview invites**, **Vakanssi** offers a build-free React pipeline and `.ics` calendar integration . For **a multi-employer job board on WordPress**, **LlamaHire** provides employer registration, frontend job submission, and operator approval . **No open-source project provides native multi-board distribution** to Indeed, LinkedIn, or ZipRecruiter—that requires commercial ATS platforms like Workable (200+ boards)  or Greenhouse. Open-source gives you the careers site and ATS; commercial SaaS gives you the distribution network.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source job boards distribute to your own site, not external boards**: **Rannx Job**, **Vakanssi**, and **LlamaHire** publish to your WordPress site with **Google Jobs structured data** for discoverability . **None provide native multi-board posting** to Indeed, LinkedIn, or ZipRecruiter—that is a commercial ATS capability (Workable: 200+ boards) .
- **WordPress plugins require WordPress operations**: Hosting, updates, security patching, and plugin conflicts are your responsibility. **Rannx Job** requires a writable folder outside the web root for private resume storage—or encrypted fallback inside `wp-content/uploads/` . **Vakanssi** requires PHP 8.0+ and MySQL 8.0+ .
- **Resume privacy varies by plugin**: **Rannx Job** stores resumes in a private folder outside the public web root with random file names . **Workeera** copies CVs into a private `application-files` folder with per-application snapshots . **Vakanssi** verifies CV uploads by magic bytes and uses owner-only permissions . Verify privacy controls before collecting candidate data.
- **AI features in Workeera require an external API key**: The AI add-ons connect to the **Workeera AI service**—create an account at Hiremium and paste the API key into settings . Do not assume offline AI capability.
- **SeekTalent is not a job board**: It is a **local-first recruiter workbench** for sourcing and shortlisting—not a platform for publishing jobs to boards .

---

**Made for recruiters, HR teams, and developers evaluating job board distribution and self-hosted ATS infrastructure.**  
Let's make recruiting distribution choices more open, distribution-aware, and honestly scoped.
