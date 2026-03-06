# 🔐 Security & User Roles

HomeLab Dashboard features a robust Role-Based Access Control (RBAC) system designed to keep your infrastructure safe while allowing you to share your dashboard with family, friends, or co-workers.

## 👥 The Role System (Admin vs. User)

The dashboard distinguishes between two types of users:

### 👑 Administrator (`ADMIN`)
The **first user** who registers an account (either via standard email/password or GitHub OAuth) is automatically granted the `ADMIN` role. 
Admins have full, unrestricted access to the dashboard:
* **Docker Control:** Can start, stop, and restart containers.
* **Terminal Access:** Can open the built-in WebSocket terminal to execute commands on the host.
* **Global Settings:** Can add and modify sensitive API keys in the Global Secrets Manager.
* **User Management:** Can view the list of registered users and manage their access.

### 👤 Standard User (`USER`)
Any user who registers *after* the first Admin automatically receives the `USER` role. 
Users are placed in a strict **Read-Only Mode**:
* **No Container Control:** Action buttons for Docker containers are hidden or blocked.
* **No Terminal:** The root terminal widget is completely hidden.
* **Safe Widgets:** They can add widgets (like Proxmox or Pi-hole) to their layout, but they cannot see or extract the API keys used to fetch that data.
* **Layout Isolation:** Each user has their own independent grid layout.

## 📱 Two-Factor Authentication (2FA)

To protect your Admin account from unauthorized access, we highly recommend enabling 2FA.

**How to enable 2FA:**
1. Click on the **User Avatar** in the top right corner and go to **Settings**.
2. Navigate to the **Security** tab.
3. Click **Setup 2FA**.
4. Scan the provided QR code using an authenticator app (e.g., Google Authenticator, Authy, Bitwarden).
5. Enter the 6-digit code to verify and enable the protection.

*Once enabled, the dashboard will gracefully ask for a 6-digit code upon every login attempt.*

## 🐙 GitHub OAuth
You can log in without a password by linking your GitHub account. 
To enable this, make sure you have generated OAuth app credentials in your GitHub Developer Settings and added `GITHUB_ID` and `GITHUB_SECRET` to your `.env` file. Ensure the **Authorization callback URL** in GitHub is set to:
`http://<YOUR_IP_OR_DOMAIN>:<PORT>/api/auth/callback/github`