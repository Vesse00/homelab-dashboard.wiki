# 👋 Welcome to the HomeLab Dashboard Wiki!

**HomeLab Dashboard** is a modern, fully responsive, and highly secure command center for your home server. This project was built to automate self-hosted application management while offering a beautiful, intelligent interface with an advanced user role system.

## 🎯 Core Philosophy

1. **Security First:** Our Centralized Secrets Manager (Global Secrets) encrypts all your API keys using **AES-256** in the database. Even if you share your dashboard with other users, your keys remain completely invisible to them.
2. **Automation:** No more manual port entries or searching for icons. Our autodiscovery system integrates directly with the Docker socket, automatically detecting and categorizing your applications.
3. **Multi-User & RBAC:** Share your dashboard with family or co-workers in **Read-Only** mode. As an Administrator, you retain full control over the terminal and container lifecycles.

## 📚 Table of Contents

Choose a topic below to learn more about setting up and using the dashboard:

### 🚀 Getting Started
* **[[Installation & Setup]]** – System requirements, `.env` configuration, and first-time startup.

### 🛡️ Security & Access
* **[[Security & User Roles]]** – How authorization works, setting up 2FA, and the difference between Admin and User roles.
* **[[OAuth & SMTP Configuration]]** – Setup passwordless GitHub login and Google App Passwords for emails.

### 🧩 Integrations
* **[[Global Secrets & Widgets]]** – How to connect external APIs so they work "out-of-the-box" for all users.
* **[[Supported Apps & Autodiscovery]]** – List of officially supported Docker images and how the scanner works.

### 👨‍🔧 Maintenance & Support
* **[[Updating & Maintenance]]** – Safe ways to update the dashboard and backup your database.
* **[[Troubleshooting (FAQ)]]** – Fixing Docker socket permissions, NextAuth errors, and password resets.
* **[[Developer Guide: Creating Widgets]]** – Architecture overview for building your own widgets.

---
*Have an idea for a new feature? Visit the [Issues](https://github.com/Vesse00/homelab-dashboard/issues) tab and share it with us!*