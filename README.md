# resume.rishit.site

Every resume gets its own frosted folder page.

- `resume.rishit.site` → general resume (`general` entry)
- `resume.rishit.site/<slug>` → tailored resume (e.g. `/dgs`)
- PDFs live in `files/`, named `Rishit-Tandon--Resume-<Role>--<Company>.pdf`
- `resumes.json` maps slug → file, role, company, updated

## Add a resume
1. Drop the PDF into `files/`
2. Add an entry to `resumes.json`:
   ```json
   "dgs": { "file": "Rishit-Tandon--Resume-Analyst--DGS.pdf", "role": "Analyst", "company": "DGS", "updated": "Dec 2026" }
   ```
3. Add the link to `links.md`, commit, push.

Folder animation adapted from "Frosted Folder Lookbook" by Kedhareswer Naidu (MIT).
