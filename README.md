# ConcernTrack

## A Student Concern Submission and Tracking System for Global Reciprocal Colleges

ConcernTrack is a web application for Global Reciprocal Colleges (GRC) that gives students a way to submit and follow up on academic, financial, and welfare concerns. Department staff can review concerns routed to them, record notes, update statuses, and monitor their department's workload. A super administrator can review staff registrations and manage staff access.

The application is built with React and TypeScript and uses Supabase for authentication, database access, and file storage. An optional Gemini integration can help staff draft a response to a concern; the generated text is editable and is not sent automatically.

---

## User Roles

- **Student:** Creates an account using a student ID, submits concerns, optionally attaches a file, saves or restores a local draft, and views their concern history and status timeline.
- **Admin / Staff:** Registers with a department and job title, waits for super administrator approval, and then reviews and manages concerns routed to their department. Staff can add audit notes and export reports as CSV or PDF.
- **Super Admin:** Reviews pending staff registrations, approves or rejects registrations, views staff accounts, and has access to the all-department dashboard.

## Concern Categories and Routing

Students select one of the following categories and may choose a more specific concern type:

- **Academic:** Grade appeals, enrollment and records requests, subject conflicts, and other academic concerns.
- **Financial:** Tuition, scholarship, payment, refund, and receipt concerns.
- **Welfare:** Mental health, bullying or harassment, safety, medical, and other welfare concerns.

Concerns are automatically routed by category: Academic concerns go to the Registrar, Financial concerns to the Accounting Office, and Welfare concerns to the Student Affairs Office. Medical or health concerns are routed to the Clinic. A concern's department is assigned when it is submitted; staff access is scoped to the department.

## Concern Workflow

The concern status begins at **Submitted**. The intended progress is:

**Submitted → Routed → Read → Screened → Resolved**

Staff can update a concern's status and add notes, which are recorded in its activity timeline. Concerns can also be marked **Escalated**. The admin dashboard checks for SLA breaches when it loads: concerns still **Submitted** or **Routed** after two days, and concerns still **Read** after five days, are escalated automatically. A resolved concern is not automatically escalated.

Students can track concerns from their account history or by entering a concern reference number. A successful submission displays the reference number; keep it available for follow-up.

## Key Features

- Student and staff registration, sign-in, sign-out, and password recovery through Supabase Auth.
- Student profiles with student ID, program, year level, and section; staff profiles with department, job title, and approval status.
- Concern submission with category, subcategory, description, email, optional anonymous display, and optional attachment.
- Automatic department routing, reference numbers, status updates, and an audit timeline.
- Student concern history, status tracker, and attachment preview.
- Department dashboards with search, status/category filters, SLA indicators, and CSV/PDF report export.
- Super administrator review of pending staff accounts.
- Optional Gemini-assisted response drafting for staff.
- Local concern-form drafts saved in the current browser.

> **Anonymous display:** Selecting the anonymous option hides the student's name on the concern record, but the application still associates the concern with the signed-in student's account and stores the submitted email. This is not equivalent to anonymous access.

## Technology Stack

- **Frontend:** React 19, TypeScript 5, and Vite 5
- **Styling and UI:** Tailwind CSS 4, Headless UI, and Heroicons
- **Backend services:** Supabase Auth, Supabase database, and Supabase Storage
- **Other libraries:** date-fns, Papa Parse, jsPDF
- **Optional AI integration:** Google Gemini API
- **Package manager:** npm

## Requirements

- Node.js 20 or later and npm
- A Supabase project with the database, authentication, and storage configured as described below
- A Gemini API key only if staff will use AI-assisted response drafting
- Git, if cloning the repository

## Installation and Setup

### 1. Get the project

Clone the repository URL provided by your project team, then enter the project directory:

```bash
git clone <repository-url>
cd <repository-directory>
```

### 2. Install dependencies

```bash
npm ci
```

### 3. Configure environment variables

Copy `.env.example` to `.env.local` and fill in the values from your Supabase project:

```dotenv
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key

# Optional: used for AI-assisted concern response drafts.
VITE_GEMINI_API_KEY=
```

In PowerShell, copy the example file with:

```powershell
Copy-Item .env.example .env.local
```

In macOS/Linux shells, use:

```bash
cp .env.example .env.local
```

The Supabase URL and anon (publishable) key are required. The Gemini key is optional. These `VITE_` variables are included in the browser build; never put a Supabase service-role key or other server secret in them. Keep `.env.local` out of version control.

### 4. Configure Supabase

The app expects Supabase Auth and the following database tables:

- `profiles` for student profiles
- `staff_profiles` for admin, staff, and super administrator profiles
- `concerns` for submitted concerns
- `audit_trail` for status changes and notes

The SQL file at [`supabase/migrations/rls_policies.sql`](./supabase/migrations/rls_policies.sql) contains Row Level Security (RLS) policies for these tables. It enables RLS and assumes the tables and their columns already exist. **It does not create the tables or provide a complete database bootstrap.** Set up the database schema first, then review and apply the policies in the Supabase SQL Editor. Ensure the final policies permit the registration, profile, concern, and audit operations required by your deployment.

Configure Supabase Authentication for email and password sign-in. Set the project Site URL and allowed redirect URLs for your local and deployed app origins. Password recovery redirects to `/reset-password` on the current app origin.

Create a Storage bucket named `concern-attachments`. The application uploads attachments to this bucket and displays them using public URLs, so configure the bucket and its read/upload policies to match that behavior. The form accepts images, PDF, and DOC/DOCX files up to 5 MB. A public bucket means a person with a file URL may be able to access that file; consider the privacy implications before using it for sensitive documents.

Admin/staff registrations start unapproved. A trusted super administrator account must be provisioned by the project owner; the app's public registration form does not create super administrator accounts.

### 5. Start the development server

```bash
npm run dev
```

Open the local URL printed by Vite (by default, [http://localhost:5173](http://localhost:5173)). Restart the dev server after changing environment variables.

## Available Commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Run TypeScript project checks and create a production build in `dist/`. |
| `npm run preview` | Preview the production build locally. |
| `npm run lint` | Run ESLint. |

Build the production assets with:

```bash
npm run build
```

## Optional Gemini Integration

To enable AI-assisted response drafting in the staff concern detail view, set `VITE_GEMINI_API_KEY` in `.env.local` and restart Vite. Without the key, staff can still write and add notes manually.

The Gemini key is used by browser-side code and is therefore visible to users who can inspect the app. For production use, protect the key with appropriate restrictions or move Gemini requests behind a trusted server-side endpoint. Review generated text before using it; Gemini output may be inaccurate and should not replace staff judgment.

## Project Structure

```text
src/
  components/       Student, staff, and super administrator screens
  hooks/            Authentication and concern data operations
  lib/              Supabase client configuration
  App.tsx           Role-based application flow
supabase/
  migrations/       Supabase SQL policies
public/             Static public assets
.env.example        Required and optional Vite environment variables
```

## Privacy and Deployment Notes

- Use RLS policies appropriate to your institution and test each role with separate accounts before deployment.
- The client-side anon key is not a substitute for database security; do not disable RLS or expose a service-role key.
- Use real student and staff records only in an appropriately secured environment. Review attachment access and the anonymous-display behavior before collecting sensitive concerns.
- Configure production redirect URLs, storage access, and API-key restrictions for the deployed domain.
- No demo credentials are included in this repository.
