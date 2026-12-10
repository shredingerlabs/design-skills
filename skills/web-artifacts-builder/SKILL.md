---
name: web-artifacts-builder
description: Build a multi-component interactive HTML artifact as a React 18 + TypeScript + Vite + Tailwind + shadcn/ui project, bundled to one self-contained `bundle.html`. Use when the artifact needs its own components, shared state or routing, or the user names React, Tailwind or shadcn/ui; a single hand-written HTML/JSX file needs none of this.
---

# Web Artifacts Builder

Produces one self-contained `bundle.html`, developed as a project with React 18 + TypeScript + Vite, Tailwind CSS 3.4.1 and 40+ pre-installed shadcn/ui components.

## 1. Scaffold

```bash
bash scripts/init-artifact.sh <project-name>
cd <project-name>
```

Done when the script exits 0 and `<project-name>/index.html` exists.

## 2. Design, then develop

Set the visual direction before writing components: a palette, typefaces with their roles, a layout concept, and the one element the page is remembered for, each chosen for this artifact's subject. The `frontend-design` skill runs that plan-and-review pass and is the reference for typography, layout and motion.

Then edit the generated files under `src/`, using the `@/` path aliases and the pre-installed shadcn/ui components. Component API: https://ui.shadcn.com/docs/components

Done when the plan names all four, and every screen and state the brief names is implemented against it and renders with no console errors.

## 3. Bundle and hand over

```bash
bash scripts/bundle-artifact.sh
```

It builds with Parcel and inlines every script, style and dependency into `bundle.html`. Share that file in the conversation.

Done when `bundle.html` renders standalone: opening it makes no request outside the file.

## When it breaks

Present first, so the artifact is visible sooner. Test once something fails: the bundle does not render, or the user reports a broken interaction. Then drive `bundle.html` with Playwright or Puppeteer, or the `webapp-testing` skill.
