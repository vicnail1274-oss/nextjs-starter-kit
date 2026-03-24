# Next.js Starter Kit

![Next.js](https://img.shields.io/badge/Next.js-14-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-38bdf8?logo=tailwindcss)
![Prisma](https://img.shields.io/badge/Prisma-5-2D3748?logo=prisma)
![License](https://img.shields.io/badge/license-MIT-green)

A production-ready Next.js 14 starter with Auth, Database, and Styling pre-configured. Skip the boilerplate and ship faster.

---

## What's Included

| Feature | Stack |
|---------|-------|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript 5 |
| Styling | Tailwind CSS 3 |
| Database ORM | Prisma 5 + PostgreSQL |
| Authentication | NextAuth.js v5 |
| Linting | ESLint + Prettier |
| Git Hooks | Husky + lint-staged |

---

## Quick Start

```bash
# Use this template
gh repo create my-app --template vicnail1274-oss/nextjs-starter-kit --public

# Or clone directly
git clone https://github.com/vicnail1274-oss/nextjs-starter-kit my-app
cd my-app

# Install dependencies
npm install

# Set up environment
cp .env.example .env.local
# Edit .env.local with your database URL and auth secrets

# Run database migrations
npx prisma migrate dev

# Start development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Project Structure

```
src/
├── app/                    # Next.js App Router pages
│   ├── (auth)/             # Auth routes (login, register)
│   ├── (dashboard)/        # Protected dashboard routes
│   └── api/                # API route handlers
├── components/             # Reusable UI components
│   ├── ui/                 # Base UI components
│   └── forms/              # Form components
├── lib/                    # Utilities and configuration
│   ├── auth.ts             # NextAuth configuration
│   ├── db.ts               # Prisma client
│   └── utils.ts            # Helper functions
├── types/                  # TypeScript type definitions
└── middleware.ts            # Auth middleware
prisma/
└── schema.prisma           # Database schema
```

---

## Environment Variables

```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/mydb"

# NextAuth
NEXTAUTH_SECRET="your-secret-here"
NEXTAUTH_URL="http://localhost:3000"

# OAuth Providers (optional)
GITHUB_CLIENT_ID=""
GITHUB_CLIENT_SECRET=""
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""
```

---

## Scripts

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint
npm run type-check   # Run TypeScript compiler check
npm run db:migrate   # Run Prisma migrations
npm run db:studio    # Open Prisma Studio
```

---

## Deploy

### Vercel (Recommended)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/vicnail1274-oss/nextjs-starter-kit)

1. Click the button above
2. Add your environment variables in Vercel dashboard
3. Deploy — Vercel auto-detects Next.js

### Manual Deploy

```bash
npm run build
npm run start
```

---

## Useful Dev Tools

Speed up your workflow with these free tools from **[DevPlaybook](https://devplaybook.cc)**:

- [JSON Formatter](https://devplaybook.cc/tools/json-formatter) — Format and validate API responses
- [JWT Decoder](https://devplaybook.cc/tools/jwt-decoder) — Debug NextAuth tokens instantly
- [Environment Variable Generator](https://devplaybook.cc/tools/env-generator) — Generate secure secrets
- [Regex Tester](https://devplaybook.cc/tools/regex-tester) — Test route patterns
- [All 40+ tools →](https://devplaybook.cc)

---

## Contributing

Pull requests are welcome. For major changes, open an issue first.

## License

[MIT](LICENSE)
