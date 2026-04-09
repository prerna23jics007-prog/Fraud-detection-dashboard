# Fraud-detection-dashboard
Vault Analytics is a data science and cybersecurity project focused on analyzing cryptocurrency transactions to detect anomalies and potential fraud. It combines data preprocessing, pattern analysis, and visualization to monitor trends, identify risks, and support secure, data-driven decision-making.

# Welcome to your Vault Analytics project
## Project info

# Vault Analytics

Vault Analytics is a front-end demo app that simulates secure processing of transactional data and demonstrates client-side encryption using modern browser crypto APIs. This repository contains a React + TypeScript UI built with Vite and Tailwind CSS. The project includes a simple in-browser hybrid-encryption flow (AES-GCM for payloads, RSA-OAEP for key wrapping) and persists the RSA key pair in IndexedDB for demo convenience.

---

## Quick Links

- Repo root: this README
- Dev server: npm run dev

---

## Features implemented in this repo

- Demo dataset generation and preview
- Client-side encryption using Web Crypto (SubtleCrypto)
	- AES-256-GCM for encrypting payloads (fast, authenticated encryption)
	- RSA-OAEP (RSA-4096) for wrapping AES keys
	- IndexedDB persistence for the RSA keypair (demo convenience)
- Logs and UI showing encryption steps
- Cyber-themed favicon and app title

---

## Tech stack

- Frontend: React + TypeScript
- Bundler / dev server: Vite
- Styling: Tailwind CSS
- UI primitives: shadcn-ui components (Radix + Tailwind)
- Testing: Vitest (unit tests), Playwright fixtures included
- Cryptography: Web Crypto API (SubtleCrypto) in the browser

---

## Cryptography — algorithms and roles

This project demonstrates and documents the following algorithms and primitives. Where applicable, the repo implements the algorithm or a recommended hybrid pattern.

- AES-256-GCM (Authenticated Symmetric Encryption)
	- Role in repo: Used to encrypt transaction fields (nameOrig / nameDest) in the browser.
	- Why: AES-GCM provides confidentiality and integrity/authentication with good performance and native browser support.

- RSA-OAEP (RSA encryption with OAEP padding)
	- Role in repo: Used to wrap (encrypt) the AES symmetric key with an RSA public key. The RSA keypair is generated in the browser and persisted to IndexedDB for demo flows.
	- Notes: RSA-4096 is used in the demo for stronger margins, but RSA-2048 or ECDH-based key exchange are reasonable and faster alternatives in production.

- ECDH / X25519 (Elliptic-curve Diffie-Hellman)
	- Role in real-world systems: Efficient key agreement between parties to derive shared symmetric keys (recommended for modern systems).
	- Not implemented in this demo, but recommended when you need secure key agreement and better performance than RSA key wrapping.

- Classic Diffie-Hellman (finite-field)
	- Role: Historical key exchange algorithm; largely superseded by ECDH / X25519 in modern applications due to performance and smaller key sizes.

- Hashing: SHA-256
	- Role: Used as the hash algorithm in RSA-OAEP and for general integrity checks. Avoid using raw hashes as authentication — prefer AEAD algorithms (AES-GCM).

Recommended hybrid pattern (used in this project)
- Generate a fresh random AES-256-GCM key per batch or payload.
- Encrypt data with AES-GCM.
- Wrap the AES key using the recipient's RSA public key (RSA-OAEP) or derive a shared key with ECDH/X25519 and then encrypt the AES key.

Security note: In production, avoid exporting private keys, use non-exportable keys (OS keystores or HSM/KMS). This demo persists JWKs in IndexedDB for convenience and testing only.

---

## Project structure (high level)

- public/ — static assets (favicon, placeholder images)
- src/
	- components/ — UI components and shared primitives
	- contexts/ — React context providers (DataContext holds encryption workflow)
	- lib/ — crypto helpers (Web Crypto wrappers implemented here)
	- pages/ — app pages (Upload, Security, Insights, etc.)
	- App.tsx, main.tsx — app entry

---

## How to run (local development)

Prerequisites: Node.js (recommended via nvm) and npm.

Install dependencies and start the dev server:

```bash
npm install
npm run dev
```

Open the URL shown by Vite (usually http://localhost:5173). The browser tab will show the app title `Vault Analytics` and the cyber favicon.

---

## How encryption is wired in this repo

Key files and responsibilities:

- `src/lib/mockData.ts`
	- Contains Web Crypto helpers: AES key generation, AES-GCM encryption, RSA key generation/import/export, and RSA-OAEP wrap/unwrap helpers.
	- Persists RSA keypair JWKs to IndexedDB (DB `vault-crypto`, store `keys`, id `rsa`) for demo convenience.

- `src/contexts/DataContext.tsx`
	- Orchestrates the demo encryption workflow: generates a single AES key for the batch, wraps it with RSA-OAEP, and encrypts each sensitive field using AES-GCM. Logs operations to `encryptionLogs` and updates UI state.

Runtime notes:
- The RSA keypair is generated once (or loaded from IndexedDB) and stays in memory for the session.
- AES keys are ephemeral per-batch and are wrapped (exported and encrypted) with RSA for transport/storage in the demo logs.

Clearing demo keys (dev only):
- Open the browser devtools → Application → IndexedDB → `vault-crypto` → `keys` → delete the `rsa` entry.
- Or programmatically in the console:

```js
indexedDB.deleteDatabase('vault-crypto');
```

---

## Security considerations / next steps for production

The current repo is a demo. If you intend to bring this to production, consider the following changes:

- Do NOT export private keys to JWK and persist them in IndexedDB. Instead:
	- Use non-exportable keys generated by the platform (WebAuthn / OS keystore) or
	- Use a server-side KMS / HSM to perform private-key operations.
- Prefer ECDH (X25519) for key agreement when both parties are online-capable — it's faster and uses smaller keys.
- Use AES-GCM or AES-GCM-SIV for AEAD; avoid AES-CBC unless you add an HMAC and careful IV handling.
- Protect against side-channel leaks and timing attacks in server-side crypto code.
- Implement proper key rotation and revocation policies.
- Ensure TLS everywhere if keys or wrapped keys are transported to a server.

---

## Testing

- Unit tests: Vitest is configured; see `test/` for example tests.
- End-to-end: Playwright fixtures are included (note: some fixtures reference tooling packages). Adjust e2e config if you remove or replace the dev/test helpers.

Run unit tests:

```bash
npm run test
```

---

## Questions / Next steps I can implement

- Add a small UI button in the Security page to clear stored keys from IndexedDB.
- Add an endpoint/utility to export the public key in PEM/SPKI format so a server can import it and wrap keys server-side.
- Replace RSA key wrapping with ECDH/X25519 for improved performance and show a sample server-side unwrap.

If you'd like any of the above, tell me which and I will implement it.

---

## License

This project is provided as-is for demo and learning purposes. Update the LICENSE file as appropriate for your use.
