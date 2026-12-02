# LMM Election Portal

## Local Cloudflare Worker backend

This project uses a Cloudflare Worker API, D1 for structured records, and a private R2 bucket for Form 34A scans. The setup below runs locally only; it does not create Cloudflare account resources or deploy the Worker.

Requirements: Node.js 20 or later and npm.

```powershell
npm.cmd install
Copy-Item .dev.vars.example .dev.vars
npm.cmd run generate-hmac-key
```

Paste the generated key into `DATA_HMAC_KEY` in `.dev.vars`. Generate a salted PBKDF2 admin password hash with a hidden interactive prompt:

```powershell
npm.cmd run generate-admin-hash
```

Paste the printed `ADMIN_PASSWORD_HASH=...` value into `.dev.vars`. The password must be at least 16 characters. Keep `.dev.vars` private; it is excluded from Git and static asset uploads.

Apply the local D1 migration and start the Worker:

```powershell
npm.cmd run db:migrate:local
npm.cmd run dev
```

Open the local URL Wrangler prints (normally `http://localhost:8787`). Local D1 and R2 data persist under Wrangler's `.wrangler` directory. No real voter or election data is seeded.

## Backend behavior and safety gates

- Admin sessions use an HTTP-only, SameSite=Strict cookie, expire after eight hours, and are rate-limited in D1. The admin PBKDF2 hash is a Worker secret (`ADMIN_PASSWORD_HASH`); keyed National ID digests and session/IP hashes use `DATA_HMAC_KEY`.
- Registration submissions are stored as **pending verification**. The server stores no raw National ID, biometric/face data, document image, or OCR text.
- Voter verification and online ballot casting return HTTP 503 until real identity/SMS verification and secret-ballot controls are implemented. The registration page does not collect document images, OCR text, biometric data, or face data.
- Form 34A metadata and rejected-vote totals are saved to D1; scans are stored in the R2 binding and are retrievable only by an authenticated admin. Public tally endpoints expose aggregate counts and station metadata, not scan keys or files. The portal does not verify scan authenticity or publish official final results.
- The `ballots` table is intentionally unused while casting is disabled. Ballot records have no voter identifier.
- This is a development foundation, not a certified election system. Before any real election use, configure and audit a real verification provider, admin identity/access controls, data retention and recovery, operational monitoring, election rules, and deployment security.

## API checks

With the local Worker running and `.dev.vars` configured:

```powershell
$env:API_TEST_ADMIN_PASSWORD = Read-Host "Local admin password"
npm.cmd run test:api
Remove-Item Env:API_TEST_ADMIN_PASSWORD
```

The test submits synthetic records to local D1/R2 state and checks authentication, registration gating, Form 34A tallying, private scan access, and logout. It is restricted to loopback HTTP URLs and must not be pointed at a deployed service. Synthetic records persist in local state; remove them after testing before using the local portal with other data.
