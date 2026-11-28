# AI Usage & Collaborative Engineering Report

**Assignment:** Assignment 4 – Personal Web Application  
**Student Name:** Talha Meraj  
**Student ID:** 202436920  

---

## 1. Mandatory Declaration

> I declare that this report and the attached evidence document all of my AI use in this assignment, with complete and unedited conversations, and that I understand and can explain all the code I submitted. I understand that undeclared AI use or a false declaration will be treated as plagiarism according to KFUPM regulations.

**Student Name:** Talha Meraj  
**Student ID:** 202436920  
**Date:** November 28, 2026  
**Signature:** *Talha Meraj*  

---

## 2. AI Usage Log

| ID | Tool (model) | Date | Purpose | Files affected | What you changed and how you verified it |
|:---|:---|:---|:---|:---|:---|
| **C01** | Antigravity IDE (Gemini 4 Hydrogen) | 27-Nov-2026 | Web3Forms Integration and GitHub Pages live Deployment assistance | .gitignore, src/components/sections/Contact.jsx, src/data/projectsData.js, src/components/sections/ProjectCard.jsx, src/components/sections/ProjectModal.jsx, src/components/sections/Projects.module.css, src/components/sections/About.jsx, .github/workflows/deploy.yml, README.md, docs/technical-documentation.md, docs/ai-usage-report.md | AI guided me on how to integrate the API and deploy the website on github pages. I followed its instructions and integrated the API and deployed the webpage|
| **C02** | ChatGPT (ChatGPT 6.2 Sol) | 28-Nov-2026 | Slides Generation | presentation/slides.pptx | ChatGPT generated the initial slide deck for me which i modified and made changes to before using it for presenting|
| **A01** | ChatGPT (ChatGPT 6.2 Sol) | 28-Nov-2026 | Initial Generated Slides | presentation/slides.pptx | ChatGPT generated these initial slides|


---

## 3. Tools Used & Use Cases

Two AI tools were used during Assignment 4 for engineering, deployment, and presentation preparation:

1. **Antigravity IDE (Gemini 4 Hydrogen):**
   - **Web3Forms Integration & Secret Handling:** Guided wiring [Contact.jsx](src/components/sections/Contact.jsx) to the Web3Forms API using `import.meta.env.VITE_WEB3FORMS_ACCESS_KEY` and securing `.env.local` and AI evidence files in `.gitignore`.
   - **GitHub Pages Deployment Setup:** Created the GitHub Actions workflow (`.github/workflows/deploy.yml` in the `portfolio` deployment repo) and diagnosed subpath asset resolution issues.
   - **Debugging & UI Polish:** Identified and fixed empty `repoUrl` link rendering in `ProjectCard.jsx` and `ProjectModal.jsx`, and diagnosed the mobile search bar vertical gap in `Projects.module.css`.
   - **Documentation & Verification:** Assisted with updating `README.md`, `docs/technical-documentation.md`, and running `npm run lint` and `npm run build` checks.

2. **ChatGPT (ChatGPT 6.2 Sol):**
   - **Presentation & Script Scaffolding:** Generated an initial slide deck (`A01`) and timed speaker script outline aligned with the Assignment 4 presentation structure, which I reviewed and customized before presenting.

---

## 4. Benefits & Challenges

### Observed Benefits
- **Faster Deployment & CI/CD Configuration:** AI quickly produced a working GitHub Pages workflow with GitHub Actions secrets for `VITE_WEB3FORMS_ACCESS_KEY`, avoiding manual trial-and-error with Vite environment variables in CI.
- **Root-Cause CSS & Routing Diagnostics:** Pinpointed why `/assets/images/...` worked on `localhost` but broke under a GitHub Pages subpath, and why `flex: 1 1 240px` stretched `.searchBoxWrap` vertically when `.projectControls` switched to `flex-direction: column` on mobile.
- **Structured Presentation Drafting:** Having an initial slide structure and time breakdown helped keep the presentation within the 5–7 minute requirement while covering all rubric sections.

### Challenges Encountered & How They Were Resolved
1. **GitHub Pages Subpath Asset Paths (`404` on Images):**
   - *Problem:* Even with `base: './'` in `vite.config.js`, JS string paths (`"/assets/images/..."`) in `About.jsx` and `projectsData.js` were not rewritten by Vite, which would fail under `https://talha-meraj.github.io/portfolio/`.
   - *Modification:* Updated JS/JSX image paths in the deployment repository to relative `./assets/images/*.webp` paths while keeping CSS `url('/assets/...')` untouched (which Vite already rewrites).
2. **Mismatched Project Repository Links & Empty Buttons:**
   - *Problem:* When `Personal Portfolio Website` pointed to a profile URL (`https://github.com/merajtalha`) or had `repoUrl` removed, `ProjectCard.jsx` and `ProjectModal.jsx` still rendered `<a>` elements with empty/missing repo targets, and `ProjectModal.jsx` displayed a misleading GitHub API offline warning.
   - *Modification:* Restored the accurate `projectsData.js` repository URLs, removed the profile-only `repoUrl` from `portfolio-website`, and asked AI to guard both the card icon and modal `"View on GitHub"` button so they only render when `repoUrl` exists.
3. **Mobile Search Bar Vertical Gap:**
   - *Problem:* On viewports `<= 600px`, a ~200px blank gap appeared under the search input with the magnifying glass icon floating in the middle.
   - *Modification:* Diagnosed that inherited `flex: 1 1 240px` set a `240px` height in column flex layout; added `flex: none;` inside `@media (max-width: 600px)` in `Projects.module.css`.
4. **Presentation Accuracy & Customization:**
   - *Problem:* The initial AI-generated slide deck and script needed adjustments to match my actual file structure, timing, project details, and assignment rubric requirements (such as naming unresolved/not-implemented challenges and fixing typos).
   - *Modification:* Reviewed and edited the slides, speaker notes, and script to reflect my real implementation and personal explanations.

---

## 5. Responsible Use, Modifications & Verification

To ensure correctness, originality, and academic integrity:
- **Scoped Edits & Human Control:** Reviewed all suggested changes before applying them, restricting edits strictly to the requested files and keeping protected assignment directories untouched via `AGENTS.md` unless explicitly approved.
- **Linter & Production Build Checks:** Ran `npm run lint` (0 errors, 0 warnings) and `npm run build` after changes to confirm clean compilation and bundle output.
- **Live Deployment Verification:** Verified the published GitHub Pages site (`https://talha-meraj.github.io/portfolio/`), confirming `HTTP 200` responses for `index.html`, the built JS/CSS bundles, and all `.webp` images, as well as testing Web3Forms delivery, GitHub API repo stats, and mobile responsiveness.
- **Full Comprehension:** Every component, CSS rule, API call, and workflow configuration in both repositories was reviewed and can be explained independently.

---

## 6. Learning Outcomes

Completing Assignment 4 with AI assistance reinforced several practical web engineering concepts:
- **Environment Variables in Static Deployments:** Learned how Vite injects `VITE_*` variables at build time and how to keep secrets out of Git using `.env.local` locally and GitHub Actions Secrets in CI/CD.
- **Subpath Deployment Behavior:** Understood the difference between root-domain hosting and GitHub Pages subpath hosting (`/<repo-name>/`), and how Vite handles public asset paths in CSS versus JavaScript.
- **Flexbox Axis Awareness:** Learned that `flex-basis` controls width in `flex-direction: row` but switches to **height** in `flex-direction: column`, requiring an explicit `flex: none` reset in responsive media queries.
- **Iterative AI Collaboration:** Learned to treat AI outputs as drafts—verifying build behavior, inspecting diffs, and adapting both code and presentation materials to match exact project requirements.