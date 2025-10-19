# 🔄 Hybrid Mode (v2.x)

**🌐 Language**: **English** | [Русский](Hybrid-Mode.ru)

> **⚠️ IMPORTANT - Current Configuration**:
>
> In current version (v2.0.x), use **`PORT_FORWARD`** variable for all port forwarding rules in Hybrid mode.
>
> Variables `BACKEND_FORWARD` and `GATEWAY_FORWARD` mentioned in examples below are **planned features** for future releases. They will allow separate configuration for Backend and Gateway rules.
>
> **For now**: Combine all rules in `PORT_FORWARD=8080:web:80,80:10.147.20.5:80` - sidecar automatically detects direction by IP address.

Hybrid Mode combines both Backend and Gateway modes in a single deployment. Handle bidirectional traffic: access Docker containers from ZeroTier AND expose ZeroTier services to the internet. Available in v2.x (`:gateway` tag).

## 🎯 Use Cases

- **Full Bidirectional Access**: Both remote access and public exposure
- **Development Gateway**: Access internal dev tools + expose staging to clients
- **Hybrid Infrastructure**: Mix of private and public services
- **Flexible Deployment**: One container for all networking needs
- **Cost Efficiency**: Single gateway for multiple traffic patterns

## 📊 Architecture

```
┌─────────────────┐    Internet     ┌─────────────────┐
│  Internet       │◄──────────────►│                 │
│  Client         │                │  Sidecar        │
│ (Public)        │                │  Container      │
└─────────────────┘                │  (Hybrid Mode)  │
                                   │                 │
┌─────────────────┐   ZeroTier     │                 │
│  Remote         │◄──────────────►│                 │
│  Client         │                └─────────────────┘
│ (ZeroTier)      │                    │         │
└─────────────────┘              Docker │   ZeroTier
                                        │         │
                              ┌─────────┘         └─────────┐
                              ↓                             ↓
                    ┌──────────────────┐      ┌──────────────────┐
                    │  Docker          │      │  ZeroTier        │
                    │  Containers      │      │  Services        │
                    └──────────────────┘      └──────────────────┘
```

**Traffic Flows**:
1. Internet Client → Public IP → Sidecar → ZeroTier Network → ZeroTier Service
2. ZeroTier Client → ZeroTier Network → Sidecar → Docker Network → Docker Container

## 📋 Prerequisites

1. **v2.x Docker Image**: Use `:gateway` tag (has both modes)
2. **ZeroTier Network**: Network with target services
3. **Server with Public IP**: For Gateway functionality
4. **Docker Services**: Local containers to access
5. **Open Ports**: For public services

## 🚀 Quick Setup

### 1. Basic Configuration

**docker-compose.yml**:
```yaml
version: "3.8"

services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway  # v2.x image
    container_name: zerotier-sidecar
    restart: unless-stopped
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    ports:
      # Gateway mode ports (public)
      - "80:80"
      - "443:443"
    networks:
      - app_network
    env_file:
      - .env
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN

  # Local Docker services (Backend mode targets)
  web:
    image: nginx:alpine
    networks:
      - app_network

  api:
    image: myapi:latest
    networks:
      - app_network

networks:
  app_network:
    name: hybrid_network
```

**.env**:
```bash
# ZeroTier Network ID
ZT_NETWORK=1234567890abcdef

# Enable Gateway Mode
GATEWAY_MODE=true

# Backend Mode: ZeroTier → Docker containers
# Uses container names
BACKEND_FORWARD=8080:web:80,8081:api:3000

# Gateway Mode: Internet → ZeroTier services
# Uses ZeroTier IPs
GATEWAY_FORWARD=80:10.147.20.10:80,443:10.147.20.10:443

# Combined (alternative syntax)
# PORT_FORWARD=8080:web:80,80:10.147.20.10:80
```

### 2. Configuration Explained

**Two Variables Approach** (Recommended):
```bash
GATEWAY_MODE=true

# Backend: container names or local IPs
BACKEND_FORWARD=8080:web:80,22:ssh-server:22

# Gateway: ZeroTier IPs only
GATEWAY_FORWARD=80:10.147.20.5:80,443:10.147.20.5:443
```

**Single Variable Approach**:
```bash
GATEWAY_MODE=true

# Mix both in PORT_FORWARD
# Container names → Backend mode
# ZeroTier IPs (10.x) → Gateway mode
PORT_FORWARD=8080:web:80,80:10.147.20.5:80
```

**⚠️ IMPORTANT - Port Exposure**:
- **Backend mode ports** (8080 in example): Do NOT need to be published
- **Gateway mode ports** (80, 443 in example): **MUST be published** in `ports:` section

**Example**:
```yaml
ports:
  - "80:80"    # ✅ Gateway mode - must publish
  - "443:443"  # ✅ Gateway mode - must publish
  # 8080 is NOT published - Backend mode doesn't need it
environment:
  - BACKEND_FORWARD=8080:web:80      # 8080 not in ports: (OK)
  - GATEWAY_FORWARD=80:10.147.20.5:80  # 80 in ports: (REQUIRED)
```

### 3. Start Services

```bash
docker-compose up -d
```

### 4. Verify Setup

```bash
# Check both modes are active
docker logs zerotier-sidecar

# Should see:
# ✅ Gateway mode enabled
# ✅ Port forwarding: 80 → 10.147.20.5:80 (Gateway)
# ✅ Port forwarding: 8080 → web:80 (Backend)
```

### 5. Test Access

**Gateway Mode** (from internet):
```bash
curl http://YOUR_PUBLIC_IP:80
curl https://YOUR_PUBLIC_IP:443
```

**Backend Mode** (from ZeroTier client):
```bash
# Get sidecar ZeroTier IP first
docker exec zerotier-sidecar zerotier-cli listnetworks

# Access from ZeroTier network
curl http://SIDECAR_ZT_IP:8080  # → web:80
curl http://SIDECAR_ZT_IP:8081  # → api:3000
```

## 💡 Common Examples

### Example 1: Dev Environment with Public Staging

Internal dev tools + public staging access:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true

# Backend: Dev tools (ZeroTier access only)
BACKEND_FORWARD=3000:frontend-dev:3000,8000:api-dev:8000,5432:postgres:5432

# Gateway: Staging (public access)
GATEWAY_FORWARD=80:10.147.20.10:80,443:10.147.20.10:443
```

**Access**:
```bash
# Dev team (via ZeroTier)
http://10.147.20.5:3000    # Frontend dev
http://10.147.20.5:8000    # API dev
psql -h 10.147.20.5 -p 5432  # Database

# Clients (via internet)
https://staging.example.com  # Public staging (→ Gateway → 10.147.20.10)
```

### Example 2: Home Lab + Public Services

Private home services + select public access:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true

# Backend: Private services
BACKEND_FORWARD=22:ssh:22,873:rsync:873,9000:portainer:9000,8086:influxdb:8086

# Gateway: Public blog
GATEWAY_FORWARD=80:10.147.20.20:80,443:10.147.20.20:443
```

**Access**:
```bash
# Private (ZeroTier only)
ssh admin@10.147.20.5 -p 22
http://10.147.20.5:9000  # Portainer

# Public (internet)
https://blog.example.com  # Public blog
```

### Example 3: Multi-Region API Gateway

APIs in different locations:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true

# Backend: Local region APIs
BACKEND_FORWARD=8001:api-local-1:8000,8002:api-local-2:8000

# Gateway: Remote region APIs
GATEWAY_FORWARD=8003:10.147.20.30:8000,8004:10.147.20.31:8000
```

**docker-compose.yml**:
```yaml
services:
  zerotier-sidecar:
    ports:
      - "8001:8001"  # Backend
      - "8002:8002"  # Backend
      - "8003:8003"  # Gateway
      - "8004:8004"  # Gateway
```

**Access**:
```bash
# From ZeroTier
curl http://10.147.20.5:8001/api  # Local API 1
curl http://10.147.20.5:8002/api  # Local API 2

# From internet
curl http://YOUR_IP:8003/api      # Remote API 1
curl http://YOUR_IP:8004/api      # Remote API 2
```

### Example 4: Admin Tools + Public Website

Private admin access + public website:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true

# Backend: Admin tools (secure)
BACKEND_FORWARD=9001:grafana:3000,9002:prometheus:9090,9003:admin-panel:8080

# Gateway: Public website
GATEWAY_FORWARD=80:10.147.20.50:80,443:10.147.20.50:443

# Optional: Restrict public access
ALLOWED_SOURCES=203.0.113.0/24
```

**Access**:
```bash
# Admin (ZeroTier only)
http://10.147.20.5:9001  # Grafana
http://10.147.20.5:9002  # Prometheus
http://10.147.20.5:9003  # Admin panel

# Public
https://www.example.com   # Website
```

### Example 5: IoT Hub with Cloud Integration

Local IoT devices + cloud API:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true

# Backend: IoT services
BACKEND_FORWARD=1883:mosquitto:1883,8883:mosquitto:8883,8123:homeassistant:8123

# Gateway: Cloud webhook receiver
GATEWAY_FORWARD=8443:10.147.20.100:8443
```

**Access**:
```bash
# IoT devices (ZeroTier)
mqtt://10.147.20.5:1883

# Cloud webhooks (internet)
POST https://YOUR_IP:8443/webhook
```

## 🔐 Security Best Practices

### 1. Separate Backend and Gateway Ports

Never overlap port numbers:

```bash
# ❌ Bad: Same port for both
BACKEND_FORWARD=80:web:80
GATEWAY_FORWARD=80:10.147.20.5:80  # Conflict!

# ✅ Good: Different ports
BACKEND_FORWARD=8080:web:80
GATEWAY_FORWARD=80:10.147.20.5:80
```

### 2. Restrict Gateway with IP Filtering

```bash
GATEWAY_MODE=true
GATEWAY_FORWARD=80:10.147.20.5:80

# Allow only specific IPs for Gateway
ALLOWED_SOURCES=203.0.113.0/24,198.51.100.50
```

Backend mode (ZeroTier) is automatically restricted to ZeroTier network.

### 3. Use Different Networks

Isolate backend services:

```yaml
services:
  zerotier-sidecar:
    networks:
      - frontend_net   # Gateway targets
      - backend_net    # Backend targets

  public-web:
    networks:
      - frontend_net

  private-db:
    networks:
      - backend_net    # Not accessible from Gateway
```

### 4. Firewall Rules

```bash
# Host firewall
ufw allow 80/tcp    # Gateway only
ufw allow 443/tcp   # Gateway only
ufw deny 8080/tcp   # Backend ports not exposed

# ZeroTier flow rules
# Allow Backend traffic only from ZeroTier
accept ipsrc <ZT_NETWORK_RANGE>;
drop;
```

### 5. Minimal Public Exposure

```bash
# Only expose what must be public
GATEWAY_FORWARD=80:10.147.20.5:80,443:10.147.20.5:443

# Keep management/admin on Backend only
BACKEND_FORWARD=22:ssh:22,9000:admin:9000
```

## 🔧 Advanced Configuration

### Load Balancing Hybrid Setup

```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true

# Backend: Direct container access
BACKEND_FORWARD=8001:api-1:8000,8002:api-2:8000,8003:api-3:8000

# Gateway: Load balanced ZeroTier service
GATEWAY_FORWARD=80:10.147.20.100:80  # ZT load balancer
```

ZeroTier load balancer (10.147.20.100) distributes to multiple backends.

### Multi-Network Hybrid

Join multiple ZeroTier networks:

```bash
# Multiple networks
ZT_NETWORK=network1_id,network2_id

GATEWAY_MODE=true

# Backend: Local containers
BACKEND_FORWARD=8080:web:80

# Gateway: Services on different ZT networks
GATEWAY_FORWARD=80:10.147.20.5:80,8443:172.28.30.10:443
```

### Dynamic Port Mapping

```bash
# Backend: Many services
BACKEND_FORWARD=8001:svc1:80,8002:svc2:80,8003:svc3:80,...,8099:svc99:80

# Gateway: Few public endpoints
GATEWAY_FORWARD=80:10.147.20.5:80,443:10.147.20.5:443
```

### SSL Termination Strategy

**Option 1: Gateway handles SSL**
```bash
GATEWAY_FORWARD=443:10.147.20.5:80  # SSL → HTTP
```

**Option 2: ZeroTier service handles SSL**
```bash
GATEWAY_FORWARD=443:10.147.20.5:443  # SSL → SSL
```

**Option 3: Backend SSL only**
```bash
BACKEND_FORWARD=8443:api:443  # SSL on Backend
GATEWAY_FORWARD=80:10.147.20.5:80  # HTTP on Gateway
```

## 📊 Monitoring

### Traffic Separation

```bash
# Monitor Gateway traffic (from internet)
docker exec zerotier-sidecar netstat -an | grep ':80\|:443'

# Monitor Backend traffic (from ZeroTier)
docker exec zerotier-sidecar netstat -an | grep ':8080\|:8081'
```

### Resource Usage by Mode

```bash
# Overall stats
docker stats zerotier-sidecar

# Connection count
docker exec zerotier-sidecar ss -s

# Per-port connection count
docker exec zerotier-sidecar netstat -an | grep ESTABLISHED | awk '{print $4}' | sort | uniq -c
```

### Log Separation

```bash
# Gateway mode logs
docker logs zerotier-sidecar 2>&1 | grep -i gateway

# Backend mode logs
docker logs zerotier-sidecar 2>&1 | grep -i backend

# Port forwarding logs
docker logs zerotier-sidecar 2>&1 | grep "Port forwarding"
```

## 🐛 Troubleshooting

### Port Conflicts

```bash
# Check for conflicts
docker exec zerotier-sidecar netstat -tuln | grep LISTEN

# Ensure no overlap
BACKEND_FORWARD=8080:web:80   # OK
GATEWAY_FORWARD=80:10.147.20.5:80  # OK (different port)
```

### Gateway Not Working

```bash
# 1. Verify GATEWAY_MODE is enabled
docker logs zerotier-sidecar | grep "Gateway mode"

# 2. Check v2.x image
docker inspect zerotier-sidecar | grep Image
# Should show: gateway tag

# 3. Verify ports are exposed
docker ps | grep zerotier-sidecar
# Should show: 0.0.0.0:80->80/tcp
```

### Backend Not Working

```bash
# 1. Check container network
docker network inspect hybrid_network

# 2. Test DNS resolution
docker exec zerotier-sidecar nslookup web

# 3. Test local connectivity
docker exec zerotier-sidecar curl http://web:80
```

### Mixed Traffic Issues

```bash
# Separate testing:

# Test Gateway (from internet)
curl http://YOUR_PUBLIC_IP:80

# Test Backend (from ZeroTier device)
ZT_IP=$(docker exec zerotier-sidecar zerotier-cli listnetworks | awk '{print $9}')
curl http://$ZT_IP:8080
```

## 📊 Mode Comparison

| Feature | Backend Only | Gateway Only | Hybrid Mode |
|---------|--------------|--------------|-------------|
| **Image** | `:latest` v1.x | `:gateway` v2.x | `:gateway` v2.x |
| **ZT→Docker** | ✅ Yes | ❌ No | ✅ Yes |
| **Internet→ZT** | ❌ No | ✅ Yes | ✅ Yes |
| **Port Exposure** | Not needed | Required | Required (Gateway only) |
| **GATEWAY_MODE** | N/A | `true` | `true` |
| **Config Vars** | PORT_FORWARD | PORT_FORWARD | BACKEND_FORWARD + GATEWAY_FORWARD |
| **Public IP** | Not needed | Required | Required |
| **Use Cases** | Remote access | Public exposure | Both |

## 📚 Related Documentation

- **[Backend Mode](Backend-Mode)** - ZeroTier → Docker details
- **[Gateway Mode](Gateway-Mode)** - Internet → ZeroTier details
- **[Configuration Reference](Configuration)** - All configuration options
- **[Troubleshooting Guide](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions

---

**Need help?** Check the [Troubleshooting Guide](Troubleshooting) or open an issue on [GitHub](https://github.com/alexbic/zerotier-sidecar/issues).
