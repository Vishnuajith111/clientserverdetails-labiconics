# Client Server Vault

A web-based dashboard for managing client infrastructure details, application deployments, server credentials, and contact records, hosted on GitHub Pages and backed by Supabase.

## Live App
[Client Server Vault](https://vishnuajith111.github.io/clientserverdetails-labiconics/)

## Features
- **Client & Instance Management:** Store Training, Validation, Production, and custom environment details (URLs, API/Web & DB servers, VPN info, and notes).
- **Dashboard Analytics:** Interactive 2D and 3D charts (Chart.js & Three.js) showing application distribution and data completion per client.
- **Client Contact Book:** Searchable directory of client contacts with copy-to-clipboard actions.
- **Role-Based Access & Admin Controls:** Account approval workflow, member/admin roles, password reset requests, and custom company branding.
- **Activity Log:** Audit trail tracking client record changes.
- **Dark / Light Mode:** Built-in theme toggle.

## Tech Stack
- **Frontend:** HTML, CSS, JavaScript (hosted on GitHub Pages)
- **Backend & Auth:** Supabase (Auth, PostgreSQL with RLS, Storage)
- **Visualisations:** Chart.js, Three.js

## Setup Overview
1. Create a Supabase project with `profiles`, `clients`, `audit_log`, and `app_settings` tables, plus a `logos` storage bucket.
2. Enable Row Level Security (RLS) policies and the required auth triggers/RPCs.
3. Update `SUPABASE_URL` and `SUPABASE_ANON_KEY` in `index.html`.
4. Deploy the `main` branch via GitHub Pages.

## Security Note
All client data is protected behind Supabase Authentication and Row Level Security. Do not commit real credentials, service-role keys, or sensitive client information to this repository.
