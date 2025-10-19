# ⚙️ Configuration Reference

**🌐 Language**: **English** | [Русский](Configuration.ru)


Complete guide to all configuration options for ZeroTier Sidecar.

## 📝 Environment Variables

All configuration is done through environment variables. You can set them in:
- `.env` file (recommended)
- `docker-compose.yml` environment section
- Docker command line with `-e` flag

## 🔑 Required Variables

### ZT_NETWORK
**Required:** Yes
**Type:** String
**Description:** Your ZeroTier network ID

```bash
ZT_NETWORK=1234567890abcdef
```

Get your network ID from [my.zerotier.com](https://my.zerotier.com/)

### PORT_FORWARD
**Required:** Yes (at least one rule)
**Type:** Comma-separated string
**Format:** `EXTERNAL_PORT:DESTINATION:DEST_PORT[,...]`

**Examples:**

```bash
# Single port
PORT_FORWARD=8080:web-server:80

# Multiple ports
PORT_FORWARD=80:web:80,443:web:443,3306:mysql:3306

# Using IP addresses
PORT_FORWARD=8080:172.18.0.5:80

# Mixed (names and IPs)
PORT_FORWARD=80:nginx:80,3306:172.18.0.6:3306
```

**Supported Formats:**
- `PORT:CONTAINER_NAME:PORT` - Using container name (recommended)
- `PORT:IP_ADDRESS:PORT` - Using IP address
- `PORT:HOSTNAME:PORT` - Using any resolvable hostname

## 🎛️ Optional Variables (Gateway Mode v2.x Only)

### GATEWAY_MODE
**Required:** No
**Default:** `false`
**Type:** Boolean (`true`/`false`)
**Version:** v2.x only

Enable Gateway mode to expose ZeroTier services to the internet.

```bash
GATEWAY_MODE=true
```

**Modes:**
- `false` - Backend Mode (ZeroTier → Docker)
- `true` - Gateway/Hybrid Mode (Internet → ZeroTier)

### ALLOWED_SOURCES
**Required:** No
**Default:** `any`
**Type:** String (IP address or `any`)
**Version:** v2.x only (Gateway mode)

Filter incoming connections by source IP.

```bash
# Allow from anywhere
ALLOWED_SOURCES=any

# Allow from specific IP
ALLOWED_SOURCES=203.0.113.5

# Allow from subnet (using CIDR)
ALLOWED_SOURCES=192.168.1.0/24
```

## 🔍 Advanced Variables

### FORCE_ZEROTIER_ROUTES 🔥

Route traffic to networks behind ZeroTier routers.

**Format**: `NETWORK:GATEWAY` (one or more pairs, comma-separated)

```bash
# Single network via ZeroTier gateway
FORCE_ZEROTIER_ROUTES=192.168.1.0/24:10.147.20.50

# Multiple networks via different gateways
FORCE_ZEROTIER_ROUTES=192.168.1.0/24:10.147.20.50,10.0.0.0/16:10.147.20.100
```

**How it works**:
1. You have a ZeroTier device (e.g., router with IP `10.147.20.50`)
2. This device has access to a local network (e.g., `192.168.1.0/24`)
3. IP forwarding is enabled on this device
4. You specify the route: traffic to `192.168.1.0/24` goes via `10.147.20.50`
5. Now you can use addresses from `192.168.1.0/24` in `PORT_FORWARD`

**When to use**:
- ✅ Access office/home networks behind ZeroTier routers
- ✅ Multiple remote locations with different gateways
- ✅ Complex network topologies with ZeroTier
- ✅ Access devices not directly connected to ZeroTier

**Example scenarios**:

**Scenario 1**: Access corporate network behind ZeroTier router
```bash
# Office has router with ZeroTier (10.147.20.50) and local network 192.168.1.0/24
# Need to forward ports to servers in office's local network
ZT_NETWORK=your_network_id
FORCE_ZEROTIER_ROUTES=192.168.1.0/24:10.147.20.50
PORT_FORWARD=8080:192.168.1.10:80,8081:192.168.1.20:80,8082:192.168.1.30:3000
```

**Scenario 2**: Multiple offices with different ZeroTier routers
```bash
# Office 1: router 10.147.20.10, network 192.168.10.0/24
# Office 2: router 10.147.20.20, network 192.168.20.0/24
ZT_NETWORK=your_network_id
FORCE_ZEROTIER_ROUTES=192.168.10.0/24:10.147.20.10,192.168.20.0/24:10.147.20.20
PORT_FORWARD=8001:192.168.10.5:80,8002:192.168.20.5:80
```

**Scenario 3**: Home network behind ZeroTier on Raspberry Pi
```bash
# Raspberry Pi with ZeroTier (10.147.20.100) routes home network 10.0.0.0/16
# Access NAS, IoT devices, cameras
ZT_NETWORK=your_network_id
FORCE_ZEROTIER_ROUTES=10.0.0.0/16:10.147.20.100
PORT_FORWARD=8883:10.0.0.50:873,8080:10.0.0.51:80,9000:10.0.0.52:9000
```

**ZeroTier router requirements**:
- Device connected to ZeroTier network (has ZeroTier IP)
- Device has access to local network
- IP forwarding enabled: `sysctl -w net.ipv4.ip_forward=1`
- Firewall allows forwarding between interfaces

**Enabling IP forwarding on router** (Linux):
```bash
# Temporarily enable
sudo sysctl -w net.ipv4.ip_forward=1

# Permanently (in /etc/sysctl.conf)
net.ipv4.ip_forward=1
```

## 📦 Docker Configuration

### Required Docker Settings

```yaml
services:
  zerotier-sidecar:
    privileged: true  # Required for network management
    devices:
      - /dev/net/tun:/dev/net/tun  # Required for VPN tunnel
    cap_add:
      - NET_ADMIN  # Required for networking
      - SYS_ADMIN  # Required for system operations
```

### Volume Mounts

```yaml
volumes:
  - ./sidecar-data:/var/lib/zerotier-one
```

**Purpose:** Persists ZeroTier identity and configuration between container restarts.

**Important:** Don't delete this directory! It contains your ZeroTier device identity.

## 🎯 Configuration by Mode

### Backend Mode (v1.x or v2.x with GATEWAY_MODE=false)

**Minimum configuration:**
```bash
ZT_NETWORK=your_network_id
PORT_FORWARD=80:web:80
```

**Full example:**
```bash
ZT_NETWORK=1234567890abcdef
PORT_FORWARD=80:nginx:80,443:nginx:443,3306:mysql:3306,6379:redis:6379
```

### Gateway Mode (v2.x only)

**Minimum configuration:**
```bash
ZT_NETWORK=your_network_id
PORT_FORWARD=80:10.147.20.5:80
GATEWAY_MODE=true
```

**With IP filtering:**
```bash
ZT_NETWORK=1234567890abcdef
PORT_FORWARD=443:10.147.20.10:443
GATEWAY_MODE=true
ALLOWED_SOURCES=203.0.113.5
```

### Hybrid Mode (v2.x only)

**Configuration:**
```bash
ZT_NETWORK=1234567890abcdef
# Docker containers (Backend)
PORT_FORWARD=80:nginx:80,3306:mysql:3306
# ZeroTier services (Gateway)
PORT_FORWARD=...,8080:10.147.20.5:8080
GATEWAY_MODE=true
```

The sidecar automatically detects whether destinations are Docker containers or ZeroTier addresses!

## 📋 Complete Example

### .env file
```bash
# ============================================
# ZeroTier Configuration
# ============================================
ZT_NETWORK=1234567890abcdef

# ============================================
# Port Forwarding Rules
# ============================================
# Web server
PORT_FORWARD=80:nginx:80,443:nginx:443

# Database
PORT_FORWARD=...,3306:mysql:3306

# Redis cache
PORT_FORWARD=...,6379:redis:6379

# API service
PORT_FORWARD=...,8080:api-server:8080

# ============================================
# Gateway Mode (v2.x only)
# ============================================
# Uncomment to enable Gateway mode
# GATEWAY_MODE=true

# Uncomment to restrict access
# ALLOWED_SOURCES=203.0.113.5

# ============================================
# Advanced Options (v2.x only)
# ============================================
# Force specific routes through ZeroTier
# FORCE_ZEROTIER_ROUTES=10.147.20.5,10.147.20.6
```

### docker-compose.yml
```yaml
version: "3.8"

services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway
    container_name: zerotier-sidecar
    restart: unless-stopped
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    networks:
      - app_network
    env_file:
      - .env
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN

  # Your other services
  nginx:
    image: nginx:alpine
    networks:
      - app_network

  mysql:
    image: mysql:8
    networks:
      - app_network

networks:
  app_network:
    name: my_app_network
```

## ⚙️ Default Values

| Variable | Default | Required |
|----------|---------|----------|
| ZT_NETWORK | (none) | ✅ Yes |
| PORT_FORWARD | (none) | ✅ Yes |
| GATEWAY_MODE | `false` | ❌ No |
| ALLOWED_SOURCES | `any` | ❌ No |
| FORCE_ZEROTIER_ROUTES | (empty) | ❌ No |

## 🔐 Security Best Practices

### 1. Use .env Files
Store sensitive data in `.env` files, not in `docker-compose.yml`:

```bash
# .env
ZT_NETWORK=secret_network_id
```

### 2. Add .env to .gitignore
Never commit `.env` to version control:

```bash
# .gitignore
.env
*.env
!.env.example
```

### 3. Use IP Filtering (Gateway Mode)
Restrict access to known IPs:

```bash
ALLOWED_SOURCES=203.0.113.5
```

### 4. Minimal Permissions
Only forward necessary ports:

```bash
# Bad: Exposing everything
PORT_FORWARD=80:web:80,22:web:22,3306:db:3306

# Good: Only expose what's needed
PORT_FORWARD=80:web:80,443:web:443
```

## 📚 Related Documentation

- **[Quick Start Guide](Quick-Start-Guide)** - Get started quickly
- **[Backend Mode Examples](Backend-Mode)** - Usage examples
- **[Gateway Mode Examples](Gateway-Mode)** - Gateway mode usage
- **[Troubleshooting](Troubleshooting)** - Common issues

---

**Questions?** Check the [FAQ](FAQ) or open an issue on [GitHub](https://github.com/alexbic/zerotier-sidecar/issues).
