# SchoolHub: Multi-Tenant School Management SaaS

A full-stack school management platform that puts admissions, attendance, fees, exams, payroll, messaging and an AI assistant in one system. Each school runs on its own subdomain with its own data, branding and permissions.

**Live website:** https://getschoolhub.com
**Live app (sign-in):** https://app.getschoolhub.com

**Stack:** Next.js 15, React 19, TypeScript, Tailwind CSS, PostgreSQL, Supabase, Drizzle ORM, Claude API

> This is a project showcase. SchoolHub is a live commercial product, so its source code is private and is not included here.

![SchoolHub home page](docs/home.png)

## The problem it solves

Schools often run admissions, fees, attendance, payroll and parent messages in separate tools and spreadsheets. SchoolHub keeps them in one place, so a fee taken at the counter or a register marked in class shows up for everyone who needs it.

## Main features

- **Students:** admissions, student records, guardians, documents, spreadsheet import with row checks, and campus transfers
- **Academics:** timetables with clash checks, attendance, lesson plans, exams, grading schemes and printable report cards
- **Fees and accounts:** fee structures, vouchers, collection by campus, and accounting
- **Staff:** personnel records, leave, substitute cover, payroll with salary components, payslips and approvals
- **Performance:** monthly KPIs for each role, with rules on who can rate whom
- **Messaging:** parent and teacher chat inside the platform, with time limits, reporting and oversight
- **Access control:** twelve roles and a permission matrix each school can edit
- **Portals:** separate views for the office, teachers, students and families

## SchoolBot, the AI assistant

Staff can ask questions in English or Urdu, by typing or by voice, and get answers from the school's own records.

- It only shows what the person asking is allowed to see.
- It drafts fee reminders, but a person must press Send.
- It never changes a record, fee or payment.
- Each role gets a share of the monthly usage allowance.

![SchoolBot answering a question about fees](docs/schoolbot.png)

## Tech stack

| Area | Technology |
|---|---|
| Frontend | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS |
| Backend | Next.js API routes, Node.js |
| Database | PostgreSQL on Supabase, Drizzle ORM |
| Sign-in and files | Supabase Auth and Supabase Storage |
| AI | Claude API |
| Other | PDF generation, email, web push notifications |

## My role

Sole full-stack developer. I built the frontend, backend, database and AI assistant.

## Screenshots

These come from the public website and sign-in page. Names and figures are samples.

| Student features | Dashboard preview |
|---|---|
| ![Student features](docs/students.png) | ![Dashboard preview](docs/dashboard.png) |

![Sign-in page](docs/login.png)

## Rights

SchoolHub, its name, logo and screenshots belong to their owner. They are shown here for portfolio purposes only, and no license is granted to reuse them.
