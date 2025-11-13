# macOS Deployment Guide for ValueCell

This guide will help you deploy ValueCell on your MacBook Pro in both development and production modes.

## Table of Contents
- [Prerequisites](#prerequisites)
- [Quick Start (Development Mode)](#quick-start-development-mode)
- [Production Build (Standalone App)](#production-build-standalone-app)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

### System Requirements
- **macOS**: 10.15 (Catalina) or later
- **RAM**: 8GB minimum, 16GB recommended
- **Disk Space**: 5GB free space
- **Xcode Command Line Tools**: Required for building

### Install Homebrew (if not already installed)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### Install Required Tools

The `start.sh` script will auto-install these tools if missing, but you can also install them manually:

```bash
# Install bun (JavaScript runtime and package manager)
brew install oven-sh/bun/bun

# Install uv (Python package manager)
brew install uv
```

### Install Xcode Command Line Tools (Required for building)

```bash
xcode-select --install
```

### Install Rust (Required for Tauri app builds)

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

---

## Quick Start (Development Mode)

This is the fastest way to run ValueCell for development and testing.

### Step 1: Clone the Repository

```bash
git clone https://github.com/ValueCell-ai/valuecell.git
cd valuecell
```

### Step 2: Configure Environment Variables

```bash
# Copy the example environment file
cp .env.example .env

# Edit the .env file with your API keys
nano .env  # or use your preferred editor (vim, code, etc.)
```

**Important configuration items:**
- `OPENROUTER_API_KEY`: Get from https://openrouter.ai/
- `GOOGLE_API_KEY`: Get from https://aistudio.google.com/
- `OPENAI_API_KEY`: Get from https://platform.openai.com/api-keys
- `FINNHUB_API_KEY`: Get from https://finnhub.io/register (for financial data)

See [CONFIGURATION_GUIDE.md](./CONFIGURATION_GUIDE.md) for detailed configuration options.

### Step 3: Run the Application

```bash
# This will install dependencies and start both backend and frontend
bash start.sh
```

The script will:
1. Check and install `bun` and `uv` if needed
2. Install Python dependencies
3. Install frontend dependencies
4. Start the backend server
5. Start the frontend development server

### Step 4: Access the Application

Open your browser and navigate to:
```
http://localhost:1420
```

### Optional: Run Backend or Frontend Only

```bash
# Run backend only
bash start.sh --no-frontend

# Run frontend only
bash start.sh --no-backend
```

---

## Production Build (Standalone App)

This creates a standalone macOS application (.app or .dmg) that you can distribute or run without the development environment.

### Step 1: Ensure Prerequisites Are Installed

Make sure you have all required tools:
- Rust and Cargo
- Xcode Command Line Tools
- bun
- uv

### Step 2: Configure for Production

```bash
# Copy and configure your environment variables
cp .env.example .env

# Edit .env with your production API keys
nano .env
```

### Step 3: Build the Application

```bash
# Navigate to the frontend directory
cd frontend

# Install dependencies
bun install

# Build the Tauri application for macOS
bun run tauri build
```

The build process will:
1. Run the pre-build script to clean up Python cache files
2. Build the React frontend
3. Bundle the Python backend
4. Create a Tauri application bundle
5. Sign and notarize the app (if configured)

### Step 4: Locate Your Built Application

After a successful build, you'll find your application at:

```
frontend/src-tauri/target/release/bundle/
```

Available formats:
- **macOS App Bundle**: `macos/ValueCell.app`
- **DMG Installer**: `dmg/ValueCell_0.1.0_universal.dmg` or `dmg/ValueCell_0.1.0_aarch64.dmg`

### Step 5: Install and Run

#### Option A: Run the .app directly
```bash
open frontend/src-tauri/target/release/bundle/macos/ValueCell.app
```

#### Option B: Install from DMG
1. Double-click the `.dmg` file
2. Drag ValueCell to your Applications folder
3. Launch from Applications

#### Note: Security Settings on macOS

If macOS prevents the app from opening (Gatekeeper):

1. **Option 1**: Right-click the app → "Open" → Click "Open" in the dialog
2. **Option 2**: System Settings → Privacy & Security → Click "Open Anyway"
3. **Option 3**: Disable Gatekeeper temporarily (not recommended):
   ```bash
   sudo spctl --master-disable
   ```

---

## Configuration

### Environment Variables Location

After building, the app looks for configuration in:
```
~/Library/Application Support/com.valuecell.app/.env
```

You can either:
1. Copy your `.env` file to this location
2. Configure settings through the app's UI (if available)

### Python Backend Location

The bundled Python backend is located inside the app bundle:
```
ValueCell.app/Contents/Resources/backend/
```

### Logs Location

Application logs are typically found at:
```
~/Library/Logs/ValueCell/
```

Or check the app's logs directory as specified in the application settings.

---

## Troubleshooting

### Issue: "bun: command not found" or "uv: command not found"

**Solution**: The `start.sh` script should auto-install these. If it fails:
```bash
# Install manually
brew install oven-sh/bun/bun
brew install uv

# Verify installation
bun --version
uv --version
```

### Issue: "xcrun: error: invalid active developer path"

**Solution**: Install Xcode Command Line Tools:
```bash
xcode-select --install
```

### Issue: Tauri build fails with "cargo: command not found"

**Solution**: Install Rust:
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

### Issue: Python dependencies fail to install

**Solution**: Clear cache and retry:
```bash
cd python
rm -rf .venv
uv sync
```

### Issue: Frontend won't start or build fails

**Solution**: Clear node_modules and reinstall:
```bash
cd frontend
rm -rf node_modules
bun install
```

### Issue: App crashes on launch

**Solution**: Check logs and verify environment configuration:
```bash
# Check app logs
tail -f ~/Library/Logs/ValueCell/*.log

# Verify .env file exists and is properly configured
cat ~/Library/Application\ Support/com.valuecell.app/.env
```

### Issue: Database errors on first run

**Solution**: Initialize the database:
```bash
cd python
uv run valuecell/server/db/init_db.py
```

### Issue: Port 1420 or 8000 already in use

**Solution**: Find and kill the process using the port:
```bash
# Find process using port
lsof -ti:1420
lsof -ti:8000

# Kill the process
kill -9 $(lsof -ti:1420)
kill -9 $(lsof -ti:8000)
```

### Issue: Build is very slow

**Solution**: The first build compiles Rust dependencies and can take 10-30 minutes. Subsequent builds are much faster due to caching.

### Issue: "Code signing failed" during build

**Solution**: For development builds, you can skip code signing:
```bash
# Set environment variable to skip signing
export TAURI_SKIP_SIGNING=true
bun run tauri build
```

---

## Advanced: Building for Distribution

### Code Signing and Notarization

To distribute your app outside of development:

1. **Get an Apple Developer account** ($99/year)
2. **Create certificates** in Xcode
3. **Configure signing** in `tauri.conf.json`:
   ```json
   "bundle": {
     "macOS": {
       "signingIdentity": "Your Developer ID",
       "entitlements": null
     }
   }
   ```
4. **Notarize your app** for Gatekeeper:
   ```bash
   xcrun notarytool submit ValueCell.dmg \
     --apple-id your@email.com \
     --team-id TEAMID \
     --password app-specific-password
   ```

### Building Universal Binaries (Intel + Apple Silicon)

The current configuration builds universal binaries by default. To build for specific architecture:

```bash
# Apple Silicon only (M1/M2/M3)
rustup target add aarch64-apple-darwin
bun run tauri build -- --target aarch64-apple-darwin

# Intel only
rustup target add x86_64-apple-darwin
bun run tauri build -- --target x86_64-apple-darwin
```

---

## Next Steps

- Read the [CONFIGURATION_GUIDE.md](./CONFIGURATION_GUIDE.md) for detailed setup
- Join the [Discord community](https://discord.com/invite/84Kex3GGAh) for support
- Check out [CONTRIBUTE_AN_AGENT.md](./CONTRIBUTE_AN_AGENT.md) to extend functionality

---

## Quick Reference Commands

```bash
# Development mode
bash start.sh

# Production build
cd frontend && bun run tauri build

# Clean rebuild
cd frontend && rm -rf node_modules && bun install
cd python && rm -rf .venv && uv sync

# View logs
tail -f logs/$(ls -t logs/ | head -1)/*.log
```

---

**Need help?** Open an issue on [GitHub](https://github.com/ValueCell-ai/valuecell/issues) or join our Discord community.
