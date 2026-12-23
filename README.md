# Online Course Sales Page (Arabic + English)

A high-converting sales landing page for a fictional online course, "Excel from Zero to Pro", with a working registration form.

**Live demo:** https://mustafa-issam.github.io/course-landing/

## Features

- **Arabic (RTL, Cairo font) and English (LTR, Inter font)** with a one-click language switch
- Hero with a clear promise and call to action
- **Live countdown timer** to an offer end date (one variable to edit)
- Problem / solution section and "What you will learn" (8 points)
- **Curriculum accordion** (6 modules) and **FAQ accordion** (6 questions)
- Instructor section (placeholder)
- **3 pricing plans** with the middle one highlighted
- **Registration form** (name, email, phone, plan) that submits to **Formspree** (free)
- Sticky bottom call-to-action on mobile
- Single `index.html`: HTML + Tailwind CSS (CDN) + vanilla JavaScript

## Setup

At the bottom of `index.html`:
- `COUNTDOWN_DATE`: the offer end date
- `FORM_ENDPOINT`: your Formspree endpoint (create a free form at formspree.io). Without it, the form runs in demo mode.

## Hosting

GitHub Pages: Settings → Pages → Branch: `main` → Save.

---
*Concept project for portfolio by [Mustafa Issam](https://www.linkedin.com/in/mustafa-issam). Fictional course and sample content.*
