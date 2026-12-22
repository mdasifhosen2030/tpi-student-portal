# TPI Student Portal — starter project
Independent, unofficial institute portal. React/Vite + Tailwind/DaisyUI dependencies, Express, MongoDB and Firebase Authentication. Requires Node.js 20.6+ (22 LTS recommended), MongoDB or Atlas, and a Firebase project. No live hosting or credentials are included. This is a starter, not a production-audited system.

## Setup
1. Create a Firebase project, add a Web app and enable Authentication > Email/Password. Create a service account key in Project settings > Service accounts. Keep its private key on the server only.
2. In `server`, copy `.env.example` to `.env`. Fill in MongoDB URI, Firebase project ID, client email and private key from the service account JSON. Keep the escaped `\n` in the private key. Set CLIENT_ORIGIN to the client URL.
3. In `client`, copy `.env.example` to `.env` and fill in the Firebase web app config. Never put a service account key in the client.
4. In Firebase Authentication > Users, add an admin email and password. Copy its UID into server `.env` as ADMIN_UID. Admin login uses that email and password. Only this UID can administer the portal.
5. Start MongoDB locally or configure Atlas network access and database user. In separate terminals:
   - `cd server && npm install && npm run dev`
   - `cd client && npm install && npm run dev`
6. Open http://localhost:5173. Use Student / Admin Login > Switch to admin. Publish a notice. Register a student from the login page, then approve the student from the admin dashboard. Student login uses the ID and password entered at registration. Student IDs must be 3–40 letters, digits or hyphens. Example: TPI-2026-0001. Firebase uses a synthetic email internally for student ID login.

## Scope and limitations
Public notices, department/semester or individual notices, drafts, attachments, student approval, bookmarks, and basic dashboards are backed by MongoDB. Uploaded attachments are served through an access-controlled endpoint. The sample is not an official government site. Student registration uses a synthetic Firebase email; password recovery, verified contact email, student photo, QR ID cards, teacher roles, full bilingual translation, and automated ID issuance are not implemented. The language toggle covers the main navigation and hero only. Admin approval is required; do not treat self-entered IDs as verified identities. The API and UI should be tested before deployment. For real deployment, add rate limiting, stronger registration verification, file content validation, private object storage, backups, audit logs, password recovery and a privacy policy. Use HTTPS and configure CORS and SPA routing. Local uploads must be on persistent storage. Do not commit `.env` or service account keys. Firebase and MongoDB setup require your own accounts.
