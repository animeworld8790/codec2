# CloudVault: Enterprise Cloud Document Management System

CloudVault is a production-grade Enterprise Cloud Document Management System designed for highly secure and collaborative corporate environments. 

## Architectural Overview

```mermaid
graph TD
    Client[Next.js 15 App Router] <-->|Socket.io / HTTP| Express[Express.js / Node.js Server]
    Express <-->|Prisma ORM| DB[(PostgreSQL Database)]
    Express <-->|AWS SDK| S3[AWS S3 Bucket / Local Storage Fallback]
```

## Technology Stack
- **Frontend**: Next.js 15 (App Router), React.js, Tailwind CSS v4, Lucide Icons, Recharts (Analytics).
- **Backend**: Node.js, Express.js (TypeScript), Socket.io (Real-time presence & discussions), Prisma ORM.
- **Database**: PostgreSQL (Prisma Client).
- **Storage**: AWS S3 client integration with local disk filesystem fallback.
- **Authentication**: Stateful JWT Tokens, Role-Based Access Control (Admin, Editor, Viewer).

---

## Directory Structure

```text
cloudvault/
├── docker-compose.yml       # PostgreSQL Docker Configuration
├── README.md                # Deployment Guide & Documentation
├── server/                  # Backend Express Server
│   ├── package.json         # Node dependencies
│   ├── tsconfig.json        # TS compiler configuration
│   ├── prisma/
│   │   ├── schema.prisma    # PostgreSQL Schema
│   │   └── seed.ts          # Seed script (Admin, Editor, Viewer)
│   └── src/
│       ├── index.ts         # Application root entry
│       ├── config/          # DB, S3, and Socket configurations
│       ├── middleware/      # JWT validation & RBAC rules
│       ├── controllers/     # Auth, document, comments controllers
│       ├── routes/          # REST API endpoints mapping
│       └── utils/           # Logger, Audit log helper, Permissions ACL
└── client/                  # Frontend Next.js Client
    ├── package.json         # React dependencies
    └── src/
        ├── app/             # App Router pages
        ├── components/      # Reusable modals (ShareModal, MoveModal)
        └── lib/             # API request and Socket.io clients
```

---

## API Endpoints List

### Authentication
- `POST /api/auth/register` - Register a new account.
- `POST /api/auth/login` - Sign in to retrieve a JWT token.
- `POST /api/auth/forgot-password` - Bypass recovery or trigger SMTP mockup.
- `POST /api/auth/logout` - Secure session logout with audit.
- `GET /api/auth/me` - Fetch logged-in user profile.

### Document & Folder Management
- `GET /api/documents/contents` - List folders/files (supports `?parentId=<id>` query).
- `POST /api/documents/folder` - Create a new directory.
- `POST /api/documents/upload` - Upload document binary (Memory Multer).
- `POST /api/documents/upload-version/:id` - Upload a new version for an existing document.
- `GET /api/documents/download/:id` - Download document file (signed URL).
- `DELETE /api/documents/:id` - Delete document and all version keys (Admin only).
- `POST /api/documents/move` - Relocate document or folder.
- `GET /api/documents/versions/:id` - Fetch version history list.
- `POST /api/documents/restore/:id` - Restore document to an older version.

### Sharing & ACL Permissions
- `POST /api/shares/share` - Grant VIEW, EDIT, or ADMIN access to a user by email.
- `POST /api/shares/public-link` - Toggle document public share link.
- `DELETE /api/shares/permission/:permissionId` - Revoke shared permission.
- `GET /api/shares/shared-users` - Fetch list of users with access.

### Public Links (No Auth Required)
- `GET /api/documents/public/details/:id` - Fetch public file details.
- `GET /api/documents/public/download/:id` - Download public document.

### Real-Time Collaborations
- `GET /api/comments/:documentId` - Fetch comment threads.
- `POST /api/comments/:documentId` - Post comment (broadcasts to Socket.io room).

### Management & Analytics
- `GET /api/analytics` - Return storage metrics, upload trends (Editor/Admin).
- `GET /api/audit` - Return activity logging records (Admin only).
- `GET /api/notifications` - Fetch user alerts feed.

---

## Deployment & Setup Guide

### 1. Run Database (Docker Compose)
Start the PostgreSQL container:
```bash
docker-compose up -d
```

### 2. Configure Backend Server
Navigate to the `/server` folder and create a `.env` file:
```env
PORT=5000
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/cloudvault?schema=public"
JWT_SECRET="cloudvault-super-secret-key-for-jwt-tokens-2026"
JWT_EXPIRES_IN="7d"

# AWS S3 Settings (Leave empty to use local filesystem fallback)
AWS_ACCESS_KEY_ID=""
AWS_SECRET_ACCESS_KEY=""
AWS_REGION="us-east-1"
AWS_S3_BUCKET="cloudvault-storage"

# Fallback Local Storage
LOCAL_STORAGE_DIR="./uploads"
```

Install packages, migrate schema, and seed default accounts:
```bash
npm install
npm run prisma:generate
npx prisma migrate dev --name init
npx prisma db seed
```

Run the backend Express server in development mode:
```bash
npm run dev
```
The server will run on `http://localhost:5000`.

### 3. Configure Frontend Client
Navigate to the `/client` folder and run dependencies installation:
```bash
npm install
```

Start the Next.js development server:
```bash
npm run dev
```
The client app will run on `http://localhost:3000`.

---

## Evaluation Credentials
Once the database is seeded (`npx prisma db seed`), use these credentials to sign in and test roles:
1. **Admin**: `admin@cloudvault.com` (Password: `admin123`)
2. **Editor**: `editor@cloudvault.com` (Password: `editor123`)
3. **Viewer**: `viewer@cloudvault.com` (Password: `viewer123`)
