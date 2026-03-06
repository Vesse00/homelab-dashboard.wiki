# 👋 Welcome to the HomeLab Dashboard Wiki!

**HomeLab Dashboard** is a modern, fully responsive, and highly secure command center for your home server. This project was built to automate self-hosted application management while offering a beautiful, intelligent interface with an advanced user role system.

## 🎯 Core Philosophy

1. **Security First:** Our Centralized Secrets Manager (Global Secrets) encrypts all your API keys using **AES-256** in the database. Even if you share your dashboard with other users, your keys remain completely invisible to them.
2. **Automation:** No more manual port entries or searching for icons. Our autodiscovery system integrates directly with the Docker socket, automatically detecting and categorizing your applications.
3. **Multi-User & RBAC:** Share your dashboard with family or co-workers in **Read-Only** mode. As an Administrator, you retain full control over the terminal and container lifecycles.

## 📚 Table of Contents

Choose a topic below to learn more about setting up and using the dashboard:

* 🚀 **[[Installation & Setup]]** – System requirements, `.env` configuration, and first-time startup.
* 🔐 **[[Security & User Roles]]** – How authorization works, setting up 2FA, and the difference between Admin and User roles.
* 🔑 **[[Global Secrets & Widgets]]** – How to connect external APIs (Proxmox, Pi-hole, Uptime Kuma) so they work "out-of-the-box" for all users.
* 🛠️ **[[Troubleshooting (FAQ)]]** – What to do if Docker socket permissions fail, how to reset passwords, and reading logs.

---
*Have an idea for a new feature? Visit the [Issues](https://github.com/Vesse00/homelab-dashboard/issues) tab and share it with us!*