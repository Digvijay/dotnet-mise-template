# .NET 8 Template (Mise + Dev Container)

A production-ready template for **.NET 8** using [mise](https://mise.jdx.dev) for local tool management and Docker for isolation.

## 🐳 Architecture

This project uses a **Multi-Stage Docker Build** to keep the production image lean while providing a rich toolset in development.

| Environment | Docker Target | Includes Mise? | Includes SDKs? | Goal |
| :--- | :--- | :--- | :--- | :--- |
| **Dev Container** | `dev` | ✅ Yes | ✅ Yes | Developer productivity, task running, debugging. |
| **Production** | `final` | ❌ No | ❌ No | Security, immutability, small image size. |

## 🚀 Getting Started

1. **Open in VS Code**: When prompted, reopen this folder in the Dev Container.
2. **Environment**: 
   - The container automatically installs `mise`.
   - `mise` installs CLI tools defined in `mise.toml`.
   - Runtime dependencies are installed automatically.

## ⚡ Tasks (mise.toml)

We use `mise` as our task runner. Commands are standardized:

```bash
mise run build   # Build the application
mise run start   # Run the application locally
mise run test    # Run tests
mise run release v1.0.0 # Tag and push a release
```

## 🛠 CI/CD Pipelines

- **CI (`.github/workflows/ci.yml`)**: Runs on PRs. Uses `mise` to ensure CI uses the exact same tools as your local dev environment.
- **Publish (`.github/workflows/publish.yml`)**: Runs on Release. Builds the **Production** Docker image (stripping out mise and dev tools) and pushes to GHCR.

