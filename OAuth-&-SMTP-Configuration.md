# 📧 OAuth & SMTP Configuration

To unlock the full potential of HomeLab Dashboard, you can configure GitHub OAuth for passwordless logins and an SMTP server for sending password reset emails.

## 🐙 GitHub OAuth Setup (Passwordless Login)

Allow users to log in securely with a single click using their GitHub accounts.

**Step 1: Create an OAuth App**
1. Go to your GitHub account settings.
2. Navigate to **Developer settings** (at the bottom of the left sidebar) -> **OAuth Apps**.
3. Click **New OAuth App**.

**Step 2: Configure the App**
Fill in the form with your dashboard's details:
* **Application name:** HomeLab Dashboard (or whatever you prefer)
* **Homepage URL:** The base URL of your dashboard (e.g., `http://192.168.1.100:3003`)
* **Authorization callback URL:** *This is the most critical part!* It must end exactly with `/api/auth/callback/github`.
  *Example:* `http://192.168.1.100:3003/api/auth/callback/github`

**Step 3: Update your `.env`**
1. Copy the **Client ID**.
2. Click **Generate a new client secret** and copy the generated key.
3. Open your `.env` file and add these variables:
```env
GITHUB_ID="your_client_id_here"
GITHUB_SECRET="your_client_secret_here"
```
*Restart your dashboard server. The "Login with GitHub" button will now be fully functional!*

---

## ✉️ Google SMTP Setup (Gmail)

If you want the dashboard to send password reset links, you need an SMTP server. If you are using Gmail, your standard account password will **not** work due to Google's strict security policies. You must use an **App Password**.

**Step 1: Enable 2-Step Verification**
1. Go to your Google Account management page (`myaccount.google.com`).
2. Navigate to the **Security** tab.
3. Ensure that **2-Step Verification** is turned ON. (App Passwords are not available without it).

**Step 2: Generate an App Password**
1. In the search bar at the top of your Google Account settings, type **App passwords**.
2. Create a new app password (you can name it "HomeLab Dashboard").
3. Google will display a 16-character password in a yellow box (e.g., `abcd efgh ijkl mnop`).

**Step 3: Update your `.env`**
Take your standard Gmail address and the 16-character password (you can remove the spaces) and add them to your `.env` file:
```env
SMTP_EMAIL="your.email@gmail.com"
SMTP_PASSWORD="abcdefghijklmnop"
```
*Now, when a user clicks "Forgot Password" on the login screen, they will receive a secure reset link directly in their inbox!*