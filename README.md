<div align="center">

<img src="public/images/banner.svg" alt="CampusPulse" width="100%" />

<br/>

[![Live Demo](https://img.shields.io/badge/%F0%9F%9A%80_Live_Demo-campuspulse-7c3aed?style=for-the-badge)](https://campuspulse08-8grv.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://neon.tech/)
[![Prisma](https://img.shields.io/badge/Prisma-6-2d3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)

**A full-stack college event platform.**
Organizers publish events. Students register and get a QR ticket. Admins keep it all in check.

[🌐 Live Demo](https://campuspulse08-8grv.vercel.app) &nbsp;•&nbsp; [✨ Features](#-features) &nbsp;•&nbsp; [🧱 Tech Stack](#-tech-stack) &nbsp;•&nbsp; [⚡ Quick Start](#-quick-start) &nbsp;•&nbsp; [🐞 Report Bug](https://github.com/JayantDethe26/CampusPulse/issues)

</div>

<br/>

## 💡 Why CampusPulse?

College events usually run on scattered Google Forms, spreadsheets and WhatsApp groups: no single place to discover events, no clean registration, no reliable entry check, and no approval process.

**CampusPulse puts the whole flow in one app:**

| 🔎 Discover | 📝 Register | 🎫 Enter | ✅ Govern |
|:---:|:---:|:---:|:---:|
| Browse and search published events | Fill an organizer-designed form | Show a personal QR ticket | Admins approve users and events |

<br/>

<!--
## 📸 Screenshots

Add your screenshots to docs/screenshots/ and uncomment this block.

<div align="center">

| Home | Event page |
|:---:|:---:|
| <img src="docs/screenshots/home.png" width="420"/> | <img src="docs/screenshots/event.png" width="420"/> |

| QR ticket | Admin dashboard |
|:---:|:---:|
| <img src="docs/screenshots/qr.png" width="420"/> | <img src="docs/screenshots/admin.png" width="420"/> |

</div>
-->

## ✨ Features

<table>
<tr>
<td width="33%" valign="top">

### 🎓 Students
- Browse and search events
- Filter college and private events
- Register with custom forms
- Personal **QR ticket** per event
- Profile and registration history

</td>
<td width="33%" valign="top">

### 🧑‍💼 Organizers
- Create events (venue, date, capacity, price, tags)
- **Dynamic form builder**: text, number, email, checkbox, dropdown
- Track approval status of your events
- **QR scanner** for gate check-in
- Event analytics

</td>
<td width="33%" valign="top">

### 🛡️ Admins
- **User approvals**: approve, reject or suspend, with reasons
- **Event approvals** before anything goes public
- Platform-wide analytics
- Server-enforced access control

</td>
</tr>
</table>

**Under the hood**
- 🔐 Email and password auth with bcrypt-hashed passwords and JWT sessions
- 🧭 Role-based access control checked in every API route
- ✅ Validation on both client and server with Zod
- 🌗 Responsive layout with dark mode

<br/>

## 🧱 Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,prisma,postgres,vercel,git,github&perline=9" alt="Tech stack icons" />

</div>

| Layer | Technology |
|---|---|
| **Framework** | Next.js 15 (App Router), React 19, TypeScript |
| **Styling** | Tailwind CSS, Radix UI primitives (shadcn/ui style), Framer Motion |
| **Auth** | Auth.js (NextAuth v5), JWT sessions, bcryptjs |
| **Database** | PostgreSQL on Neon, Prisma ORM |
| **Forms and validation** | React Hook Form, Zod |
| **Data and state** | TanStack Query, Zustand |
| **Charts and QR** | Recharts, qrcode.react, react-qr-code |
| **Hosting** | Vercel (app), Neon (database) |

<br/>

## 🧭 How It Works

```mermaid
flowchart LR
    U["👤 Student / Organizer / Admin"] --> P["⚛️ Next.js pages"]
    P -->|fetch| A["🔌 API routes<br/>app/api"]
    A --> AU["🔐 Auth.js<br/>JWT session + role check"]
    A --> PR["🧩 Prisma"]
    PR --> DB[("🐘 PostgreSQL<br/>Neon")]
```

**Event lifecycle**

```mermaid
flowchart LR
    C["🧑‍💼 Organizer creates event"] --> PE["🕒 PENDING"]
    PE --> R{"🛡️ Admin review"}
    R -->|approve| PU["✅ PUBLISHED"]
    R -->|reject| RE["❌ REJECTED + reason"]
    PU --> RG["🎓 Students register<br/>get QR ticket"]
    RG --> SC["📷 Organizer scans QR at entry"]
```

**Account lifecycle:** sign up (starts as `PENDING`) → admin approves → user can log in with their role.

<br/>

## 🔐 Roles and Permissions

| Capability | 🎓 Student | 🧑‍💼 Organizer | 🛡️ Admin |
|---|:---:|:---:|:---:|
| Browse published events | ✅ | ✅ | ✅ |
| Register and get a QR ticket | ✅ | ✅ | ✅ |
| Create and manage own events | ❌ | ✅ | ✅ |
| Scan QR tickets | ❌ | ✅ | ✅ |
| Approve or reject users | ❌ | ❌ | ✅ |
| Approve or reject events | ❌ | ❌ | ✅ |
| Platform analytics | ❌ | ❌ | ✅ |

> [!IMPORTANT]
> Permissions are enforced **on the server**. Every API route calls `auth()` and checks `session.user.role` before doing any work. Hiding links in the UI is only a convenience.

<br/>

## 🗄️ Data Model

Defined in [`prisma/schema.prisma`](prisma/schema.prisma):

```mermaid
erDiagram
    USER ||--o{ EVENT : organizes
    USER ||--o{ EVENT_REGISTRATION : makes
    USER ||--o{ FORM_SUBMISSION : submits
    EVENT ||--o{ EVENT_REGISTRATION : has
    EVENT ||--o| EVENT_FORM : has
    EVENT_FORM ||--o{ FORM_SUBMISSION : collects
```

- **User:** role (`USER`, `ORGANIZER`, `ADMIN`), approval status, profile, approval tracking
- **Event:** details, type (`COLLEGE`, `PRIVATE`), price, capacity, tags, status, organizer
- **EventForm:** the organizer's custom registration fields, stored as JSON
- **EventRegistration:** unique per user and event, with its own QR code and attendance time
- **FormSubmission:** a user's answers to an event's form, stored as JSON

<br/>

## ⚡ Quick Start

### Prerequisites

- **Node.js** 20 or newer
- **pnpm** (`npm i -g pnpm`)
- A **PostgreSQL** database. A free [Neon](https://neon.tech) project is the easiest option.

### Run it locally

```bash
# 1. Clone and install
git clone https://github.com/JayantDethe26/CampusPulse.git
cd CampusPulse
pnpm install

# 2. Create your env file, then fill it in (see below)
cp .env.example .env          # PowerShell: Copy-Item .env.example .env

# 3. Create the database tables
pnpm prisma generate
pnpm prisma db push

# 4. Start the app (frontend and API together)
pnpm dev
```

Open **http://localhost:3000** 🎉

### Environment variables

| Variable | Required | Description |
|---|:---:|---|
| `DATABASE_URL` | ✅ | PostgreSQL connection string, e.g. `postgresql://USER:PASSWORD@HOST/DB?sslmode=require` |
| `AUTH_SECRET` | ✅ | Random secret for signing sessions. Generate one with `npx auth secret` |
| `AUTH_URL` | ✅ | Base URL of the app: `http://localhost:3000` locally, your Vercel URL in production |
| `NEXT_PUBLIC_APP_URL` | ➖ | Public base URL of the app |

> [!WARNING]
> Never commit your `.env` file or share your secrets.

### Create your first admin

Sign-up blocks self-registering as admin on purpose. To make an admin:

1. Sign up normally with your own email and a strong password.
2. Promote the account in your database (Neon SQL Editor or `pnpm studio`):

```sql
UPDATE users
SET role = 'ADMIN', status = 'APPROVED'
WHERE email = 'you@example.com';
```

3. Log in and choose the **Admin** role.

> [!TIP]
> `prisma/seed.ts` can add demo accounts for local development. Review it and change the default passwords before using it on any public deployment.

<br/>

## 🚀 Deployment

The recommended free setup is **Vercel** (app) + **Neon** (database).

1. Push the repository to GitHub.
2. Create a Neon project and copy its connection string.
3. Create the tables once from your machine, with the production `DATABASE_URL` in `.env`:
   ```bash
   pnpm prisma db push
   ```
4. Import the repo in [Vercel](https://vercel.com). Next.js is detected automatically and the build runs `prisma generate && next build`.
5. Add the environment variables `DATABASE_URL`, `AUTH_SECRET` and `AUTH_URL`.
6. Deploy. Once you have your final URL, set `AUTH_URL` to it and redeploy.

<br/>

## 🗂️ Project Structure

<details>
<summary><b>Click to expand</b></summary>

```
CampusPulse/
├── app/
│   ├── api/                  # Backend route handlers
│   │   ├── auth/             # Auth.js handlers and signup
│   │   ├── events/           # Create, update, delete, status changes
│   │   ├── eoptimise/        # Cached public event list
│   │   ├── registrations/    # Register, check registration
│   │   ├── submissions/      # Custom form answers
│   │   └── users/            # Admin: approve, reject, suspend
│   ├── auth/                 # Login and signup pages
│   ├── dashboard/            # Protected area (events, scanner, analytics, admin)
│   └── event/[id]/           # Event details, registration, QR ticket
├── components/               # UI components (components/ui = shadcn-style primitives)
├── data/                     # User data-access helpers
├── hooks/                    # React Query hooks
├── lib/                      # Auth config, Prisma client, services, Zod schemas
├── prisma/                   # schema.prisma, migrations, seed script
├── stores/                   # Zustand stores
└── types/                    # Shared and NextAuth type declarations
```

</details>

<details>
<summary><b>Available scripts</b></summary>

| Command | What it does |
|---|---|
| `pnpm dev` | Start the dev server (frontend and API) |
| `pnpm build` | Generate the Prisma client and build for production |
| `pnpm start` | Run the production build |
| `pnpm typecheck` | Type-check with TypeScript |
| `pnpm lint` | Run ESLint |
| `pnpm db:push` | Sync `schema.prisma` to the database |
| `pnpm db:seed` | Seed demo data |
| `pnpm studio` | Open Prisma Studio |

</details>

<br/>

## 🗺️ Roadmap

- [ ] Poster image upload (events currently take a poster URL)
- [ ] Google and GitHub sign-in (needs the Auth.js `Account` models in the schema)
- [ ] Email notifications for approvals and registrations
- [ ] Payments for paid events
- [ ] Ownership checks on every event update and delete route
- [ ] Automated tests
- [ ] `ON DELETE CASCADE` on relations for cleaner deletes

<br/>

## 👨‍💻 Author

<div align="center">

**Jayant Dethe**

[![GitHub](https://img.shields.io/badge/GitHub-JayantDethe26-181717?style=for-the-badge&logo=github)](https://github.com/JayantDethe26)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Jayant_Dethe-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jayant-dethe-728a0726a/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-7c3aed?style=for-the-badge&logo=vercel&logoColor=white)](https://jayant--portfolio.vercel.app)

<br/>

⭐ **If you like this project, give it a star!** ⭐

</div>
