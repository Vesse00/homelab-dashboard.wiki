# 🔄 Updating & Maintenance

Keeping your HomeLab Dashboard up to date is crucial for security and new widget support. Here is how to update your dashboard safely without losing your user accounts, layouts, or Global Secrets.

## 📦 How to Update

Run these commands in the root directory of your `homelab-dashboard` installation:

**1. Pull the latest code from GitHub**
```bash
git pull origin dev
```

**2. Install any new dependencies**
```bash
npm install
```

**3. Apply Database Migrations**
If the new version includes changes to the database structure (like new roles or 2FA fields), you must apply them:
```bash
npx prisma migrate deploy
```
*(Note: Use `deploy` for production environments instead of `dev` to ensure your data is preserved safely).*

**4. Rebuild the application (If running production build)**
```bash
npm run build
```

**5. Restart the dashboard**
Stop your current Node.js process (`Ctrl+C` or via your process manager like PM2/Docker) and start it again:
```bash
npm run dev
# or your production start command
```

## 💾 Backing up your Database
Because HomeLab Dashboard uses a local SQLite database, backing up your entire system is as simple as copying one file.
Your entire configuration, user list, encrypted API keys, and grid layouts are stored in:
```text
prisma/dev.db
```
**Highly Recommended:** Copy this file to a safe location before performing any major version upgrades!