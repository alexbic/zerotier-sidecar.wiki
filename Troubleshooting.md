**🌐 Language**: **English** | [Русский](Troubleshooting.ru)

---

# 🔧 Troubleshooting Guide

Common issues and their solutions for ZeroTier Sidecar.

## 🚨 General Debugging Steps

Before diving into specific issues, try these steps:

### 1. Check Container Logs
```bash
docker-compose logs zerotier-sidecar

# Or for live logs
docker-compose logs -f zerotier-sidecar
```

### 2. Verify Container is Running
```bash
docker ps | grep zerotier-sidecar
```

### 3. Check ZeroTier Status
```bash
docker exec zerotier-sidecar zerotier-cli status
docker exec zerotier-sidecar zerotier-cli listnetworks
```

## 🔍 Common Issues

### Issue: Container Not Authorized on ZeroTier Network

**Symptoms:**
- Container shows in ZeroTier dashboard but has no IP
- Logs show "ACCESSDENIED" or similar
- Can't ping ZeroTier IP

**Solution:**
1. Go to [my.zerotier.com](https://my.zerotier.com/)
2. Click on your network
3. Scroll to "Members" section
4. Find your device (look for recent join time)
5. Check the "Auth" checkbox
6. Wait 10-30 seconds for IP assignment

**Expected result:** Device gets an IP address (e.g., 10.147.20.5)

---

### Issue: DNS Resolution Fails (Container Names Not Working)

**Symptoms:**
- Error: "Could not resolve container name to IP"
- Logs show "nslookup: can't resolve"
- Port forwarding fails with container names

**Solution 1: Verify Container Names**
```bash
# List all containers with names
docker ps --format "table {{.Names}}\t{{.Networks}}"

# Use exact container name from this list
```

**Solution 2: Ensure Same Network**
All containers must be on the same Docker network:

```yaml
# docker-compose.yml
services:
  zerotier-sidecar:
    networks:
      - app_network  # Same network

  web:
    networks:
      - app_network  # Same network

networks:
  app_network:
    name: my_app_network
```

**Solution 3: Use IP Addresses as Fallback**
```bash
# Find container IP
docker inspect web-server | grep IPAddress

# Use IP instead of name
PORT_FORWARD=8080:172.18.0.5:80
```

---

### Issue: Port Already in Use

**Symptoms:**
- Error: "bind: address already in use"
- Error: "port is already allocated"
- Container fails to start

**Solution 1: Find Conflicting Process**
```bash
# On Linux
sudo lsof -i :8080

# On macOS
sudo lsof -i :8080

# Or check Docker
docker ps
```

**Solution 2: Stop Conflicting Container**
```bash
docker stop <conflicting_container>
```

**Solution 3: Use Different Port**
```bash
# Change external port in .env
PORT_FORWARD=8081:web:80  # Changed from 8080 to 8081
```

---

### Issue: Connection Timeout / Can't Reach Services

**Symptoms:**
- Can ping ZeroTier IP but can't connect to ports
- Connection timeout errors
- Services unreachable

**Solution 1: Verify Port Forwarding Rules**
Check logs for port forwarding setup:
```bash
docker-compose logs zerotier-sidecar | grep "Port forwarding"
```

Expected output:
```
✅ Port forwarding: 8080 → web-server:80 (172.18.0.5)
```

**Solution 2: Test Locally First**
```bash
# From Docker host, test if service is accessible
curl http://172.18.0.5:80

# If this works, problem is ZeroTier routing
# If this fails, problem is with the service itself
```

**Solution 3: Check Firewall**
```bash
# On container
docker exec zerotier-sidecar iptables -L -n

# Look for ACCEPT rules for your ports
```

---

### Issue: DNS Configuration Conflicts

**Symptoms:**
- Warning: "DNS configuration may cause issues"
- Container name resolution intermittent
- Logs show DNS errors

**Solution: Remove Custom DNS**
If you have custom DNS in `docker-compose.yml`, remove it:

```yaml
# ❌ Remove this
services:
  zerotier-sidecar:
    dns:
      - 8.8.8.8
      - 1.1.1.1

# ✅ Let Docker manage DNS automatically
services:
  zerotier-sidecar:
    # No dns section
```

ZeroTier Sidecar works best with Docker's embedded DNS (127.0.0.11).

---

### Issue: Container Restarts Constantly

**Symptoms:**
- Container status shows "Restarting"
- Logs show crash or exit messages
- Service unavailable

**Solution 1: Check Logs for Error**
```bash
docker-compose logs zerotier-sidecar | tail -50
```

Common errors:
- Missing ZT_NETWORK: Add to .env file
- Invalid network ID: Check my.zerotier.com
- Permission denied: Ensure privileged: true

**Solution 2: Verify Privileged Mode**
```yaml
services:
  zerotier-sidecar:
    privileged: true  # Required!
    devices:
      - /dev/net/tun:/dev/net/tun  # Required!
```

**Solution 3: Check Device Access**
```bash
# Verify /dev/net/tun exists
ls -l /dev/net/tun

# If missing, load tun module
sudo modprobe tun
```

---

### Issue: ZeroTier IP Changes After Restart

**Symptoms:**
- Different ZeroTier IP after container restart
- Old IP no longer works
- Need to update firewall rules

**Solution: Persist ZeroTier Data**
```yaml
volumes:
  - ./sidecar-data:/var/lib/zerotier-one  # Persists identity
```

**Backup:** Save `sidecar-data/` directory to preserve identity.

---

### Issue: Gateway Mode Not Working (v2.x)

**Symptoms:**
- Can't access ZeroTier services from internet
- GATEWAY_MODE=true but no effect
- Only Backend mode works

**Solution 1: Verify v2.x Image**
```bash
# Use gateway tag
docker pull alexbic/zerotier-sidecar:gateway

# Verify in docker-compose.yml
image: alexbic/zerotier-sidecar:gateway  # Not :latest
```

**Solution 2: Check Configuration**
```bash
GATEWAY_MODE=true  # Must be explicitly set
PORT_FORWARD=8080:10.147.20.5:80  # Use ZeroTier IP
```

**Solution 3: Verify socat Installation**
```bash
docker exec zerotier-sidecar which socat
# Should return: /usr/bin/socat
```

---

### Issue: High CPU Usage

**Symptoms:**
- Container using excessive CPU
- System slow
- Docker stats shows high usage

**Solution 1: Check for Routing Loops**
```bash
# Check routing table
docker exec zerotier-sidecar ip route

# Look for duplicate or conflicting routes
```

**Solution 2: Reduce Port Forwarding**
```bash
# Too many ports can cause overhead
# Only forward what you need
PORT_FORWARD=80:web:80,443:web:443  # Minimal
```

---

### Issue: IPv6 Issues

**Symptoms:**
- IPv6 addresses not working
- Connection issues with dual-stack
- Logs show IPv6 errors

**Solution: Disable IPv6 (if not needed)**
```yaml
services:
  zerotier-sidecar:
    sysctls:
      - net.ipv6.conf.all.disable_ipv6=1
```

---

## 🔍 Advanced Debugging

### Enable Verbose Logging
```bash
# Add to docker-compose.yml
environment:
  - ZEROTIER_ONE_VERBOSITY=2
```

### Check iptables Rules
```bash
docker exec zerotier-sidecar iptables -L -n -v
docker exec zerotier-sidecar iptables -t nat -L -n -v
```

### Test Network Connectivity
```bash
# From container to service
docker exec zerotier-sidecar ping web-server

# From container through ZeroTier
docker exec zerotier-sidecar ping 10.147.20.5

# From ZeroTier network to container
ping ZEROTIER_IP
```

### Inspect Container Network
```bash
# Get detailed network info
docker inspect zerotier-sidecar | grep -A 30 "Networks"

# Check IP addresses
docker exec zerotier-sidecar ip addr
```

## 📊 Diagnostic Commands

### Quick Health Check
```bash
#!/bin/bash
echo "=== ZeroTier Status ==="
docker exec zerotier-sidecar zerotier-cli status

echo -e "\n=== Networks ==="
docker exec zerotier-sidecar zerotier-cli listnetworks

echo -e "\n=== Container IP ==="
docker inspect zerotier-sidecar | grep IPAddress | head -1

echo -e "\n=== Port Forwards ==="
docker-compose logs zerotier-sidecar | grep "Port forwarding"

echo -e "\n=== DNS Check ==="
docker exec zerotier-sidecar cat /etc/resolv.conf
```

## 🆘 Getting Help

If you can't solve your issue:

### 1. Collect Information
```bash
# Container logs
docker-compose logs zerotier-sidecar > logs.txt

# Configuration
cat docker-compose.yml > config.txt
cat .env > env.txt  # Remove sensitive data!

# System info
docker version > system.txt
docker info >> system.txt
```

### 2. Open GitHub Issue
Include:
- Description of the problem
- Expected behavior
- Actual behavior
- Configuration files (sanitized)
- Logs
- Docker version

**GitHub Issues:** [alexbic/zerotier-sidecar/issues](https://github.com/alexbic/zerotier-sidecar/issues)

### 3. Check Existing Issues
Someone might have already solved your problem:
- [Search Issues](https://github.com/alexbic/zerotier-sidecar/issues?q=is%3Aissue)
- Check [FAQ](FAQ)

## 📚 Related Documentation

- **[Configuration Reference](Configuration)** - All configuration options
- **[Quick Start Guide](Quick-Start-Guide)** - Setup guide
- **[FAQ](FAQ)** - Common questions

---

**Still stuck?** Open an issue on [GitHub](https://github.com/alexbic/zerotier-sidecar/issues) with detailed information.
