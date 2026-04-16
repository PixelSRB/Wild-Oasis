# 🌿 The Wild Oasis — Customer Website

A full-stack hotel booking web application built with **Next.js 14**, **Supabase**, and **NextAuth v5**. Guests can browse cabins, make reservations, and manage their bookings after signing in with Google.

---

## 🚀 Tech Stack

- **Next.js 14** (App Router, Server Components, Server Actions)
- **Supabase** (PostgreSQL database + storage)
- **NextAuth v5** (Google OAuth authentication)
- **Tailwind CSS** (styling)
- **date-fns** + **react-day-picker** (date handling)
- **Heroicons** (icons)

---

## ✨ Features

- Browse all available cabins with pricing and details
- Filter cabins by capacity
- View cabin availability via an interactive date picker
- Sign in with Google OAuth
- Create, edit, and delete reservations
- Manage guest profile (name, nationality, ID number)
- Protected account area (middleware-based auth guard)

---

## 📦 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/the-wild-oasis-website.git
cd the-wild-oasis-website
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up environment variables

Create a `.env.local` file in the root of the project and fill in your values:

```dotenv
# Supabase — https://supabase.com → Settings → API
SUPABASE_URL=your_supabase_project_url
SUPABASE_ANON_KEY=your_supabase_anon_key

# NextAuth
AUTH_SECRET=any_random_secret_string
NEXTAUTH_URL=http://localhost:3000
AUTH_TRUST_HOST=true

# Google OAuth — https://console.cloud.google.com
AUTH_GOOGLE_ID=your_google_client_id
AUTH_GOOGLE_SECRET=your_google_client_secret
```

#### Where to find these values:

**Supabase:**
1. Go to [supabase.com](https://supabase.com) and open your project
2. Navigate to **Settings → API**
3. Copy the **Project URL** → `SUPABASE_URL`
4. Copy the **anon public** key (the long `eyJ...` token) → `SUPABASE_ANON_KEY`

> ⚠️ On the free Supabase plan, projects automatically pause after ~1 week of inactivity. If the app stops loading data, go to your Supabase dashboard and click **"Restore project"**.

**Google OAuth:**
1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a new project (or select an existing one)
3. Navigate to **APIs & Services → Credentials → Create Credentials → OAuth 2.0 Client ID**
4. Set the authorized redirect URI to: `http://localhost:3000/api/auth/callback/google`
5. Copy the **Client ID** → `AUTH_GOOGLE_ID`
6. Copy the **Client Secret** → `AUTH_GOOGLE_SECRET`

**AUTH_SECRET:**
Any random string. You can generate one with:
```bash
openssl rand -base64 32
```

---

### 4. Run the project

#### Development mode (recommended for local work):
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser. The server supports hot reload — changes are reflected instantly without restarting.

#### Production mode (to test the final build locally):
```bash
npm run prod
```
This builds the app and starts the production server in one command.

---

## 🛠️ Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server with hot reload |
| `npm run build` | Build the application for production |
| `npm run start` | Start the production server (requires `build` first) |
| `npm run prod` | Build and start the production server in one command |
| `npm run lint` | Run ESLint to check for code issues |

---

## 📁 Project Structure

```
app/
├── _components/     # Shared UI components
├── _lib/            # Supabase client, data fetching, auth, server actions
├── account/         # Protected account pages (reservations, profile)
├── cabins/          # Cabin listing and detail pages
├── about/           # About page
├── login/           # Login page
├── api/             # API routes
├── layout.js        # Root layout
└── page.js          # Home page
```

---