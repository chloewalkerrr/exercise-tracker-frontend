# Exercise Tracker — Frontend

A Vue 3 (Vuetify) frontend for an exercise tracking application, with separate dashboards and workflows for admins, coaches, and athletes — managing exercise plans, goals, and workout results.

> **Note:** This is the frontend half of a two-repo project. The companion backend repo (Node/Express) lives here: **[exercise-tracker-backend](https://github.com/chloewalkerrr/exercise-tracker-backend.git)** — the two work together as a single application.

This was a **group project** built by a team of four as part of CMSC 4123 (Software Engineering IV), following Agile/Scrum methodology across three two-week sprints. We worked in feature branches off a shared `dev` branch, used pull requests to review each other's work, and set up GitHub Actions to auto-deploy to AWS on merge. The frontend also includes end-to-end tests (Cypress) run via GitHub Actions.

## Tech stack

- Vue 3 (Vuetify)
- Vue Router
- Cypress (end-to-end testing)
- Git & GitHub (feature branches, pull requests, code review)
- GitHub Actions (CI/CD deploy pipeline to AWS)

## What it does

- **Admin:** manage users, standard exercises, and exercise plans
- **Coach:** manage exercises/plans, add athletes, view athlete profiles, goals, and results
- **Athlete:** edit profile, record exercise results, manage goals, track progress, run through assigned workouts

## My role

I was one of four contributors on this team. I built the **results feature end-to-end** on the frontend — viewing, editing, deleting, and filtering results, plus a coach-facing view of athlete results. I also built the **Start/Finish Workout flow** on the Today's Workout page, role-switching in user settings, and fixes to how athletes see their coach-assigned exercise plans. Full commit history is preserved in this repo.

---

**Note:** This repository was copied from the [original team project](https://github.com/Heibetz/project3-frontend) to showcase in my personal portfolio. The code is our team's original work from the course.

**AI disclosure:** This README's wording was drafted with AI assistance and reviewed by me.
