# 🔑 Global Secrets & Widgets

One of the most powerful features of HomeLab Dashboard is the **Global Secrets Manager**. It centralizes API keys, IP addresses, and tokens so you never have to paste them into individual widgets again.

## 🛡️ The Philosophy: AES-256 Encryption
We take your security seriously. API keys (like your Proxmox token or Home Assistant Long-Lived Access Token) give immense power over your network. 
* **Database Encryption:** Before any token is saved to the SQLite database, it is encrypted using **AES-256-CBC** with the `ENCRYPTION_KEY` you provided in your `.env` file.
* **Zero Client Exposure:** The frontend client (your browser) never receives the raw API keys. The Next.js backend securely decrypts the key in memory, fetches the data from your service (e.g., Pi-hole), and sends only the safe, sanitized statistics back to the browser.

## ⚙️ How to configure a Service globally

As an `ADMIN`, setting up global credentials is a simple process using our built-in discovery tools:

**Step 1: Scan for Services (Detect Button)**
1. Click the **Detect** button on your dashboard.
2. The system will actively scan your Docker environment and automatically find supported applications.
3. It will add these discovered services to your internal inventory, instantly pre-filling their IP addresses and exposed ports.

**Step 2: Add Credentials (Widget Gallery)**
1. Click the **Add** button on your dashboard to open the Widget Gallery.
2. Browse or search for the integration you just discovered (e.g., AdGuard Home).
3. Click the **Edit** icon (pencil) directly on the widget's tile in the gallery.
4. A secure modal will appear. The base URL (IP and Port) will already be pre-filled from the detection phase (though you can modify it if needed).
5. Enter the required API Key, Token, or Password for that service.
6. Save the configuration.

## 🧩 Adding "Out-of-the-Box" Widgets
Once a service is configured globally by the Admin, it becomes available for all users.
When a standard `USER` clicks "Add" and places the "AdGuard Home" widget on their dashboard, **it will work instantly**. They do not need to know the password, and they cannot view, edit, or extract the API key from the widget's settings.