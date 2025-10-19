# 🚀 Quick Start Guide

**🌐 Language**: **English** | [Русский](Quick-Start-Guide.ru)


Get ZeroTier Sidecar up and running in 5 minutes!

## 📋 Prerequisites

Before you begin, ensure you have:

- ✅ Docker installed and running
- ✅ Docker Compose (optional, but recommended)
- ✅ ZeroTier account and network ID ([create one here](https://my.zerotier.com/))
- ✅ Basic understanding of Docker networking

## 🎯 Choose Your Version

### Core Mode (v1.x) - Backend Only
**Use when:** You want to access Docker containers from ZeroTier network

```bash
docker pull alexbic/zerotier-sidecar:latest
```

### Gateway Mode (v2.x) - All Features
**Use when:** You need Gateway/Hybrid modes or want all features

```bash
docker pull alexbic/zerotier-sidecar:gateway
```

## 🚀 5-Minute Setup

### Step 1: Create Configuration Directory

```bash
mkdir zerotier-sidecar && cd zerotier-sidecar
```

### Step 2: Create `.env` File

Create a file named `.env` with your configuration:

```bash
# Your ZeroTier Network ID (get it from my.zerotier.com)
ZT_NETWORK=1234567890abcdef

# Port forwarding rules
# Format: EXTERNAL_PORT:CONTAINER_NAME:INTERNAL_PORT
PORT_FORWARD=8080:web-server:80,3306:mysql-db:3306
```

### Step 3: Create `docker-compose.yml`

```yaml
version: "3.8"

services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:latest
    # Or use gateway version:
    # image: alexbic/zerotier-sidecar:gateway
    container_name: zerotier-sidecar
    restart: unless-stopped
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    networks:
      - default
    env_file:
      - .env
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN

networks:
  default:
    name: my_network
```

### Step 4: Start the Container

```bash
docker-compose up -d
```

### Step 5: Authorize the Device

1. Go to [my.zerotier.com](https://my.zerotier.com/)
2. Select your network
3. Find your new device in the Members section
4. Check the "Auth" checkbox to authorize it
5. Note the assigned ZeroTier IP address

### Step 6: Test the Connection

From any device on your ZeroTier network:

```bash
# Test connection to forwarded port
curl http://ZEROTIER_IP:8080
```

## 🎉 Success!

Your ZeroTier Sidecar is now running! You can access your Docker containers through the ZeroTier network.

## 📝 Next Steps

### Use Container Names Instead of IPs

Instead of hardcoding IP addresses, use container names:

```bash
# Old way (with IPs)
PORT_FORWARD=8080:172.18.0.5:80

# New way (with names) - Recommended!
PORT_FORWARD=8080:web-server:80
```

ZeroTier Sidecar automatically resolves container names to IPs!

### Add More Services

Add more port forwarding rules to your `.env`:

```bash
PORT_FORWARD=8080:web:80,3306:mysql:3306,6379:redis:6379,9000:portainer:9000
```

### Monitor Logs

Check what's happening:

```bash
docker-compose logs -f zerotier-sidecar
```

You should see:
- ✅ ZeroTier connection status
- ✅ Container name resolution
- ✅ Port forwarding setup
- ✅ DNS diagnostics

## 🔧 Common Configurations

### Single Service

```bash
ZT_NETWORK=your_network_id
PORT_FORWARD=80:nginx:80
```

### Multiple Services

```bash
ZT_NETWORK=your_network_id
PORT_FORWARD=80:web:80,443:web:443,3000:api:3000
```

### Using IP Addresses (fallback)

```bash
ZT_NETWORK=your_network_id
PORT_FORWARD=8080:172.18.0.5:80,3306:172.18.0.6:3306
```

### Gateway Mode Setup

**⚠️ Important:** Gateway mode requires port publishing!

```yaml
# docker-compose.yml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway  # v2.x required
    ports:
      - "80:80"    # ⚠️ REQUIRED for Gateway mode
      - "443:443"  # ⚠️ REQUIRED for Gateway mode
    environment:
      - GATEWAY_MODE=true
    # ... rest of config
```

```bash
# .env
ZT_NETWORK=your_network_id
GATEWAY_MODE=true
PORT_FORWARD=80:10.147.20.5:80,443:10.147.20.5:443
```

**Behind reverse proxy (nginx/traefik)?** Use `expose:` instead of `ports:`

See [Gateway Mode](Modes#-gateway-mode) guide for details.

## ⚠️ Troubleshooting

### Container Not Authorized
**Problem:** Container shows in ZeroTier but can't connect

**Solution:**
1. Go to my.zerotier.com
2. Find your device
3. Check the "Auth" checkbox

### Port Already in Use
**Problem:** Error: "port is already allocated"

**Solution:**
```bash
# Stop conflicting container
docker ps  # Find the container using the port
docker stop <container_name>

# Or change the external port in .env
PORT_FORWARD=8081:web:80  # Changed from 8080 to 8081
```

### Container Name Not Resolving
**Problem:** Error: "Could not resolve container name"

**Solution:**
1. Ensure containers are on the same Docker network
2. Check container names: `docker ps`
3. Use IP addresses as fallback

### Connection Timeout
**Problem:** Can't reach services through ZeroTier

**Solution:**
1. Verify ZeroTier device is authorized
2. Check logs: `docker-compose logs zerotier-sidecar`
3. Test ZeroTier connectivity: `ping ZEROTIER_IP`

## 📚 Learn More

- **[Configuration Reference](Configuration)** - All environment variables
- **[Operation Modes](Modes)** - Detailed usage scenarios for all modes
- **[Troubleshooting](Troubleshooting)** - Complete troubleshooting guide
- **[FAQ](FAQ)** - Frequently asked questions

## 💡 Pro Tips

1. **Use Container Names** - They're easier to manage than IPs
2. **Check Logs** - They provide valuable debugging information
3. **Start Simple** - Begin with one service, then add more
4. **Keep .env Organized** - Use comments to document your rules
5. **Backup sidecar-data/** - Contains ZeroTier identity

---

**Need help?** Check the [Troubleshooting](Troubleshooting) guide or open an issue on [GitHub](https://github.com/alexbic/zerotier-sidecar/issues).
