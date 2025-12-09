<<<<<<< HEAD
# schoolregistrationsystem
=======
# School Registration System

This is a Next.js + Firebase application for event registration.

## Prerequisites

- Node.js 18+
- Firebase Project (Firestore, Storage, Auth)
- Service Account for Firebase Admin

## Setup

1.  **Clone the repository** (if applicable)
2.  **Install dependencies**:
    ```bash
    npm install
    ```
3.  **Configure Environment Variables**:
    - Copy `.env.local.example` to `.env.local`
    - Fill in your Firebase Client SDK config
    - Fill in your Firebase Admin SDK config (Service Account)
    - Configure Email settings (Nodemailer)

## Seeding Data

To populate the database with an initial Event and Registration:

1.  Ensure `.env.local` is set up.
2.  Run the seed script:
    ```bash
    npx tsx scripts/seed.ts
    ```

## Running the App

```bash
npm run dev
```

- **Registration Page**: `http://localhost:3000`
- **Admin Dashboard**: `http://localhost:3000/admin`

## Features

- **Public Registration**: Users can register for an event and upload proof of payment.
- **Admin Dashboard**: Admins can view registrations, confirm payments, and filter by status.
- **Email Notifications**: Confirmation emails are sent upon payment approval.
- **Secure Uploads**: Uses Signed URLs for secure file uploads to Firebase Storage.

## Security

- Firestore rules are defined in `firestore.rules`.
- API routes enforce server-side validation and authentication for admin actions.
>>>>>>> 15fef1f (initial)
