# 🌉 Gateway Mode (v2.x)

**🌐 Language**: **English** | [Русский](Gateway-Mode.ru)


Gateway Mode allows you to expose ZeroTier services to the internet. Traffic from internet clients is forwarded to services on your ZeroTier network. Available in v2.x (`:gateway` tag).

## 🎯 Use Cases

- **Public API Gateway**: Expose internal APIs to internet
- **Remote Service Access**: Make ZeroTier services publicly accessible
- **Temporary Public Access**: Quick public URLs for demos
- **Load Balancing**: Distribute internet traffic to ZeroTier nodes
- **CDN Origin**: Use ZeroTier services as CDN origin servers

## 📊 Architecture

```
┌─────────────────┐    Internet     ┌─────────────────┐
│  Internet       │◄──────────────►│  Sidecar        │
│  Client         │                │  Container      │
│ (Public)        │                │  (Public IP)    │
└─────────────────┘                └─────────────────┘
                                            │
                                      ZeroTier
                                            │
                                   ┌─────────────────┐
                                   │  ZeroTier       │
                                   │  Service        │
                                   │  (10.x.x.x)     │
                                   └─────────────────┘
```

**Traffic Flow**: Internet Client → Public IP → Sidecar Container → ZeroTier Network → Target Service

## 📋 Prerequisites

1. **Server with Public IP**: VPS, cloud instance, or home server with port forwarding
2. **ZeroTier Network**: Network with target services
3. **Docker v2.x Image**: Use `:gateway` tag
4. **Open Ports**: Ensure required ports are accessible from internet

## 🚀 Quick Setup

### 1. Basic Configuration

**docker-compose.yml**:
```yaml
version: "3.8"

services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway  # v2.x image!
    container_name: zerotier-sidecar
    restart: unless-stopped
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    ports:
      - "80:80"
      - "443:443"
    networks:
      - default
    env_file:
      - .env
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN

networks:
  default:
    name: gateway_net
```

**.env**:
```bash
# ZeroTier Network ID
ZT_NETWORK=1234567890abcdef

# Enable Gateway Mode
GATEWAY_MODE=true

# Port Forwarding: PUBLIC_PORT:ZEROTIER_IP:SERVICE_PORT
PORT_FORWARD=80:10.147.20.10:8080,443:10.147.20.10:8443
```

### 2. Key Differences from Backend Mode

| Feature | Backend Mode | Gateway Mode |
|---------|--------------|--------------|
| **Image Tag** | `:latest` | `:gateway` |
| **Direction** | ZeroTier → Docker | Internet → ZeroTier |
| **GATEWAY_MODE** | Not used | `GATEWAY_MODE=true` |
| **Target** | Container names/IPs | ZeroTier IPs only |
| **Ports** | No expose needed | Must expose ports |

**⚠️ IMPORTANT - Port Exposure in Gateway Mode**:

The **first port** in `PORT_FORWARD` (the public port) must be accessible to clients. There are two scenarios:

**Scenario 1: Direct Internet Access** (sidecar exposed to internet)
```yaml
services:
  zerotier-sidecar:
    environment:
      - PORT_FORWARD=80:10.147.20.5:8080,443:10.147.20.5:8443
    ports:
      - "80:80"    # ✅ REQUIRED - published to host
      - "443:443"  # ✅ REQUIRED - published to host
```

**Scenario 2: Behind Reverse Proxy** (nginx/traefik in front)
```yaml
services:
  zerotier-sidecar:
    environment:
      - PORT_FORWARD=80:10.147.20.5:8080
    expose:
      - "80"  # ✅ Only expose to Docker network, NOT to host
    networks:
      - proxy_network  # ✅ MUST be in same network as proxy

  nginx-proxy:
    image: nginx
    ports:
      - "80:80"  # Proxy publishes to internet
    networks:
      - proxy_network  # ✅ MUST be in same network as sidecar

networks:
  proxy_network:
```

- **`ports:`** - Publishes to host (0.0.0.0:80 → container:80)
- **`expose:`** - Only makes port available to other containers in same network
- When using reverse proxy, sidecar and proxy **MUST be in the same Docker network**

### 3. Start Service

```bash
docker-compose up -d
```

### 4. Verify Setup

```bash
# Check ZeroTier connection
docker exec zerotier-sidecar zerotier-cli listnetworks

# Check port forwarding
docker logs zerotier-sidecar | grep "Gateway mode"
```

Expected output:
```
✅ Gateway mode enabled
✅ Port forwarding: 80 → 10.147.20.10:8080
✅ Port forwarding: 443 → 10.147.20.10:8443
```

### 5. Test Access

```bash
# From internet
curl http://YOUR_PUBLIC_IP:80
curl https://YOUR_PUBLIC_IP:443
```

## 💡 Common Examples

### Example 1: Public Web Server

Expose internal web server to internet:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true
PORT_FORWARD=80:10.147.20.5:80,443:10.147.20.5:443
```

**docker-compose.yml**:
```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway
    ports:
      - "80:80"
      - "443:443"
    # ... (standard config)
```

**Access**:
```bash
# Public access
http://your-server.com
https://your-server.com
```

### Example 2: API Gateway

Expose multiple APIs on different ports:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true
PORT_FORWARD=8001:10.147.20.10:8000,8002:10.147.20.11:8000,8003:10.147.20.12:8000
```

**docker-compose.yml**:
```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway
    ports:
      - "8001:8001"
      - "8002:8002"
      - "8003:8003"
    # ... (standard config)
```

**Access**:
```bash
# API 1
curl http://YOUR_IP:8001/api/v1/users

# API 2
curl http://YOUR_IP:8002/api/v1/products

# API 3
curl http://YOUR_IP:8003/api/v1/orders
```

### Example 3: Temporary Demo Access

Quick public access for demos:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true
PORT_FORWARD=3000:10.147.20.5:3000

# Optional: Restrict access by IP
ALLOWED_SOURCES=203.0.113.0/24,198.51.100.50
```

**Access**:
```bash
# Demo URL
http://YOUR_IP:3000
```

After demo:
```bash
# Stop gateway
docker-compose down
```

### Example 4: Multi-Service Gateway

Expose multiple ZeroTier services:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true
PORT_FORWARD=80:10.147.20.5:80,8080:10.147.20.6:8080,9000:10.147.20.7:9000
```

**Services**:
- Port 80 → Web frontend (10.147.20.5:80)
- Port 8080 → API backend (10.147.20.6:8080)
- Port 9000 → Admin panel (10.147.20.7:9000)

### Example 5: Load Balancer

Distribute traffic across ZeroTier nodes:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true

# Note: Direct load balancing requires external LB
# Gateway forwards to single target per port
PORT_FORWARD=80:10.147.20.10:80
```

For true load balancing, use nginx/haproxy on ZeroTier network:

```
Internet → Gateway (80) → ZeroTier LB (10.147.20.10:80)
                              ↓
                    ┌─────────┼─────────┐
                    ↓         ↓         ↓
              Node1:80   Node2:80   Node3:80
```

## 🔐 Security Best Practices

### 1. IP Filtering

Restrict access to specific IPs:

**.env**:
```bash
GATEWAY_MODE=true
PORT_FORWARD=80:10.147.20.5:80

# Allow only specific IPs
ALLOWED_SOURCES=203.0.113.0/24,198.51.100.50/32
```

### 2. Use HTTPS

Always use TLS for public services:

```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway
    ports:
      - "443:443"  # HTTPS only
    # Don't expose port 80 for production
```

### 3. Rate Limiting

Add rate limiting on target service:

```nginx
# On ZeroTier service (nginx)
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

server {
    location /api/ {
        limit_req zone=api burst=20;
    }
}
```

### 4. Minimal Exposure

Only expose what's necessary:

```bash
# ❌ Bad: Exposing management ports
PORT_FORWARD=80:10.147.20.5:80,22:10.147.20.5:22,3306:10.147.20.5:3306

# ✅ Good: Only public services
PORT_FORWARD=80:10.147.20.5:80,443:10.147.20.5:443
```

### 5. ZeroTier Flow Rules

Add restrictive flow rules:

```
# Only allow from gateway
accept ipsrc <GATEWAY_ZT_IP>;
drop;
```

### 6. Firewall Rules

Configure host firewall:

```bash
# Allow only specific ports
ufw allow 80/tcp
ufw allow 443/tcp
ufw deny 22/tcp  # Block SSH from internet
```

## 🔧 Advanced Configuration

### SSL/TLS Termination

Let ZeroTier service handle TLS:

**.env**:
```bash
GATEWAY_MODE=true
PORT_FORWARD=443:10.147.20.5:443
```

ZeroTier service (nginx) handles certificates:
```nginx
server {
    listen 443 ssl;
    ssl_certificate /etc/ssl/cert.pem;
    ssl_certificate_key /etc/ssl/key.pem;
}
```

### Custom Headers

Add headers on target service:

```nginx
# On ZeroTier service
add_header X-Gateway "ZeroTier-Sidecar";
add_header X-Frame-Options "SAMEORIGIN";
```

### WebSocket Support

Gateway mode supports WebSockets:

**.env**:
```bash
GATEWAY_MODE=true
PORT_FORWARD=8080:10.147.20.5:8080
```

No special configuration needed - WebSocket upgrades work automatically.

### Logging

Enable detailed logging:

```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway
    environment:
      - LOG_LEVEL=debug
```

View logs:
```bash
docker logs -f zerotier-sidecar
```

## 📊 Monitoring

### Connection Statistics

```bash
# Check active connections
docker exec zerotier-sidecar netstat -an | grep ESTABLISHED

# Check port usage
docker exec zerotier-sidecar ss -tulpn
```

### Traffic Monitoring

```bash
# Monitor traffic
docker stats zerotier-sidecar

# Network usage
docker exec zerotier-sidecar iftop -i zt0
```

### Health Checks

Add health check to docker-compose:

```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway
    healthcheck:
      test: ["CMD", "zerotier-cli", "status"]
      interval: 30s
      timeout: 10s
      retries: 3
```

## 🐛 Troubleshooting

### Port Not Accessible from Internet

```bash
# 1. Check port is exposed
docker ps | grep zerotier-sidecar

# 2. Check host firewall
sudo ufw status
sudo iptables -L -n

# 3. Test locally first
curl http://localhost:80

# 4. Check gateway mode is enabled
docker logs zerotier-sidecar | grep "Gateway mode"
```

### Can't Reach ZeroTier Service

```bash
# 1. Verify ZeroTier connection
docker exec zerotier-sidecar zerotier-cli listnetworks

# 2. Test ZeroTier service reachability
docker exec zerotier-sidecar ping 10.147.20.5

# 3. Test service port
docker exec zerotier-sidecar curl http://10.147.20.5:8080

# 4. Check ZeroTier service is running
# (from another ZeroTier device)
ping 10.147.20.5
curl http://10.147.20.5:8080
```

### Wrong Image Version

```bash
# Verify you're using gateway tag
docker inspect zerotier-sidecar | grep Image

# Should show: alexbic/zerotier-sidecar:gateway

# If not, update docker-compose.yml
image: alexbic/zerotier-sidecar:gateway
docker-compose pull
docker-compose up -d
```

### Performance Issues

```bash
# Check CPU/memory usage
docker stats zerotier-sidecar

# Check connection count
docker exec zerotier-sidecar netstat -an | grep ESTABLISHED | wc -l

# Increase resources if needed
docker-compose down
docker-compose up -d --scale zerotier-sidecar=1 --force-recreate
```

## 🔄 Gateway vs Backend Comparison

| Feature | Backend Mode | Gateway Mode |
|---------|--------------|--------------|
| **Docker Image** | `:latest` (v1.x) | `:gateway` (v2.x) |
| **Traffic Direction** | ZeroTier → Containers | Internet → ZeroTier |
| **Primary Use** | Remote access to Docker | Public access to ZeroTier |
| **Target Format** | Container names/IPs | ZeroTier IPs only |
| **Port Exposure** | Not required | Required |
| **GATEWAY_MODE** | N/A | Must be `true` |
| **Public IP** | Not required | Required |
| **Dependencies** | socat (auto-installed) | socat (included in v2.x) |

## 📚 Related Documentation

- **[Hybrid Mode](Hybrid-Mode)** - Combine Backend + Gateway
- **[Configuration Reference](Configuration)** - All configuration options
- **[Troubleshooting Guide](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions

---

**Want both directions?** Check out [Hybrid Mode](Hybrid-Mode) documentation.
