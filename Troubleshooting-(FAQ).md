# 🛠️ Troubleshooting (FAQ)

Having issues? Here are the most common problems and their solutions.

### ❌ Docker widgets are empty / Terminal isn't working
**Symptom:** The dashboard cannot find any containers, or the terminal says "Connection refused".
**Cause:** The Node.js process does not have permission to read `/var/run/docker.sock`.
**Solution:** If you are running the app directly on the host (not in a container), you must run it with elevated privileges or add your user to the `docker` group:
```bash
sudo usermod -aG docker $USER
```
*(You may need to log out and log back in for this to take effect).*
Alternatively, for quick testing, you can temporarily change the socket permissions (Not recommended for production!):
```bash
sudo chmod 666 /var/run/docker.sock
```

### ❌ NextAuth Error: "OAuthCallback" or "Invalid URL"
**Symptom:** After trying to log in with GitHub, you are redirected to an ugly NextAuth error page.
**Cause:** Your `NEXTAUTH_URL` in the `.env` file does not match the actual URL you are using to access the dashboard.
**Solution:** Make sure your `.env` exactly matches your browser's address bar. 
If you access the site via `http://192.168.x.z:3003`, your `.env` must be:
```env
NEXTAUTH_URL="http://192.168.x.z:3003"
```
*Remember to restart the server after changing the `.env` file!*

### ❌ All my Widgets stopped working (Authentication Errors)
**Symptom:** Widgets that previously worked now show errors, or you see decryption errors in the console.
**Cause:** You changed the `ENCRYPTION_KEY` in your `.env` file. 
**Solution:** The encryption key is used to lock and unlock your Global Secrets. If you change it, the system can no longer decrypt the existing keys in the database. You must revert to the old key, or delete the services from the Admin panel and add them again with the new key active.

### ❌ I forgot my Admin password!
**Solution:** If you configured the `SMTP_EMAIL` and `SMTP_PASSWORD` in your `.env` file, simply click "Forgot Password" on the login screen.
If you didn't configure email, you will need to manually delete your user record from the SQLite database (`dev.db`) using a tool like Prisma Studio:
```bash
npx prisma studio
```
Then, register again. As the first user, you will be granted the `ADMIN` role.