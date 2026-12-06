# Threads — Full-Stack Discussion Platform

![Next.js](https://img.shields.io/badge/Next.js-13.4-000000?style=flat-square&logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.1-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Clerk](https://img.shields.io/badge/Auth-Clerk-6C47FF?style=flat-square)

A full-stack threaded discussion platform where users publish posts, reply in nested conversations, join communities, and manage their profiles. Built with Next.js 13 App Router, TypeScript, MongoDB, Clerk authentication, UploadThing, and Tailwind CSS.

---

## Architecture

```mermaid
flowchart TB
    Client["Next.js App Router UI\n((auth) & (root) routes)"]
    Auth["Clerk Auth + Middleware\n(middleware.ts)"]
    Webhook["Clerk Webhook\n(/api/webhook/clerk)"]
    Upload["UploadThing\n(/api/uploadthing)"]
    Actions["Server Actions\n(thread, user, community)"]
    DB[("MongoDB\n(User, Thread, Community)")]

    Client --> Auth
    Client -->|Forms & Mutations| Actions
    Client -->|Profile Images| Upload
    Auth -->|Organization Events| Webhook
    Webhook --> Actions
    Actions --> DB
```

---

## Features

- **Authentication & Onboarding:** Sign up and sign in via Clerk, followed by an onboarding flow to configure username, bio, and profile picture.
- **Threaded Conversations:** Create top-level threads and reply with nested comments; view parent and child thread hierarchies.
- **Communities:** Create and manage communities, invite members via Clerk organization webhooks, and post threads scoped to a community.
- **Search & Discovery:** Search users and communities with pagination support.
- **Activity Feed:** View replies and interactions on your threads in the `/activity` route.
- **Responsive Navigation:** Adaptive top bar, left sidebar, right suggested-users/communities sidebar, and mobile bottom bar.

---

## Data Flow (Creating & Replying to a Thread)

```mermaid
sequenceDiagram
    participant U as User
    participant F as PostThread / Comment Form
    participant V as Zod Validation
    participant A as thread.actions.ts
    participant M as MongoDB

    U->>F: Submit thread or reply
    F->>V: Validate payload (text, userId)
    V-->>F: Validated data
    F->>A: createThread() / addCommentToThread()
    A->>M: Save Thread & update User / Community refs
    M-->>A: Persisted document
    A-->>F: Revalidate path & update UI
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework** | Next.js 13 (App Router, Server Actions), React 18, TypeScript |
| **Styling & UI** | Tailwind CSS, Radix UI primitives, Lucide Icons |
| **Authentication** | Clerk (`@clerk/nextjs`), Svix (webhook verification) |
| **Database** | MongoDB, Mongoose |
| **File Storage** | UploadThing |
| **Forms & Validation** | React Hook Form, Zod |

---

## Project Structure

```text
threads/
├── app/
│   ├── (auth)/               # Sign-in, sign-up, and onboarding pages
│   ├── (root)/               # Home feed, create-thread, thread/[id], search, activity, communities, profile
│   └── api/
│       ├── uploadthing/      # File upload route handlers
│       └── webhook/clerk/    # Clerk organization webhook handler
├── components/
│   ├── cards/                # ThreadCard, UserCard, CommunityCard
│   ├── forms/                # AccountProfile, PostThread, Comment, DeleteThread
│   ├── shared/               # Topbar, LeftSidebar, RightSidebar, Bottombar, Pagination, Searchbar
│   └── ui/                   # Reusable UI components
├── lib/
│   ├── actions/              # Server actions (thread, user, community)
│   ├── models/               # Mongoose models (Thread, User, Community)
│   ├── validations/          # Zod schemas
│   ├── mongoose.ts           # MongoDB connection helper
│   └── uploadthing.ts
└── middleware.ts             # Clerk route protection
```

---

## Getting Started

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Create a `.env.local` file in the project root:

```env
MONGODB_URL=your_mongodb_connection_string
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
NEXT_CLERK_WEBHOOK_SECRET=your_clerk_webhook_secret
UPLOADTHING_SECRET=your_uploadthing_secret
UPLOADTHING_APP_ID=your_uploadthing_app_id
```

### 3. Run the Development Server

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.
