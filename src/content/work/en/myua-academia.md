---
title: MyUA Academia
publishDate: 2026-03-25 00:00:00
img: /portfolio/assets/myua/logo.png
img_alt: MyUA Academia logo
description: |
  Multi-role university management platform, from admission to grades, continuously deployed to AWS (Terraform) and to a free tier
tags:
  - Dev
  - DevOps
  - Cloud
  - Design
link: https://my-ua-academia.vercel.app
---

![React](https://img.shields.io/badge/React%2018-gray?logo=react)
![Tailwind](https://img.shields.io/badge/Tailwind-gray?logo=tailwindcss)
![.NET](https://img.shields.io/badge/.NET%209-gray?logo=dotnet)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-gray?logo=postgresql)
![Docker](https://img.shields.io/badge/Docker-gray?logo=docker)
![Terraform](https://img.shields.io/badge/Terraform-gray?logo=terraform)
![AWS](https://img.shields.io/badge/AWS-gray?logo=amazonwebservices)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-gray?logo=githubactions)
![Playwright](https://img.shields.io/badge/Playwright-gray?logo=playwright)

### At a glance
MyUA Academia models how a Québec university runs: applications, admission, course registration by session, billing, grades, and employee and contract management. Three roles (student, professor, director/secretary/administrator) each have their own space.

Beyond the application, it is an **end-to-end DevOps project**: every push is tested, every pull request runs end-to-end tests, and every merge to `main` deploys automatically to two targets, an **AWS infrastructure described in Terraform** and a free **Vercel + Render + Neon** version.

- **My role**: design, React front end, ASP.NET Core back end, infrastructure, CI/CD and databases.
- **Scale**: more than 700 automated tests (front end, API, E2E), about twenty screens, more than 600 commits.
- **Demo**: one-click sign-in with a read-only demo account for each role, no credentials to copy.

### Architecture and DevOps
##### AWS infrastructure
<image src="/portfolio/assets/myua/archi-aws.png" width=700 center>

- **A single CloudFront distribution** serves the front end (private S3) and the API (Elastic Beanstalk): one origin, so an HttpOnly session cookie with no CORS workaround.
- **Private database**: RDS is not exposed to the Internet; only the API's security group can reach it. Administrative access goes through an SSM tunnel.
- **Secrets** live in AWS Secrets Manager, read by the API through the instance's IAM role, never in the repository.
- **Everything is in Terraform** (VPC, IAM, CloudFront, S3, Elastic Beanstalk, RDS, ECR), with locked remote state. The environment is recreated with `terraform apply` and destroyed when the free tier ends.
- **Next step**: replacing Elastic Beanstalk with EKS (Kubernetes).

##### CI/CD pipeline
<image src="/portfolio/assets/myua/cicd.png" width=700 center>

- **Tests by level**: lint and unit tests on every push, API tests and Playwright E2E on every pull request, deployment only from `main`.
- **Merging blocked** when a check fails.
- **Traceability**: every Docker image carries its commit SHA.
- **Conventional Commits**, one topic per commit, and a written spec before any change to the contract between the front end and the API.

### Key features
##### Admission
<image src="/portfolio/assets/myua/home.png" width=400 center>
<image src="/portfolio/assets/myua/admissionprograms.png" width=400 center>

- Multi-step public form: 0 to 3 programs, attached documents, international phone number, a $120 fee per program (simulated payment).
- Each application has its own status, managed by a **state machine** in the API:

<image src="/portfolio/assets/myua/admission.png" width=550 center>

- "My applications" page: the student follows each program and accepts or declines each admission. The student portal opens as soon as one program is accepted.

##### Student space
<image src="/portfolio/assets/myua/studentspacedash.png" width=400 center><image src="/portfolio/assets/myua/studentspaceprofile.png" width=400 center>

- **Course registration by session**, on the Québec model (Winter, Summer, Fall): registration period, withdrawal without a failing grade, lock. Every refusal comes with a clear message (schedule conflict, 5 courses maximum, registration closed…).
- Billing per session, report card, academic progress, timetable.
- Profile: students manage their contact details. Identity fields are corrected only by the registrar's office, as in a real university.

##### Professor space
<image src="/portfolio/assets/myua/professorspacedash.png" width=500 center>
<image src="/portfolio/assets/myua/professorspacestudentlist.png" width=500 center>

- Courses of the session, enrolled students, grade entry (CSV import), timetable for the current session, room availability.

##### Staff space
<image src="/portfolio/assets/myua/aspace1.png" width=500 center>
<image src="/portfolio/assets/myua/adminspacestudentslist.png" width=500 center>
<image src="/portfolio/assets/myua/adminspacesetcontracts.png" width=500 center>

- **Student files**: list filtered by application status, faculty and department; one decision per application, with a reason when refused; secure document preview.
- **Employees and contracts**: an employee's access and role come from their contract (see below). Contract assignment screen, suspension, holders of each job posting.
- **Sessions and planning**: institution-wide and per-room planning, one session at a time; late registration by staff; copying sections from one session to the next.
- Accent-insensitive search, natural sort ("INF2" before "INF10") and pagination on every long list.

### Technical highlights
- **The role comes from the contract, not the person.** Each job posting grants a role. At login, the API checks for suspension, then for a contract in progress (with a 30-day grace period after it ends), and derives the role from it. An ended contract cuts access with no manual step.

<image src="/portfolio/assets/myua/employee-access.png" width=700 center>

- **Security**: JWT session in an HttpOnly cookie, revalidated on load and synchronised across tabs; data-ownership checks (students only read their own data); read-only demo accounts; IP-based rate limiting on login and sign-up; files served through an authenticated route.
- **Predictable errors**: the API returns a business code (`SCHEDULE_CONFLICT`, `NO_ACTIVE_CONTRACT`…) that the front end turns into a clear message. Front-end services never throw, and a single interceptor handles session expiry and session end.
- **Configuration over code**: session dates come from configuration (Toronto time zone); no year is hard-coded.

### Challenges and lessons
- **Two sources of truth.** At first, an employee's role was stored on their account, along with a "validated" flag. Nothing tied them to the contracts. I replaced those fields with a role **computed** from the contract in progress, and validation with **suspension**. Lesson: when a value can be derived from existing data, deriving it removes a whole class of inconsistencies.
- **A front end and an API that could not talk on AWS.** Two CloudFront distributions meant two domains: CORS errors, mixed HTTP/HTTPS content, a blocked cookie. The fix, a single distribution with path-based routing, solved all three at once.
- **Tests that failed only in CI.** Two cases: pagination reset inside a `useEffect`, and a date picker that took the focus back through a `setTimeout`. On a fast machine everything passed; on a GitHub runner, the next action was overwritten. Lesson: a flaky test is often a real bug that only shows under load.
- **A broken CI without touching the config.** A silent Vite upgrade (allowed by the `^` in `package.json`) slipped into a test commit. The new version rejected a misread port that the old one had ignored. Lesson: review the lockfile diff and keep dependency upgrades in their own commit.

### Notes
<div style="color: #e53e3e; font-weight: 500; font-size: 0.9em; line-height: 1.5; border-left: 2px solid #e53e3e; padding-left: 15px; margin: 20px 0;">
  🔴 <strong>First load</strong><br/>
  The public demo runs on free tiers (Vercel, Render, Neon) that sleep when idle. The first visit can take about 60 seconds while the API and the database wake up. After that, the application responds normally.
</div>

<div style="color: #3b82f6; font-weight: 500; font-size: 0.9em; line-height: 1.5; border-left: 2px solid #3b82f6; padding-left: 15px; margin: 20px 0;">
  🔵 <strong>One-click demo</strong><br/>
  On the login pages, pick a role (administrator, director, secretary, professor or student) and you are signed in with a read-only demo account. No credentials to copy. The interface is in French, like the Québec universities it is modelled on.
</div>

<div style="font-size: 0.9em; line-height: 1.5; border-left: 2px solid #64748b; padding-left: 15px; margin: 20px 0;">
  📂 <strong>Source code and documentation</strong><br/>
  <a href="https://github.com/TesoroGild/MyUAAcademia">github.com/TesoroGild/MyUAAcademia</a>: architecture, pipeline, technical decisions and configuration are documented in the <code>docs/</code> folder.
</div>
