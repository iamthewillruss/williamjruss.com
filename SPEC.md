# williamjruss.com — Personal Site Spec (v1)

*2026-07-09. A quick, high-quality personal one-pager for Will Russ. Independent of the Summitline repo by design — this folder is its own git repository.*

## Purpose & audience

Dual audience: hiring managers/recruiters checking out an ML/DS candidate, and anyone following a link from LinkedIn/GitHub. The site should read as a calm, credible engineer's page — not a marketing site (Summitline covers that).

## Stack & structure

- Plain HTML/CSS. No framework, no build step. Minimal or zero JS (a tiny bit for nothing more than, say, current-year in footer is acceptable; prefer none).
- Files: `index.html`, `styles.css`, `favicon` (simple monogram SVG is fine), `images/` (headshot), `CNAME` (containing `williamjruss.com`), `README.md` (deploy instructions), `.gitignore`.
- Responsive, mobile-first. Support light and dark via `prefers-color-scheme`.
- Accessibility: semantic landmarks, alt text, focus states, WCAG-viable contrast.
- SEO: `<title>`, meta description, canonical `https://williamjruss.com/`, OG tags, and Person JSON-LD (name, jobTitle "Machine Learning Engineer & Data Scientist", alumniOf Georgia Tech + VCU, url, sameAs → GitHub/LinkedIn/Summitline).

## Content (single page)

**Source material — read these before writing copy:**
- `D:\summitline\linkedin-profile.md` — drafted bio voice; the About section opener is the approved self-description.
- `D:\career\resume\resume-ml-master.md` (or the resume master file found under `D:\career\`) — verify every factual claim (years, employers, numbers) against it. Do not state an employer's name unless it appears there.
- Headshot: copy `D:\summitline\summitline-solutions.com\client\public\images\will-headshot.jpg` into `images/`.

**Sections:**
1. **Hero** — Name (Will Russ), one-line role ("Machine learning engineer & data scientist in Richmond, VA"), the bio paragraph built from: "I design experiments, analytics, and AI systems that turn promising ideas into practical results." + 1–2 supporting sentences (decade of designed experiments and production ML for Fortune 500 R&D teams; Georgia Tech MS in CS/ML). Headshot. Link row: GitHub, LinkedIn, Summitline Solutions (https://summitline-solutions.com), Email (williamjruss@gmail.com).
2. **Selected work** — 4–6 short entries, each a bold title + 1–2 sentences, drawn from the resume. Include: Cortex Life (production ML platform — nightly champion/challenger retraining via MLflow, SHAP explanations, LLM document extraction; link to https://summitline-solutions.com/work); the legacy-Fortran-to-modern-C++ numerical engine rewrite (1,000×+ speedup — verify figure in resume); the decade of designed consumer experiments / segmentation / portfolio optimization for Fortune 500 R&D; teaching (25+ short courses on ML, experimental design, and consumer research — verify count); any talks/publications listed in the resume.
3. **Now** — 2 sentences: running Summitline Solutions (AI readiness, evaluation, analytics, custom software for Richmond-area businesses) and building in public with Cortex Life.
4. **Footer** — email, GitHub, LinkedIn, © year.

**Link handling:** find Will's GitHub username (try `git config --global user.name`/`user.email`, `gh api user` if gh is authenticated, or grep career files for github.com). Same for a LinkedIn URL. If either cannot be verified, insert `TODO-GITHUB-URL` / `TODO-LINKEDIN-URL` placeholders and flag them prominently in your final report — do not guess a URL.

## Voice rules (hard requirements)

- First person, plain, confident, concrete. No hype words, no "passionate," no "leveraging."
- No explicit comparisons to competitors or other people — positive capability statements only.
- Every number must come from the resume file; if it can't be verified there, leave it out.

## Design quality

Invoke the frontend-design skill before writing the page. Aim for a distinctive, restrained personal-site aesthetic — strong typography, generous whitespace, one accent color, no generic template look. This is one page; make it feel considered. It should NOT mimic Summitline's branding (independent identity), though it links there.

## Git & deploy

- `git init` in this folder; sensible commits as you go (this is a fresh personal repo, commits are expected). Author info: use existing global git config.
- Do **NOT** create a GitHub repository or push anywhere — the content needs Will's review before it goes public.
- `README.md` must contain exact next steps: create GitHub repo `williamjruss.com` (public), push, enable Pages (deploy from branch, root), then at Porkbun add DNS: four A records on the apex → 185.199.108.153 / 185.199.109.153 / 185.199.110.153 / 185.199.111.153, plus `www` CNAME → `<username>.github.io`, and enable "Enforce HTTPS" in Pages settings once the cert issues. Include how to verify.

## Verification

Open the page locally (file:// or a quick `python -m http.server`) and confirm: renders correctly at mobile/desktop widths, dark and light schemes, all links resolve (or are flagged TODOs), HTML validates (no unclosed tags), headshot loads. Report files created, any TODO placeholders, and screenshots if browser tooling is available.
