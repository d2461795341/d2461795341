# GitHub Profile Homepage Optimization Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the sparse profile README with a stable bilingual technical profile built around local SVG artwork and the existing 3D contribution calendar.

**Architecture:** Commit separate dark and light SVG header assets and let GitHub `<picture>` select the appropriate theme. Rebuild `README.md` around that header, a concise About section, three focus areas, the existing 3D calendar, and a signature footer.

**Tech Stack:** Markdown, SVG, GitHub Flavored Markdown, GitHub Actions

**Spec:** `docs/superpowers/specs/2026-12-27-profile-homepage-optimization-design.md`

## Global Constraints

- Keep all core visual assets inside the repository.
- Remove the third-party GitHub Stats cards and README template comment.
- Preserve the existing 3D contribution calendar workflow and both theme assets.
- Use only verified details: Kaijian Ding, `Go · Cloud Native · Backend`, and “勤学潜习，始觉自新”.
- Do not add contact links, project metrics, trophies, or visitor counters.

## Review Focus

- Both `<picture>` sources must point to files that exist under `assets/`.
- The dark and light header text must remain readable against their backgrounds.
- The published README must contain no third-party statistics image or placeholder copy.

---

### Task 1: Add Theme-Aware Header Artwork

**Files:**
- Create: `assets/profile-header-dark.svg`
- Create: `assets/profile-header-light.svg`

**Interfaces:**
- Produces: two 1280×300 SVG headers with the same text layout and theme-specific colors.

- [ ] **Step 1: Create the dark SVG header**

Use a deep navy background, cyan/blue accents, the title `Kaijian Ding`, the subtitle `Go · Cloud Native · Backend`, and the handle `@d2461795341`.

- [ ] **Step 2: Create the light SVG header**

Use the same geometry on a pale blue-white background with dark navy text and blue/teal accents.

- [ ] **Step 3: Validate both SVG files**

Run: `test -s assets/profile-header-dark.svg && test -s assets/profile-header-light.svg && xmllint --noout assets/profile-header-dark.svg assets/profile-header-light.svg`

Expected: command exits with status 0.

- [ ] **Step 4: Commit the assets**

```bash
git add assets/profile-header-dark.svg assets/profile-header-light.svg
git commit -m "feat: add theme-aware profile headers"
```

### Task 2: Rebuild the Profile README

**Files:**
- Modify: `README.md`

**Interfaces:**
- Consumes: `assets/profile-header-dark.svg`, `assets/profile-header-light.svg`, `profile-3d-contrib/profile-night-view.svg`, and `profile-3d-contrib/profile-green-animate.svg`.

- [ ] **Step 1: Replace the existing README content**

Add the `<picture>` header, an About section, three Current Focus items, the existing 3D Contribution Calendar section, and a centered signature footer. Remove the GitHub Stats block and template comment.

- [ ] **Step 2: Validate references and removals**

Run:

```bash
test -s assets/profile-header-dark.svg
test -s assets/profile-header-light.svg
test -s profile-3d-contrib/profile-night-view.svg
test -s profile-3d-contrib/profile-green-animate.svg
! rg -q 'github-readme-stats|special.*repository|Contribution Snake' README.md
rg -q 'Kaijian Ding' README.md
rg -q '3D Contribution Calendar' README.md
```

Expected: all commands exit with status 0.

- [ ] **Step 3: Commit the README**

```bash
git add README.md
git commit -m "docs: redesign profile homepage"
```

### Task 3: Publish and Verify

**Files:**
- No repository file changes.

**Interfaces:**
- Consumes: the committed header assets and README from Tasks 1–2.

- [ ] **Step 1: Push the commits**

Run: `git push`

Expected: `main -> main` succeeds.

- [ ] **Step 2: Verify the live README**

Run:

```bash
gh api repos/d2461795341/d2461795341/readme \
  -H 'Accept: application/vnd.github.raw+json'
```

Expected: the output contains the header picture, About, Current Focus, 3D Contribution Calendar, and signature footer, with no external statistics card.

- [ ] **Step 3: Verify the published assets**

Run:

```bash
gh api repos/d2461795341/d2461795341/contents/assets/profile-header-dark.svg
gh api repos/d2461795341/d2461795341/contents/assets/profile-header-light.svg
```

Expected: both API responses return the published SVG files.
