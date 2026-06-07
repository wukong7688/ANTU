# ANTU Project - Deployment Guide

> This guide covers deploying both the ANTU website (frontend + backend) and the ANTU cryptocurrency daemon.

---

## Table of Contents

- Part 1: Deploy the Website (Frontend + Backend)
- Part 2: Build ANTU Cryptocurrency Daemon
- Part 3: Docker Deployment (Full Node)
- Part 4: Systemd Service Setup
- Part 5: Configuration
- Quick Reference
- Troubleshooting
- Support

---

## Part 1: Deploy the Website (Frontend + Backend)

### Prerequisites

- Node.js 20+
- MySQL 8.0+ (or TiDB Cloud)
- Git

### Step 1: Clone and Setup

```bash
# Clone the repository
git clone https://github.com/ANTU-Project/ANTU.git
cd ANTU

# For website only, navigate to the app directory
cd app/

# Install dependencies
npm install
```

### Step 2: Database Setup

```bash
# Create a MySQL database named 'antu'
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS antu;"

# Set the DATABASE_URL environment variable
export DATABASE_URL="mysql://root:password@localhost:3306/antu"

# Or edit the .env file
cp .env.example .env  # if exists
# Edit .env and set DATABASE_URL
```

### Step 3: Push Database Schema

```bash
# Sync the database schema
npm run db:push

# (Optional) Seed initial network stats
npx tsx db/seed.ts
```

### Step 4: Build for Production

```bash
# Type check
npm run check

# Build
npm run build
```

This creates:
- `dist/public/` — Frontend static files
- `dist/boot.js` — Backend server entry

### Step 5: Start Production Server

```bash
# Start the production server (port 3000)
npm start
```

The website will be available at `http://localhost:3000`.

### Step 6: Deploy to Cloud (Recommended)

#### Option A: Deploy Frontend Only (Static)

```bash
# The dist/public/ folder contains static files
cd dist/public/

# Deploy to any static hosting:
# - Vercel: vercel --prod
# - Netlify: netlify deploy --prod --dir=.
# - GitHub Pages: push to gh-pages branch
# - AWS S3: aws s3 sync . s3://your-bucket
```

#### Option B: Full-Stack Deployment

**Using Docker:**
```bash
# From the app/ directory
docker build -t antu-website .
docker run -p 3000:3000 \
  -e DATABASE_URL="mysql://root:password@host:3306/antu" \
  antu-website
```

**Using PM2 (Recommended for VPS):**
```bash
npm install -g pm2
pm2 start dist/boot.js --name "antu-website"
pm2 save
pm2 startup
```

#### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `DATABASE_URL` | MySQL connection string | Yes |
| `NODE_ENV` | production or development | Yes |
| `PORT` | Server port (default 3000) | No |
| `JWT_SECRET` | Secret for JWT tokens | Yes |
| `API_KEY` | External API key (if any) | No |

---

## Part 2: Build ANTU Cryptocurrency Daemon

### Prerequisites

- C++17 compatible compiler (GCC 11+ or Clang 14+)
- CMake 3.16+
- Boost 1.70+
- OpenSSL 1.1.1+
- pkg-config

**Ubuntu/Debian:**
```bash
sudo apt update && sudo apt install -y \
  build-essential cmake pkg-config \
  libboost-all-dev libssl-dev libzmq3-dev \
  libunbound-dev libsodium-dev libunwind8-dev \
  liblzma-dev libreadline6-dev libldns-dev \
  libexpat1-dev libpgm-dev libhidapi-dev \
  libusb-1.0-0-dev libprotobuf-dev protobuf-compiler \
  git python3
```

**macOS:**
```bash
brew install cmake boost openssl zeromq libpgm \
  libsodium unbound hidapi expat libunwind-headers protobuf
```

### Step 1: Clone ANTU Source

```bash
git clone https://github.com/ANTU-Project/ANTU.git
cd ANTU
```

### Step 2: Build

```bash
# Create build directory
mkdir build && cd build

# Configure
cmake ..

# Build with all CPU cores
make -j$(nproc)
```

**Build Options:**
```bash
# Release build (recommended for production)
make release-static -j$(nproc)

# Debug build
make debug -j$(nproc)

# Build specific targets
make daemon -j$(nproc)        # antud only
make simplewallet -j$(nproc)  # wallet CLI only
make rpc -j$(nproc)           # RPC server only
```

### Step 3: Run ANTU Daemon

```bash
# Start the daemon (mainnet)
./bin/antud

# Or with custom data directory
./bin/antud --data-dir /var/lib/antu

# Testnet
./bin/antud --testnet

# Show all options
./bin/antud --help
```

### Step 4: Run Wallet CLI

```bash
# Start simplewallet
./bin/antu-wallet-cli

# Create new wallet
./bin/antu-wallet-cli --generate-new-wallet mywallet

# Open existing wallet
./bin/antu-wallet-cli --wallet-file mywallet
```

### Step 5: Run RPC Server

```bash
# Start RPC server
./bin/antu-rpc-restricted \
  --rpc-bind-port 18081 \
  --rpc-bind-ip 127.0.0.1
```

---

## Part 3: Docker Deployment (Full Node)

### Build Docker Image

```bash
docker build -t antu-node .
```

### Run Container

```bash
# Run ANTU daemon
docker run -d \
  --name antu-node \
  -p 18080:18080 \
  -p 18081:18081 \
  -v antu-data:/home/antu/.antu \
  antu-node

# View logs
docker logs -f antu-node
```

---

## Part 4: Systemd Service Setup

Create `/etc/systemd/system/antud.service`:

```ini
[Unit]
Description=ANTU Daemon
After=network.target

[Service]
User=antu
Group=antu
WorkingDirectory=/opt/antu
ExecStart=/opt/antu/build/bin/antud --non-interactive
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable antud
sudo systemctl start antud
sudo systemctl status antud
```

---

## Part 5: Configuration

### ANTU Daemon Config (~/.antu/antud.conf)

```ini
# Network
p2p-bind-ip=0.0.0.0
p2p-bind-port=18080
rpc-bind-ip=127.0.0.1
rpc-bind-port=18081

# Limits
out-peers=64
in-peers=64
limit-rate-up=1048576
limit-rate-down=1048576

# Logging
log-level=0
log-file=/var/log/antu/antud.log
max-log-file-size=104850000

# Database
data-dir=/var/lib/antu
```

---

## Quick Reference

| Command | Description |
|---------|-------------|
| `./bin/antud` | Start daemon |
| `./bin/antu-wallet-cli` | Start wallet CLI |
| `./bin/antu-rpc-restricted` | Start RPC server |
| `npm run build` | Build website |
| `npm start` | Start website server |
| `docker build -t antu-node .` | Build Docker image |
| `sudo systemctl start antud` | Start systemd service |

---

## Troubleshooting

### Website build fails
- Check Node.js version: `node --version` (need 20+)
- Clear cache: `rm -rf node_modules && npm install`

### Database connection fails
- Verify DATABASE_URL format: `mysql://user:pass@host:port/db`
- For TiDB Cloud: `DATABASE_URL="mysql://...?ssl={"rejectUnauthorized":true}"`

### ANTU build fails
- Check dependencies are installed
- Try `make release-static` instead of `make`
- Check Boost version: `dpkg -l | grep libboost`

### Daemon won't start
- Check port 18080 is not in use: `lsof -i :18080`
- Verify data directory permissions
- Check logs: `tail -f ~/.antu/LOG`

---

## Support

- **Website:** [https://antu.org](https://antu.org)
- **GitHub:** [https://github.com/ANTU-Project/ANTU](https://github.com/ANTU-Project/ANTU)
- **IRC:** #antu-dev on Libera.Chat

---

*ANTU Project — Private, Secure, Untraceable.*
