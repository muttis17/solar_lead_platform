# ☀️ Apna Bazaar® Solar Solution — Lead & Operations Management Platform

A high-performance full-stack web application designed for **Apna Bazaar® Solar Solution** to capture solar installation leads from online ads, assign field workers, track sales pipelines, send automated WhatsApp notifications, and securely manage operations.

---

## 📑 Server Maintenance Documentation Index

Everything you need to operate, maintain, back up, and secure this server has been prepared:

| Guide | Description |
| :--- | :--- |
| 🛠️ **[Server Maintenance Guide](docs/SERVER_MAINTENANCE_GUIDE.md)** | Daily health checks, PM2 process management, auto-boot on Windows restart, updating code, and troubleshooting common errors. |
| 💾 **[Database Backup & Restore](docs/DATABASE_BACKUP_AND_RESTORE.md)** | Step-by-step instructions for automated daily SQL dumps, manual backups, and complete disaster recovery. |
| 🔐 **[User Access & Security Guide](docs/USER_ACCESS_AND_SECURITY.md)** | Managing field workers from Admin Settings, password reset procedures, rate-limiting, and RBAC authorization tiers. |
| 🌐 **[Networking & Remote Access](docs/NETWORKING_AND_REMOTE_ACCESS.md)** | Office Wi-Fi/LAN access setup, static IP configuration, Windows Firewall rules, and 24/7 Cloudflare Tunnel internet deployment. |
| 💬 **[WhatsApp Cloud API Setup](docs/WHATSAPP_SETUP.md)** | Moving from SIMULATION mode to LIVE Meta WhatsApp Cloud API messages and setting up webhooks. |

---

## ⚡ 1-Click Automation Scripts

Inside the `scripts/` directory:
* **`scripts\start-platform.bat`**: 1-click startup for PostgreSQL, backend API, and frontend server.
* **`scripts\stop-platform.bat`**: 1-click clean shutdown of all platform services.
* **`scripts\backup-database.bat`**: 1-click instant timestamped database backup to `backups/`.
* **`scripts\check-status.bat`**: Quick server diagnostics (database, listening ports, and API health).

---

## 🔐 System Credentials Reference

### 👑 Owner / Admin Accounts (Full Authority)
* **Admin 1**: `AR7K9X2` | Ranjit Singh Judge | Password: `Ranj@@1985`
* **Admin 2**: `AH4M1B8` | Harjinder Singh Judge | Password: `Harj@@1985`

### 👷 Worker Accounts (Restricted to Assigned Leads)
* Usernames: `WR2P5T9`, `WA8F3N6`, `WB1V7Q4`, `WC9L2J5`, `WD6H8M3`, `WE3K4R1`, `WF5B9X7`, `WG2T6P4`
* Password Pattern: `W@rk<USERNAME>25` (e.g. `W@rkWR2P5T925`)
* *Can be edited or passwords reset by Admins in the `/settings` Worker Accounts panel.*

---

## 🚀 Quick Start for Development / Manual Run

```powershell
# 1. Install dependencies across client and server
npm install

# 2. Build production assets
npm run build --workspace=server
npm run build --workspace=client

# 3. Seed initial admin and worker credentials
npm run db:seed

# 4. Start development mode
npm run dev
```

### URLs:
* **Admin & Operations Dashboard**: [http://localhost:5173](http://localhost:5173)
* **Public Solar Inquiry Form**: [http://localhost:5173/form](http://localhost:5173/form)
* **Backend Health API**: [http://localhost:5000/api/health](http://localhost:5000/api/health)

---

## 🏗️ Architecture

```
solar-lead-platform/
├── client/                     # Frontend (React 18, Vite, Tailwind CSS)
│   ├── src/pages/              # Dashboard, Leads, Settings, User Management
│   └── src/lib/auth.tsx        # Auth Context with session restoration guard
├── server/                     # Backend API (Node.js, Express, TypeScript, Prisma)
│   ├── src/modules/auth/       # Authentication (JWT, bcrypt, rate limiting)
│   ├── src/modules/leads/      # Lead lifecycle & assignment
│   ├── src/modules/settings/   # Company & WhatsApp settings
│   └── src/modules/users/      # Worker and Admin management
├── docs/                       # Complete maintenance & setup documentation
├── scripts/                    # 1-Click Windows maintenance batch files
└── backups/                    # Automated database snapshots
```
