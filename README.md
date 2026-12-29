<h1 align="center">Vault</h1>

<p align="center">A password manager and 2FA authenticator where the server only stores ciphertext for your secrets.</p>

<p align="center"><img src="docs/images/passwords.png" width="100%" alt="Vault password list, unlocked"></p>

I built it to learn how password managers work. Usernames, passwords and TOTP secrets are encrypted in the browser with a key made from your master password. The server never receives that password.

<p align="center"><img src="docs/images/totp.png" width="100%" alt="Vault TOTP screen with live codes"></p>

## What the server sees

This is what the browser sends when you save a password (values shortened):

```json
{
  "serviceName": "github.com",
  "loginUsernameEncrypted": "2d0d84c3f1d24434...",
  "loginPasswordEncrypted": "038202ff2973d9fd...",
  "passwordIv": "28cc250c44b741ac...",
  "passwordAuthTag": "807060eb290f98e2...",
  "salt": "1074cc3f5f7bd4a7..."
}
```

`serviceName` is **not** encrypted, so whoever runs the server can see which sites you have saved.

## How the encryption works

| Step | Detail |
|---|---|
| Key | PBKDF2-SHA256, 100,000 iterations, with a random 32-byte salt per entry |
| Encryption | AES-256-GCM through the browser's WebCrypto API, with a new IV per field |
| Master password | Kept in memory only. Reloading the page locks the vault |
| Account password | Separate from the master password, hashed with bcrypt |
| Session | JWT that expires after one hour |

There is no recovery. If you forget the master password, the data cannot be decrypted.

## Features

- Passwords with search, copy, show and hide, and favorites
- TOTP codes generated in the browser
- Audit log of sign-ins and new entries, visible to admins ([setup](ADMIN_SETUP.md))

## Run it

You need Node.js and PostgreSQL.

```bash
# backend, on http://localhost:3001
cd backend
npm install
cp .env.example .env      # set DATABASE_URL and JWT_SECRET
npm run migrate
npm run dev
```

```bash
# frontend, on http://localhost:3000
cd frontend
npm install
npm run dev
```

**Stack:** Next.js 15, React 19, Tailwind CSS, Express 5, Prisma and PostgreSQL.

---

This is a study project and has not had a security audit. Please don't keep your real passwords in it. The screenshots use sample data.
