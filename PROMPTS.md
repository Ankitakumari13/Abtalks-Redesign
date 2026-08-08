# AI Usage Log

This project was built in conversation with Claude (Anthropic). Below is the real prompt history, in order, matching how the build actually progressed.

---

### 1. Deciding the problem statement

**Prompt:** "i have to complete this hackathon" (shared screenshots of the ABTalks hackathon submission page — all three problem statements and the rules).

Claude compared the three problem statements against the ~22-hour solo timeline and my usual build pattern (single-file HTML/React, no backend), and recommended **Problem Statement 1: Redesign ABTalks** as the lowest-risk, highest-completion-probability option, since it needed no live API endpoint or backend and matched my existing skillset.

**Follow-up prompts:** "Not sure — help me decide more" → Claude laid out the trade-offs between PS1 and PS2 (design/UI risk vs. live-agent/infra risk) in more detail.

**Prompt:** "final batao konsa problem statement kru" → Confirmed PS1.

---

### 2. Build approach

**Prompts (via quick-select):**
- Build approach: *"Single HTML file (all 3 routes, fastest)"*
- Thoughtful idea: *"Suggest one for me"*

Claude proposed the **Recruiter Pitch Card** as the signature feature — an auto-generated, copyable progress summary — reasoning that ABTalks' own stated goal is recruiter visibility, but the current platform has no feature that actually serves that goal directly.

---

### 3. Initial build

Claude read its internal `frontend-design` skill guidance first, then built a single self-contained `index.html` with:
- Hash-based client-side routing for `/`, `/dashboard`, `/day/12`
- Dark navy glassmorphism aesthetic (Space Grotesk / Inter / JetBrains Mono, teal/coral/amber gradient)
- Mocked JSON data (`STUDENT_STATES`, `DAY_DATA`) — no backend, no auth
- Edge-case states: no streak, missed day, empty profile
- The Recruiter Pitch Card with a working copy-to-clipboard button

---

### 4. Clarifying scope

**Prompt:** "database nhi hh iske andar"

Claude confirmed this was intentional per the hackathon's "Out of Scope" section (no auth, no real accounts, no production database — mocked data explicitly allowed) rather than a missing feature.

---

### 5. Additional polish

**Prompt:** "add kr do apne according aur bhi kuch joh aur aacha impression de"

Claude added, with reasoning tied to the product (not just decoration):
- A **30-day contribution heatmap** on the dashboard (GitHub-style grid — fits a Data Science–leaning student base and gives a quick visual read on consistency)
- A **live countdown timer** on today's task card ("Resets in Xh Ym"), updating every 30 seconds
- **Staggered entrance animation** on the landing page hero, respecting `prefers-reduced-motion`
- A subtle **pulse glow** on the active streak number

Claude then ran a Node.js syntax check on the extracted `<script>` block to confirm no errors before presenting the file.

---

### 6. Repo setup

**Prompt:** "next step batao" → Claude gave a step-by-step GitHub web-interface workflow (no terminal), broken into multiple logical commits rather than one final dump, to keep commit history genuine for the Authenticity Review stage.

**Prompt:** "description du?" → Claude suggested a short repo description.

**Prompt:** "readme file bana do" → Claude wrote `README.md` covering the situation, screens, signature idea and reasoning, other additions, edge cases, scope, and tech stack.

**Prompt:** "prompts.md bana do ab" → This file.

---

## Summary

All copy, layout decisions, and code in this repository were generated through this Claude conversation, then reviewed and directed by me at each step (problem statement choice, feature reasoning, and scope corrections). No portions were imported from an existing codebase.
