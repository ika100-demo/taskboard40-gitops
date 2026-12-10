---
spec_id: 001-persistent-tasks-in-postgres-with-a-web
title: Persistent tasks in Postgres with a web UI to list and create tasks
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks in Postgres with a web UI to list and create tasks

## Problem

The Task API keeps tasks in memory only, so every restart, redeploy or new image pin in dev wipes all tasks, and the API cannot run more than one instance without each holding different tasks. The website is still an empty template, so people who are not API clients have no way to see or record tasks at all. Keeping tasks in a Postgres database and giving the website a page to list and create them turns taskboard40 into a system people can actually use.

## Stories

As a team member, I want the tasks I created to still be there after the system restarts or is redeployed, so that I can rely on the task board as a record.
**Repos:** taskboard40-api, taskboard40-gitops

As a team member, I want to open the website and see all tasks with their due dates, so that I know what is to be done and by when without calling the API.
**Repos:** taskboard40-web, taskboard40-gitops

As a team member, I want to create a task with a title and an optional due date on the website, so that I can record work without an API client.
**Repos:** taskboard40-web, taskboard40-api

As an API client, I want the existing task API to keep working as before, so that my integration does not break when storage changes.
**Repos:** taskboard40-api

## Acceptance criteria

- **AC-001.1** Given tasks "A" and "B" were created through `POST /tasks`, when the Task API is restarted or redeployed with a new image, then `GET /tasks` still returns both tasks with the same `id`, `title` and `due_date` in creation order.
- **AC-001.2** Given the Task API stores tasks in the database, when a client sends `POST /tasks` and `GET /tasks`, then requests and responses keep the existing contract: 201 with `id`, `title`, `due_date` on create, 200 with a bare JSON array in creation order on list, and 422 naming `title` or `due_date` for the existing validation rules (title 1 to 200 characters with a non-whitespace character; due date `YYYY-MM-DD` or null). (guard)
- **AC-001.3** Given the database is unreachable, when a client sends `POST /tasks` or `GET /tasks`, then the response is 503 with a JSON body `{"detail": "storage unavailable"}`, no task is created, and the Task API's readiness check fails until the database is reachable again.
- **AC-001.4** Given tasks exist, when a person opens the website's start page, then it shows a list of all tasks in creation order, each with its title and its due date as `YYYY-MM-DD` (or no date when it has none); given no task exists, the page shows the text "No tasks yet".
- **AC-001.5** Given a person is on the start page, when they enter the title "Buy milk" and the due date 2027-01-15 in the create form and submit it, then the task appears in the page's list without the person reloading the page, the form is cleared, and `GET /tasks` on the Task API returns the task with `title` "Buy milk" and `due_date` "2027-01-15". The due date field may be left empty, which creates a task with `due_date` null.
- **AC-001.6** Given a person is on the start page, when they submit the create form with an empty or whitespace-only title or a title longer than 200 characters, then the form shows a message at the title field, keeps the typed values, and no task is created.
- **AC-001.7** Given the Task API is unreachable or answers with an error, when a person opens the start page, then the page shows "Tasks could not be loaded. Please try again later." instead of the list; and when they submit the create form, the form shows "The task could not be saved. Please try again." and keeps the typed values.

## Non-goals

- Editing, completing or deleting tasks, in the API or on the website.
- Filtering, sorting options and pagination of the list.
- Fields other than `title` and `due_date`.
- Authentication and access control on the website or the API (the Task API spec already decided this; access control gets its own spec).
- Moving tasks that exist in memory at the time of the switch into the database.
- Database backups and restore procedures.
- Promotion to staging or prod; that follows the usual promotion path.

## Assumptions

- **A1** The website's start page (`/`) is the task page: list and create form on one page (other option: separate pages for list and create; affects AC-001.4, AC-001.5, AC-001.6, AC-001.7).
- **A2** The website reaches the Task API inside the environment through system wiring, not through the API's public host; the browser talks only to the website (other option: the browser calls the exposed API directly; affects AC-001.4, AC-001.5, AC-001.7).
- **A3** One Postgres database is declared for the system and used by the Task API only; the website has no database access (other option: the website reads the database directly; affects AC-001.1, AC-001.3).
- **A4** Tasks that exist in memory when the new version deploys are not carried over; they would be lost on that restart anyway, as AC-001.7 of the Task API's spec 001 already states for every restart (other option: copy them into the database; affects AC-001.1).
- **A5** A database outage answers 503 with `{"detail": "storage unavailable"}` and fails readiness; liveness stays healthy so the API is not restarted in a loop (other option: 500, or keep readiness green; affects AC-001.3).
- **A6** The website checks the title with the same rules as the API before sending (1 to 200 characters, at least one non-whitespace character) and also shows the API's 422 message at the field when one comes back (other option: rely on the API's 422 only; affects AC-001.6).
- **A7** The due date is entered with a date input and shown as `YYYY-MM-DD`; past dates are accepted, as in the API (other option: a localized display such as "15 Jan 2027"; affects AC-001.4, AC-001.5).
- **A8** The website stays open to anyone who can reach it, following the answer given for the Task API (no authentication; access control gets its own spec) (other option: put a login in front of the website now; affects AC-001.4, AC-001.5).
- **A9** The error texts are "No tasks yet", "Tasks could not be loaded. Please try again later." and "The task could not be saved. Please try again." (other option: other wording; affects AC-001.4, AC-001.7).

## Notes for the architect

- The Task API's own spec 001 states in AC-001.7 that tasks are lost on restart; this system spec's AC-001.1 reverses it. The Task API's component spec derived from the plan should mark that criterion `superseded by` its new persistence criterion.
- Declaring the database (`/resource:add postgres`) and `uses: [postgres]` on the Task API, plus the website's wiring to the API, are changes in the gitops repo.
- With storage shared in the database, the Task API may run more than one replica.

## Open questions

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-10 created
- 2026-12-10 priority P1 proposed: P1: normal bug or feature
- 2026-12-10 approved
- 2026-12-10 building
- 2026-12-10 done
