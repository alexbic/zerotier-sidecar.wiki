# 🔄 Operation Modes

**🌐 Language**: **English** | [Русский](Modes.ru)

ZeroTier Sidecar supports three operation modes for different networking scenarios.

## 📊 Quick Comparison

| Mode | Direction | Version | Use Case |
|------|-----------|---------|----------|
| **Backend** | ZeroTier → Docker | v1.x, v2.x | Remote access to local services |
| **Gateway** | Internet → ZeroTier | v2.x only | Expose ZeroTier services publicly |
| **Hybrid** | Both directions | v2.x only | Combined remote + public access |

**Traffic Flow**:
```
Backend:  ZeroTier Network → Sidecar → Docker Containers
Gateway:  Internet → Sidecar → ZeroTier Network
Hybrid:   Internet/ZeroTier → Sidecar → ZeroTier/Docker
```

---

## 🔙 Backend Mode

**Purpose**: Access Docker containers from ZeroTier network.

**How it works**:
1. Join ZeroTier network
2. Forward ports from ZeroTier to Docker containers
3. Access via ZeroTier IP

**Key features**:
- ✅ No ports published to internet (more secure)
- ✅ Access services by container name
- ✅ Available in both v1.x and v2.x

### Configuration

**Minimal docker-compose.yml**:
```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:latest  # or :gateway for v2.x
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

  # Your application
  web:
    image: nginx:alpine
    networks:
      - app_network

networks:
  app_network:
```

**.env**:
```bash
ZT_NETWORK=your_zerotier_network_id
PORT_FORWARD=8080:web:80,8081:api:3000
# No GATEWAY_MODE needed (defaults to false)
```

**Access**:
```bash
# From any device in ZeroTier network:
curl http://SIDECAR_ZT_IP:8080  # → web:80
curl http://SIDECAR_ZT_IP:8081  # → api:3000
```

### Use Cases

**1. Home Lab Access**
```bash
# Access home services from anywhere
PORT_FORWARD=22:ssh-server:22,873:nas:873,9000:portainer:9000
```

**2. Development Environment**
```bash
# Access dev services remotely
PORT_FORWARD=3000:frontend:3000,8000:backend:8000,5432:postgres:5432
```

**3. Multi-Container Stack**
```bash
# Access entire application stack
PORT_FORWARD=80:nginx:80,3000:app:3000,6379:redis:6379,5432:db:5432
```

---

## 🌉 Gateway Mode

**Purpose**: Expose ZeroTier services to the internet.

**How it works**:
1. Publish ports to internet (via `ports:`)
2. Forward internet traffic to ZeroTier network
3. Access from anywhere via public IP

**Key features**:
- ✅ Make ZeroTier services publicly accessible
- ✅ IP filtering support (`ALLOWED_SOURCES`)
- ✅ Available in v2.x only (`:gateway` tag)

### Configuration

**⚠️ IMPORTANT**: Gateway mode **requires** publishing ports!

**docker-compose.yml**:
```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway  # v2.x required
    container_name: zerotier-sidecar
    restart: unless-stopped
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    ports:
      - "80:80"      # ⚠️ REQUIRED - publish to host
      - "443:443"
    env_file:
      - .env
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN
```

**.env**:
```bash
ZT_NETWORK=your_zerotier_network_id
GATEWAY_MODE=true  # Enable Gateway mode
PORT_FORWARD=80:10.147.20.10:80,443:10.147.20.10:443

# Optional: restrict access by IP
ALLOWED_SOURCES=203.0.113.0/24,198.51.100.50
```

**Access**:
```bash
# From anywhere on internet:
curl http://YOUR_PUBLIC_IP:80   # → 10.147.20.10:80 (via ZeroTier)
curl https://YOUR_PUBLIC_IP:443 # → 10.147.20.10:443 (via ZeroTier)
```

### Port Publishing Scenarios

**Scenario 1: Direct Internet Access**
```yaml
services:
  zerotier-sidecar:
    ports:
      - "80:80"    # Published to host (0.0.0.0:80)
      - "443:443"
```

**Scenario 2: Behind Reverse Proxy**
```yaml
services:
  nginx-proxy:
    ports:
      - "80:80"    # Only proxy published

  zerotier-sidecar:
    expose:
      - "8080"     # Only exposed to Docker network
    networks:
      - proxy_network  # ⚠️ Must be same network as proxy
```

### Use Cases

**1. Expose Staging Server**
```bash
# Public access to staging environment
GATEWAY_MODE=true
PORT_FORWARD=80:10.147.20.10:80,443:10.147.20.10:443
```

**2. Publish API Gateway**
```bash
# Public API access
GATEWAY_MODE=true
PORT_FORWARD=8080:10.147.20.20:8080
ALLOWED_SOURCES=203.0.113.0/24  # Limit to known IPs
```

**3. Remote Services via FORCE_ZEROTIER_ROUTES**
```bash
# Access network behind ZeroTier router
GATEWAY_MODE=true
FORCE_ZEROTIER_ROUTES=192.168.1.0/24:10.147.20.50
PORT_FORWARD=8080:192.168.1.10:80,8081:192.168.1.20:80
```

---

## 🔄 Hybrid Mode

**Purpose**: Combine Backend and Gateway modes simultaneously.

**How it works**:
1. Accept traffic from both internet and ZeroTier
2. Forward to both Docker containers and ZeroTier services
3. Flexible bidirectional routing

**Key features**:
- ✅ Both remote access and public exposure
- ✅ Mix Docker and ZeroTier destinations
- ✅ Available in v2.x only (`:gateway` tag)

> **⚠️ IMPORTANT - Current Configuration**:
>
> In current version (v2.0.x), use **`PORT_FORWARD`** variable for all port forwarding rules in Hybrid mode.
>
> Variables `BACKEND_FORWARD` and `GATEWAY_FORWARD` mentioned in some examples are **planned features** for future releases.
>
> **For now**: Combine all rules in `PORT_FORWARD=8080:web:80,80:10.147.20.5:80` - sidecar automatically detects direction by IP address.

### Configuration

**docker-compose.yml**:
```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway  # v2.x required
    container_name: zerotier-sidecar
    restart: unless-stopped
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    networks:
      - app_network
    ports:
      - "80:80"      # For Gateway mode destinations
      - "443:443"
    env_file:
      - .env
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN

  # Local app (Backend destination)
  web:
    image: nginx:alpine
    networks:
      - app_network

networks:
  app_network:
```

**.env**:
```bash
ZT_NETWORK=your_zerotier_network_id
GATEWAY_MODE=true  # Enable Hybrid mode

# Mix of Backend (Docker) and Gateway (ZeroTier) destinations
# Sidecar auto-detects: Docker network IPs vs ZeroTier IPs
PORT_FORWARD=8080:web:80,80:10.147.20.10:80,443:10.147.20.10:443

# Optional: IP filtering for Gateway traffic
ALLOWED_SOURCES=203.0.113.0/24
```

**How sidecar detects direction**:
- `web` (container name) → Docker network → Backend mode
- `10.147.20.10` (ZeroTier IP) → ZeroTier network → Gateway mode

**Port requirements**:
- Backend ports (8080 → web:80): NO publishing needed
- Gateway ports (80, 443): MUST be published in `ports:`

### Use Cases

**1. Dev Tools + Production Site**
```bash
# Private dev tools (Backend) + public site (Gateway)
GATEWAY_MODE=true
PORT_FORWARD=3000:dev-api:3000,5432:dev-db:5432,80:10.147.20.50:80,443:10.147.20.50:443
ALLOWED_SOURCES=0.0.0.0/0  # Public access to 80/443 only
```

**2. Mixed Infrastructure**
```bash
# Local Docker services + remote ZeroTier services
GATEWAY_MODE=true
PORT_FORWARD=8080:local-web:80,8081:local-api:3000,80:10.147.20.10:80
```

**3. Multi-Location Access**
```bash
# Office network + cloud services
GATEWAY_MODE=true
FORCE_ZEROTIER_ROUTES=192.168.10.0/24:10.147.20.10
PORT_FORWARD=8001:192.168.10.5:80,8002:10.147.20.20:8080,8003:local-app:80
```

---

## 🎯 Choosing the Right Mode

| Scenario | Recommended Mode |
|----------|------------------|
| Access home services remotely | **Backend** |
| Expose ZeroTier service to internet | **Gateway** |
| Development environment | **Backend** or **Hybrid** |
| Production with public + private services | **Hybrid** |
| Behind reverse proxy | **Gateway** with `expose:` |
| Multiple remote locations | **Backend** or **Hybrid** |

---

## 📚 Related Documentation

- **[Configuration](Configuration)** - All environment variables
- **[Best Practices](Configuration#-5-maximum-security-best-practice)** - Security and architecture
- **[FORCE_ZEROTIER_ROUTES](Configuration#force_zerotier_routes-)** - Advanced routing
- **[Quick Start](Quick-Start-Guide)** - Get started quickly
- **[Troubleshooting](Troubleshooting)** - Common issues
- **[FAQ](FAQ)** - Frequently asked questions

---

**Need help?** Check the [FAQ](FAQ) or open an issue on [GitHub](https://github.com/alexbic/zerotier-sidecar/issues).
