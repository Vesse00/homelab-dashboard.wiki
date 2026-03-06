# 🚀 Installation & Setup

This guide will walk you through setting up the HomeLab Dashboard in your environment. Before you begin, ensure your server meets the minimal requirements.

## 📋 System Requirements

For the application and container discovery features to work properly, you need:
* **Node.js** installed (version `18.x` or higher).
* **NPM** (Node Package Manager).
* A running **Docker** environment with access to `/var/run/docker.sock`.
* **Root / Sudo** privileges (The dashboard needs to read the Docker socket).

## 🛠️ Step-by-Step Guide

### 1. Clone the Repository
Clone the latest version of the project directly from GitHub and navigate to the application folder:

```bash
git clone https://github.com/Vesse00/homelab-dashboard.git
cd homelab-dashboard
```

### 2. Install Dependencies
Install all required frontend and backend packages (including Prisma, xterm.js, next-auth):

```bash
npm install
```

### 3. Environment Configuration (.env)
The application requires an `.env` file to manage cryptography, sessions, and the database. Create a `.env` file in the root directory and populate it with the following data:

```env
# 1. Database
DATABASE_URL="file:./dev.db"

# 2. Session Security (Required!)
# Generate your own strong key using: openssl rand -base64 32
NEXTAUTH_SECRET="your_very_long_and_unique_string_here"

# Enter the URL where the Dashboard will be accessible (including port)
NEXTAUTH_URL="[http://192.168.1.100:3003](http://192.168.1.100:3003)"

# 3. GLOBAL SECRETS - Key Encryption (Required!)
# WARNING: This key MUST be EXACTLY 32 CHARACTERS long. 
# If you lose it, all saved widget tokens will stop working!
ENCRYPTION_KEY="12345678901234567890123456789012"

# 4. GitHub OAuth Login (Optional)
GITHUB_ID="your_github_client_id"
GITHUB_SECRET="your_github_client_secret"

# 5. Notifications and Password Reset (Optional)
SMTP_EMAIL="your.email@gmail.com"
SMTP_PASSWORD="google-app-password"
```

### 4. Database Initialization
HomeLab Dashboard uses Prisma ORM and a local SQLite database (`dev.db`). Before running the application, you must build the table structure:

```bash
npx prisma migrate dev --name init
```
*This command generates the Prisma client and applies all the latest schema migrations.*

### 5. Starting the Application
Our project uses an integrated script that simultaneously starts the Next.js app and the independent WebSockets server for the built-in Terminal. Run everything with:

```bash
npm run dev
```

Once you see the startup messages in your console indicating the server is running on port `3003`, open your browser and enter your address (e.g., `http://localhost:3003`).

> 💡 **Important:** The first user to register in the system (or log in via GitHub) automatically receives the **ADMIN** role. Subsequent users will be treated as standard users (USER). Read more about this in the [[Security & User Roles]] section.