# MediConnect — Doctor Appointment Booking Platform

A modern, responsive, full-stack multi-hospital Doctor Appointment Booking Website built with **React.js**, **Tailwind CSS**, and **Supabase** (PostgreSQL + Row Level Security + Supabase Auth).

## Features

- **Home & Discovery**: Search doctors by name, specialization, hospital, or city; browse popular hospitals and top-rated sample doctors.
- **Hospital Profiles**: Filter hospitals by location, inspect facilities, contact details, and available doctors.
- **Doctor Profiles**: View qualifications, experience, consultation fee, weekly schedule windows, ratings/reviews, and submit patient reviews.
- **Real-Time Booking & Double-Booking Prevention**:
  - Dynamically computes open time slots from `doctor_availability` minus booked slots (`get_booked_slots` RPC).
  - Enforces double-booking prevention at the PostgreSQL level via a partial unique index (`idx_appointments_unique_active_slot`) and atomic `book_appointment` / `reschedule_appointment` RPCs.
  - Generates a unique Appointment ID (`MC-YYYYMMDD-XXXXXX`) on every booking.
- **Role-Based Dashboards**:
  - **Patient Dashboard**: View upcoming/past appointments, reschedule, cancel, rate completed visits, and manage profile details.
  - **Doctor Dashboard**: Accept, reject, or complete appointments; view patient details only for booked appointments; manage weekly availability slots.
  - **Admin Dashboard**: View system KPIs, create/edit/delete hospitals and doctors, link registered user accounts to doctor profiles, and manage all appointments.

> **Demonstration Note**: Seeded hospitals and doctors marked `(Sample)` are illustrative demonstration profiles and do not represent verified real-world practitioners.

---

## Step-by-Step Local Setup Guide

### 1. Create a Supabase Project
1. Sign in to [Supabase](https://supabase.com) and create a new project.
2. Open the **SQL Editor** in your Supabase dashboard and run these three files **in order**:
   1. `supabase/001_schema.sql` — Creates `users`, `hospitals`, `doctors`, `doctor_availability`, `appointments`, `reviews`, triggers, partial/composite/trigram indexes, and unique slot constraints.
   2. `supabase/002_rls_and_functions.sql` — Enables InitPlan-cached Row Level Security policies, role-escalation guards, server-side `search_doctors` RPC, and atomic booking/rescheduling RPCs.
   3. `supabase/003_seed.sql` — Inserts sample hospitals, sample doctors, weekly availability windows, and sample reviews.
   *(If upgrading an existing database created earlier, run `supabase/004_optimizations.sql` followed by `supabase/002_rls_and_functions.sql`.)*

### 2. Configure Environment Variables
1. In the `mediconnect` folder, copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
2. Open `.env` and fill in your credentials from **Supabase Dashboard → Project Settings → API**:
   ```env
   VITE_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
   VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
   ```

### 3. Install Dependencies & Run Locally
From inside `mediconnect`:
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (typically `http://localhost:5173`).

### 4. Create Admin & Doctor Test Accounts
1. Register a normal account through the **Register** page in the web app (all public signups safely default to the `patient` role).
2. To promote an account to **Admin**, run this in the Supabase SQL Editor:
   ```sql
   update public.users
   set role = 'admin'
   where email = 'your-admin-email@example.com';
   ```
3. Sign in with that Admin account and open **Admin Dashboard → Doctors**, then click **Link User** next to any doctor to bind a registered email as a **Doctor** account.
