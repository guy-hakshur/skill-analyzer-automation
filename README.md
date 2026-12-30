# The Skill Analyzer — Automated AI Career & Skill-Gap Pipeline

An end-to-end automated workflow built in **Make.com** (as part of Place-IL's AI First Talent program) that scrapes real tech job postings, compares them against a candidate's CV using **Google Gemini AI**, updates a structured learning tracker, and sends a weekly HTML focus digest.

![Workflow Architecture](Screenshot%202026-12-30%20205926.png)

## Architecture & Flow
1. **Automated Job Ingestion & Filtering:** Iterates over 12 tech companies via the **Greenhouse Public REST API**, filters for relevant Junior / Student / Intern engineering roles, fetches full job descriptions, and aggregates them into a single payload.
2. **AI Skill Extraction & Gap Analysis:** Sends the aggregated job descriptions alongside the candidate's resume to **Google Gemini API** (`gemini-3.5-flash-lite`) using structured JSON output to extract high-frequency technical skills, identify the top 3 skill gaps, and generate a mini-syllabus, portfolio project idea, and weekly task.
3. **Knowledge Base & Automated Digest:** Uses a Router to branch outputs in parallel — logging each identified skill as a structured row in **Google Sheets** (with status tracking) and sending a formatted HTML weekly digest via **Gmail**.

## Tech Stack
* **Automation & Integration:** Make.com (HTTP Requests, JSON Parsing, Nested Iterators, Filters, Text Aggregator, Router)
* **AI Model:** Google Gemini API (Structured JSON Output, Prompt Engineering)
* **Data & Alerts:** Greenhouse Public API, Google Sheets, Gmail (Raw HTML)

## Files
* `Skill Analyzer - Quest 1.blueprint.json` — Exported Make.com scenario blueprint (credentials stripped; ready to import).
* `Screenshot 2026-12-30 205926.png` — Visual overview of the end-to-end scenario.
