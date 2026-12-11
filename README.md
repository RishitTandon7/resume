# resume.rishit.site

Hosted resumes for Rishit Tandon.

- `files/` holds every PDF, named `Rishit-Tandon--Resume-<Role>--<Company>.pdf`
- `files/Rishit-Tandon--Resume.pdf` is the general resume, served at `resume.rishit.site/pdf` (root `/` is the folder landing page)
- Each tailored resume gets a rewrite in `vercel.json`: `/<company>` → `/files/<file>.pdf`
- `links.md` lists every live link

## Add a resume
1. Drop the PDF into `files/`
2. Add `{ "source": "/<company>", "destination": "/files/<file>.pdf" }` to `rewrites` in `vercel.json`
3. Add the link to `links.md`, commit, push. Vercel deploys in ~20s.
