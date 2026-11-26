# minicoder

Desktop app: **React + TypeScript + Vite + Tauri 2**.

## Prerequisites

- [Node.js](https://nodejs.org/) and [pnpm](https://pnpm.io/)
- [Rust](https://www.rust-lang.org/tools/install) (`rustup`; MSRV **1.85**+ per `src-tauri/Cargo.toml`)

```bash
rustc --version
cargo --version
```

## Setup

```bash
pnpm install
```

## Development

**Web only (browser):**

```bash
pnpm dev
```

**Desktop (Tauri):**

```bash
pnpm tauri:dev
```

## Build

```bash
pnpm build          # frontend → dist/
pnpm tauri:build    # desktop bundle
```

## Lint

```bash
pnpm lint
```

Tauri is driven via **`@tauri-apps/cli`** (devDependency). The frontend uses **`@tauri-apps/api`** for IPC and platform APIs.