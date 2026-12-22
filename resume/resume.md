# Resume

LaTeX source of my resume ([resume.tex](resume.tex)), originally replicated from a Google Docs version. The compiled PDF is served by the site at [junseo-yang.github.io/Junseo-Yang-Resume.pdf](https://junseo-yang.github.io/Junseo-Yang-Resume.pdf) and linked from the navbar.

Build with [Tectonic](https://tectonic-typesetting.github.io/) from the repo root, then commit the updated PDF and deploy:

```sh
npm run build:resume   # writes public/Junseo-Yang-Resume.pdf
npm run deploy
```

## Software engineer resume best practices (2026)

Researched December 2026.

### Format

- **Single column.** Multi-column layouts, tables, and graphics are a leading cause of resumes parsing into garbage inside an ATS.
- **Standard fonts at 10pt or larger** (Calibri, Arial, Garamond).
- **Standard section headings:** Education, Experience, Skills, Projects. Don't use creative names like "My Journey".
- **No icons, photos, skill bars, or headers/footers.** Icons get parsed as garbage, and some parsers drop text in headers/footers. Use narrow margins (0.5in) instead.
- **One page** under 7-10 years of experience. Two pages only for senior/staff/principal roles.
- **Submit a PDF with selectable text**, named `Firstname-Lastname-Resume.pdf`.
- **Plain-text test:** copy the PDF text into a plain text editor. If it reads in order and nothing is missing or garbled, it will parse.

### Section order

- Contact info: name, city/province, email, LinkedIn, and GitHub. Show the actual link addresses (e.g. `github.com/user`), since printed copies and some parsers lose hidden hyperlinks.
- Summary (optional): 2-3 specific sentences. Skip it rather than write filler like "passionate, results-driven".
- Education first if you are still in school or have less than ~3 years of experience. Otherwise put it after Experience.
- Experience in reverse chronological order.
- Skills.
- Projects: at most 3, each with a link and 1-2 bullets.

### Bullets

- **Formula:** action verb + what you did + system/scope + measurable result.
  - Weak: "Worked on backend services to improve performance."
  - Strong: "Cut p99 latency on the checkout API from 840ms to 210ms by replacing N+1 queries with batched loads, across a service handling 12M requests/day."
- **Put numbers in at least 50-60% of bullets:** time saved, latency, scale, revenue, users, uptime. Only about half of candidates quantify, so this is an easy edge.
- **Lead each role with its strongest bullet,** not its earliest. Reverse chronological order applies to jobs, not to the bullets inside a job.
- **Cut baseline-competence bullets** such as "Wrote unit tests", "Used Git", or "Attended standups".
- **Use bold sparingly.** Bolding everything dilutes the scan.

### Skills

- 10-16 items, grouped by category (Languages / Frameworks / Data & DevOps / Tools).
- Only list skills you can answer interview questions about.
- Leave out trivial tools (Git, JIRA, Slack). Be specific about cloud services: "AWS (RDS, Lambda, S3)" rather than just "AWS".

### Keywords and ATS

- The "75% of resumes are auto-rejected by ATS" claim is a myth with no documented research behind it. Most ATS rank and sort resumes; few reject automatically.
- Mirror the job posting honestly. A keyword should appear in Skills and in a bullet that shows you used it. Don't keyword-stuff or use hidden white text.
- Spell out abbreviations at least once (e.g. Amazon Web Services (AWS)).
- **Tailor each application:** note the top 5 keywords in the job posting, make sure they appear in your top bullets and Skills, and reorder Skills so the posting's stack comes first. gitgood.dev calls tailoring the single highest-leverage move.

### New in 2026

- **AI claims must be specific.** "Built RAG pipeline with OpenAI embeddings + pgvector serving 10k queries/day" works. A bare "AI" or "GenAI" reads as suspicious.
- **AI use on the job is normal.** Mention it concretely if relevant, and don't oversell it.
- **Open-source contributions count more than before.** Even small PRs to well-known projects help.
- **Recruiter time:** a first scan takes about 11 seconds. If you pass it, the total review is about 1.5 minutes. Make the top third of the page scannable, and make the rest hold up to a closer read.

### What to cut

- Coursework and GPA once you have experience. Coursework only helps new grads.
- Hobbies, self-rated skills, and standalone soft-skill bullets ("Excellent communicator").
- Tutorial-style projects (todo apps, weather apps) and abandoned projects.

### Final checklist

- [ ] One page, single column, standard fonts and headings
- [ ] PDF passes the plain-text copy test
- [ ] Most recent role on top; each role leads with its strongest bullet
- [ ] At least half the bullets carry a number
- [ ] Skills grouped, 10-16 items, tailored to the job posting
- [ ] Contact links show actual addresses
- [ ] No typos (read it backwards, then have someone skim it for 10 seconds and summarize you)

## Sources

- [Tech Interview Handbook - Writing your résumé](https://www.techinterviewhandbook.org/resume/) (updated Dec 2026)
- [gitgood.dev - How to Write a Software Engineer Resume That Gets Interviews (2026)](https://gitgood.dev/blog/software-engineer-resume-that-gets-interviews-2026)
- [Standout - How to Write a Software Engineer Resume in 2026](https://standout.work/blog/how-to-write-a-software-engineer-resume-in-2026). Cites a Nov 2025 study based on interviews with 25 recruiters, via [The AI Journal](https://aijourn.com/how-applicant-tracking-systems-actually-handle-resumes-findings-from-25-recruiter-interviews/).
- [Jake's Resume](https://github.com/jakegut/resume) - widely used LaTeX SWE resume template (layout reference)

gitgood.dev and Standout sell job-search services, and some of their statistics are second-hand. The advice still largely agrees across all sources.
