# Canister Cloud

Canister Cloud is an on-chain document storage and sharing app built on the
Internet Computer (ICP). It began as a fork of DocuHub and was customised with
support from a DFINITY grant, adding VetKey-backed encryption for stored files.

> Note: this repository contains the earlier Canister Cloud document app. The
> current Canister time-capsule product at [canister.co](https://canister.co)
> lives in a separate repository.

## Features

- Drag-and-drop file upload and file management (rename, delete)
- Document requests and sharing, including multi-document request workflows
  and reusable templates
- VetKey-backed encryption for file storage and access
- Internet Identity authentication

## Technology stack

- **Backend:** Rust canister (`backend/`, candid interface in
  `backend/service.did`)
- **Frontend:** Svelte + TailwindCSS (`frontend/`), served as an ICP assets
  canister
- **Auth:** Internet Identity
- **Encryption:** VetKeys (chain-key cryptography)

The backend is a shared canister serving all users; files are stored encrypted
and shared by principal/alias rather than deployed as one canister per file.

## Development

Prerequisites: `dfx`, Node.js and `pnpm`.

```sh
# Start a local replica
dfx start --clean

# In another terminal: install dependencies and deploy the canisters
pnpm install
dfx deploy
```

For frontend development against the local deployment:

```sh
pnpm --filter frontend run dev
```

## Security

Never commit identity files (`.pem`), `.env` files or other secrets to this
repository. If an identity key has ever been committed, treat it as exposed:
rotate the identity and purge the file from git history.

## Links

- Website: [www.canister.co](https://www.canister.co)
- X/Twitter: [x.com/CanisterCloud](https://x.com/CanisterCloud)
- LinkedIn: [Canister Cloud](https://www.linkedin.com/company/canister-cloud/)
