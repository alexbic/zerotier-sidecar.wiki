**🌐 Language**: **English** | [Русский](Backend-Mode.ru)

---

# 🔙 Backend Mode (v1.x)

Backend Mode allows you to access Docker containers from anywhere via ZeroTier network. This is the original mode available in v1.x (`:latest` tag).

## 🎯 Use Cases

- **Remote Access**: Access home lab services from anywhere
- **Development**: Connect to dev environments remotely
- **SSH Access**: Secure SSH tunnels through ZeroTier
- **File Services**: Remote rsync, NAS, backup services
- **IoT**: Connect IoT devices and services across networks

## 📊 Architecture

```
┌─────────────────┐    ZeroTier     ┌─────────────────┐
│  Remote         │◄──────────────►│  Sidecar        │
│  Client         │                │  Container      │
│ (Home/Office)   │                └─────────────────┘
└─────────────────┘                         │
                                   Docker Network
                                            │
                                   ┌─────────────────┐
                                   │  Target Service │
                                   │  (web/ssh/etc)  │
                                   └─────────────────┘
```

**Traffic Flow**: Remote Client → ZeroTier Network → Sidecar Container → Docker Network → Target Service

## 📋 Prerequisites

1. **ZeroTier Account**: Sign up at [my.zerotier.com](https://my.zerotier.com)
2. **ZeroTier Network**: Create a network and note the Network ID
3. **Docker**: Docker and Docker Compose installed
4. **Target Services**: Containers you want to access

## 🚀 Quick Setup

### 1. Basic Configuration

**docker-compose.yml**:
```yaml
version: "3.8"

services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:latest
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

  # Your target services
  web-server:
    image: nginx:alpine
    networks:
      - app_network

  ssh-server:
    image: linuxserver/openssh-server
    networks:
      - app_network

networks:
  app_network:
    name: my_app_network
```

**.env**:
```bash
# ZeroTier Network ID
ZT_NETWORK=1234567890abcdef

# Port Forwarding Rules
PORT_FORWARD=80:web-server:80,22:ssh-server:22
```

### 2. Start Services

```bash
docker-compose up -d
```

### 3. Authorize Device

1. Go to [my.zerotier.com](https://my.zerotier.com/)
2. Click on your network
3. Scroll to "Members" section
4. Find your device (check recent join time)
5. Check the "Auth" checkbox
6. Wait 10-30 seconds for IP assignment

### 4. Get ZeroTier IP

```bash
docker exec zerotier-sidecar zerotier-cli listnetworks
```

Example output:
```
200 listnetworks <nwid> <name> <mac> <status> <type> <dev> <ZT assigned ips>
200 listnetworks 1234567890abcdef my-network aa:bb:cc:dd:ee:ff OK PRIVATE zt0 10.147.20.5/24
```

Your ZeroTier IP: `10.147.20.5`

### 5. Access Services

From any device on the ZeroTier network:

```bash
# Web server
curl http://10.147.20.5:80

# SSH server
ssh user@10.147.20.5 -p 22
```

## 💡 Common Examples

### Example 1: Web Application Stack

Access complete web stack (nginx, app, database) remotely:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
PORT_FORWARD=80:nginx:80,443:nginx:443,5432:postgres:5432
```

**docker-compose.yml**:
```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:latest
    # ... (standard config)
    networks:
      - web_network

  nginx:
    image: nginx:alpine
    networks:
      - web_network

  app:
    image: myapp:latest
    networks:
      - web_network

  postgres:
    image: postgres:15
    networks:
      - web_network

networks:
  web_network:
    name: web_network
```

**Access**:
```bash
# Web interface
https://10.147.20.5:443

# Direct database access (for backups, migrations)
psql -h 10.147.20.5 -p 5432 -U postgres
```

### Example 2: Home Lab Services

Access multiple home services:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
PORT_FORWARD=22:ssh-server:22,873:rsync-server:873,8080:portainer:9000,3000:grafana:3000
```

**Access**:
```bash
# SSH access
ssh admin@10.147.20.5 -p 22

# Rsync backup
rsync -avz /local/path/ rsync://10.147.20.5:873/backup/

# Portainer dashboard
http://10.147.20.5:8080

# Grafana monitoring
http://10.147.20.5:3000
```

### Example 3: Development Environment

Remote access to dev environment:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
PORT_FORWARD=8000:django:8000,3000:react:3000,5432:postgres:5432,6379:redis:6379
```

**Access**:
```bash
# Backend API
http://10.147.20.5:8000/api

# Frontend
http://10.147.20.5:3000

# Database
psql -h 10.147.20.5 -p 5432

# Redis
redis-cli -h 10.147.20.5 -p 6379
```

### Example 4: File Server (NAS)

Access network storage remotely:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
PORT_FORWARD=445:samba:445,2049:nfs:2049,873:rsync:873
```

**Access**:
```bash
# SMB/Samba
mount -t cifs //10.147.20.5/share /mnt/remote

# NFS
mount -t nfs 10.147.20.5:/export /mnt/nfs

# Rsync
rsync -avz 10.147.20.5::module /local/backup/
```

### Example 5: IoT Services

Access IoT platform and devices:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
PORT_FORWARD=1883:mosquitto:1883,8086:influxdb:8086,3000:grafana:3000,8123:homeassistant:8123
```

**Access**:
```bash
# MQTT broker
mosquitto_pub -h 10.147.20.5 -p 1883 -t "test" -m "hello"

# InfluxDB
curl http://10.147.20.5:8086/query

# Home Assistant
http://10.147.20.5:8123
```

## 🔐 Security Best Practices

### 1. Network Isolation

Use dedicated Docker networks:

```yaml
networks:
  zerotier_net:
    name: zerotier_network
    internal: false  # Allow external access

  backend_net:
    name: backend_network
    internal: true  # Isolated backend
```

### 2. Minimal Port Exposure

Only forward ports you actually need:

```bash
# ❌ Bad: Exposing everything
PORT_FORWARD=22:server:22,80:server:80,443:server:443,3306:server:3306,5432:server:5432

# ✅ Good: Only what's needed
PORT_FORWARD=80:web:80,443:web:443
```

### 3. ZeroTier Flow Rules

Add flow rules in ZeroTier Central to restrict access:

```
# Allow only specific ports
accept ipprotocol tcp and dport 80;
accept ipprotocol tcp and dport 443;
drop;
```

### 4. Container Firewalls

Add iptables rules in target containers:

```bash
# Only allow from ZeroTier network
iptables -A INPUT -s 10.147.20.0/24 -j ACCEPT
iptables -A INPUT -j DROP
```

## 🔧 Advanced Configuration

### Using IP Addresses Instead of Names

If container name resolution fails:

```bash
# Find container IP
docker inspect web-server | grep IPAddress

# Use IP in PORT_FORWARD
PORT_FORWARD=80:172.18.0.5:80
```

### Multiple ZeroTier Networks

Join multiple networks:

**.env**:
```bash
ZT_NETWORK=network1_id,network2_id,network3_id
PORT_FORWARD=80:web:80
```

### Persistent Identity

Preserve ZeroTier identity across restarts:

```yaml
volumes:
  - ./sidecar-data:/var/lib/zerotier-one  # Persistent storage
```

**Backup**:
```bash
# Backup identity
tar -czf zerotier-backup.tar.gz sidecar-data/

# Restore identity
tar -xzf zerotier-backup.tar.gz
```

### Custom DNS

If you need custom DNS:

```yaml
services:
  zerotier-sidecar:
    environment:
      - DNS_SERVERS=1.1.1.1,8.8.8.8
```

## 📊 Monitoring

### Check Connection Status

```bash
# ZeroTier status
docker exec zerotier-sidecar zerotier-cli status

# Network list
docker exec zerotier-sidecar zerotier-cli listnetworks

# Peers
docker exec zerotier-sidecar zerotier-cli listpeers
```

### View Port Forwarding

```bash
# Check logs for port forwarding setup
docker logs zerotier-sidecar | grep "Port forwarding"
```

Expected output:
```
✅ Port forwarding: 80 → web-server:80 (172.18.0.5)
✅ Port forwarding: 22 → ssh-server:22 (172.18.0.4)
```

### Test Connectivity

```bash
# From sidecar to target
docker exec zerotier-sidecar ping web-server

# From ZeroTier network to sidecar
ping 10.147.20.5

# Test specific port
telnet 10.147.20.5 80
```

## 🐛 Troubleshooting

### Port Not Accessible

```bash
# 1. Check service is running
docker ps | grep web-server

# 2. Check port forwarding logs
docker logs zerotier-sidecar | grep "Port forwarding"

# 3. Test locally first
docker exec zerotier-sidecar curl http://web-server:80

# 4. Check iptables
docker exec zerotier-sidecar iptables -L -n
```

### Container Name Not Resolving

```bash
# 1. Check containers are on same network
docker network inspect my_app_network

# 2. Test DNS resolution
docker exec zerotier-sidecar nslookup web-server

# 3. Use IP as fallback
docker inspect web-server | grep IPAddress
PORT_FORWARD=80:172.18.0.5:80
```

### ZeroTier Not Connected

```bash
# 1. Check ZeroTier status
docker exec zerotier-sidecar zerotier-cli status

# 2. Check network authorization
# Go to my.zerotier.com and verify device is authorized

# 3. Rejoin network
docker exec zerotier-sidecar zerotier-cli leave <network_id>
docker exec zerotier-sidecar zerotier-cli join <network_id>
```

## 📚 Related Documentation

- **[Configuration Reference](Configuration)** - All configuration options
- **[Troubleshooting Guide](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions

---

**Need Gateway or Hybrid mode?** Check out [Gateway Mode](Gateway-Mode) documentation.
