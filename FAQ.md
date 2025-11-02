# ❓ Frequently Asked Questions (FAQ)

**🌐 Language**: **English** | [Русский](FAQ.ru)


Common questions and answers about ZeroTier Sidecar.

## 📦 General Questions

### What is ZeroTier Sidecar?

ZeroTier Sidecar is a Docker container that bridges ZeroTier networks with Docker containers. It enables secure remote access to containerized services or exposes ZeroTier services to the internet.

### Which version should I use?

- **v2.x (`:latest`)**: Current version - All modes (Backend, Gateway, and Hybrid)
- **v1.x (`:core`, `:v1.1.1`)**: Legacy version - Backend mode only

**Recommendation**: Use `:latest` (v2.x) for all new projects. It includes all features with backward compatibility.

### What's the difference between Backend and Gateway mode?

| Feature | Backend Mode | Gateway Mode |
|---------|--------------|--------------|
| **Traffic** | ZeroTier → Docker | Internet → ZeroTier |
| **Use Case** | Remote access to containers | Public access to ZeroTier services |
| **Target** | Container names/IPs | ZeroTier IPs |
| **Public IP** | Not required | Required |

### Can I use both modes simultaneously?

Yes! Use **Hybrid Mode** with `:latest` (v2.x). See [Hybrid Mode](Modes#-hybrid-mode) documentation.

## 🔧 Setup & Configuration

### Do I need a public IP?

- **Backend mode**: No, only ZeroTier network access needed
- **Gateway mode**: Yes, requires a server with public IP
- **Hybrid mode**: Yes, for Gateway functionality

### How do I get a ZeroTier Network ID?

1. Go to [my.zerotier.com](https://my.zerotier.com/)
2. Sign up / Log in
3. Click "Create A Network"
4. Copy the 16-character Network ID (e.g., `1234567890abcdef`)

### Can I use multiple ZeroTier networks?

Yes! Separate network IDs with commas:

```bash
ZT_NETWORK=network1_id,network2_id,network3_id
```

### What are the minimum Docker requirements?

- **Docker**: 20.10+
- **Docker Compose**: 1.29+ (v2 recommended)
- **Privileges**: Requires `privileged: true` and `/dev/net/tun` device
- **Capabilities**: `NET_ADMIN` and `SYS_ADMIN`

### Why does it need privileged mode?

ZeroTier creates a virtual network interface (`zt0`) which requires:
- Access to `/dev/net/tun` device
- `NET_ADMIN` capability for network configuration
- `SYS_ADMIN` for routing table modifications

This is standard for any VPN/tunnel software in containers.

## 🌐 Networking

### Can I use container names in PORT_FORWARD?

**Backend mode**: Yes! Container names are resolved automatically:
```bash
PORT_FORWARD=80:nginx:80,3000:app:3000
```

**Gateway mode**: No, use ZeroTier IPs only:
```bash
# Note: GATEWAY_FORWARD is planned for future releases
# Current version (v2.0.x): use PORT_FORWARD for all modes
PORT_FORWARD=80:10.147.20.5:80
```

### How does container name resolution work?

The sidecar uses Docker's embedded DNS (127.0.0.11) to resolve container names to IPs at startup. Containers must be on the same Docker network.

### What if container name resolution fails?

Use IP addresses instead:

```bash
# Find container IP
docker inspect my-container | grep IPAddress

# Use IP in PORT_FORWARD
PORT_FORWARD=80:172.18.0.5:80
```

### Can containers be on different Docker networks?

The sidecar can connect to multiple networks:

```yaml
services:
  zerotier-sidecar:
    networks:
      - network1
      - network2
      - network3
```

Then use container names from any network in `PORT_FORWARD`.

### What ports can I forward?

Any TCP/UDP port from 1-65535. Common examples:
- **HTTP**: 80, 8080
- **HTTPS**: 443, 8443
- **SSH**: 22
- **Database**: 3306 (MySQL), 5432 (PostgreSQL)
- **Custom**: Any application port

### Can I forward the same port to multiple containers?

No, each external port can only forward to one target. Use different external ports:

```bash
# ❌ Wrong: Port 80 used twice
PORT_FORWARD=80:web1:80,80:web2:80

# ✅ Correct: Different external ports
PORT_FORWARD=8001:web1:80,8002:web2:80
```

## 🔐 Security

### Is ZeroTier secure?

Yes! ZeroTier provides:
- **End-to-end encryption**: 256-bit encryption
- **Authentication**: Device authorization required
- **Private networks**: Networks are private by default
- **Flow rules**: Granular access control

### How do I restrict access to specific IPs?

Use `ALLOWED_SOURCES` (Gateway mode):

```bash
# Allow specific IPs/ranges
ALLOWED_SOURCES=203.0.113.0/24,198.51.100.50/32
```

Backend mode is automatically restricted to ZeroTier network.

### Should I expose database ports?

**For development**: OK with caution
```bash
PORT_FORWARD=5432:postgres:5432
```

**For production**: Use SSH tunnel instead
```bash
# Only expose SSH
PORT_FORWARD=22:ssh:22

# Then tunnel
ssh -L 5432:postgres:5432 user@ZEROTIER_IP
```

### Can I use SSL/TLS?

Yes, several options:

**1. Target service handles SSL**:
```bash
PORT_FORWARD=443:web:443
```

**2. SSL termination proxy**:
```bash
# Nginx with SSL → backend HTTP
PORT_FORWARD=443:nginx-ssl:443
```

**3. Let's Encrypt** on target service

### What about firewall rules?

**Host firewall**: Allow ZeroTier
```bash
# Allow ZeroTier traffic
ufw allow 9993/udp  # ZeroTier port
```

**Gateway mode**: Allow public ports
```bash
ufw allow 80/tcp
ufw allow 443/tcp
```

**Container firewall**: Use ZeroTier flow rules or Docker network isolation

## 🚀 Performance

### What's the performance overhead?

Minimal:
- **ZeroTier**: ~1-5ms latency (depends on peer distance)
- **Port forwarding**: Negligible (<1ms)
- **CPU**: Low (<5% for typical traffic)
- **Memory**: ~50-100MB

### Can it handle production traffic?

Yes! ZeroTier Sidecar is production-ready:
- **Throughput**: Depends on ZeroTier network and host resources
- **Connections**: Handles thousands of concurrent connections
- **Reliability**: Automatic reconnection and failover

### How many ports can I forward?

No hard limit, but recommendations:
- **Typical**: 1-10 ports
- **Maximum tested**: 50+ ports
- **Best practice**: Only forward what you need

### Will it slow down my containers?

No. The sidecar acts as a network proxy and doesn't affect container performance. Traffic flows: `Client → Sidecar → Container`, with negligible overhead.

## 🔄 Operations

### How do I update the container?

```bash
# Pull latest image
docker-compose pull

# Recreate container
docker-compose up -d
```

Your ZeroTier identity persists in the volume.

### Will my ZeroTier IP change after restart?

No, if you persist the data volume:

```yaml
volumes:
  - ./sidecar-data:/var/lib/zerotier-one  # Persistent identity
```

Without persistence, you'll get a new IP and need to re-authorize.

### How do I backup my configuration?

```bash
# Backup ZeroTier identity
tar -czf zerotier-backup.tar.gz sidecar-data/

# Backup configuration
cp .env .env.backup
cp docker-compose.yml docker-compose.yml.backup
```

### Can I run multiple sidecars?

Yes! Use different container names and networks:

```yaml
services:
  zerotier-sidecar-1:
    container_name: zt-sidecar-1
    environment:
      - ZT_NETWORK=network1_id

  zerotier-sidecar-2:
    container_name: zt-sidecar-2
    environment:
      - ZT_NETWORK=network2_id
```

### How do I check if it's working?

```bash
# 1. Check container status
docker ps | grep zerotier-sidecar

# 2. Check ZeroTier connection
docker exec zerotier-sidecar zerotier-cli status

# 3. Check network membership
docker exec zerotier-sidecar zerotier-cli listnetworks

# 4. Check logs
docker logs zerotier-sidecar

# 5. Test connectivity
ping ZEROTIER_IP
```

## 🐛 Troubleshooting

### Container keeps restarting

Common causes:

**1. Missing ZT_NETWORK**:
```bash
# Add to .env
ZT_NETWORK=your_network_id
```

**2. No /dev/net/tun access**:
```yaml
devices:
  - /dev/net/tun:/dev/net/tun  # Required!
```

**3. Not privileged**:
```yaml
privileged: true  # Required!
```

### Can't reach services

**1. Check container is authorized** in ZeroTier Central

**2. Verify port forwarding**:
```bash
docker logs zerotier-sidecar | grep "Port forwarding"
```

**3. Test locally first**:
```bash
docker exec zerotier-sidecar curl http://target-service:80
```

**4. Check firewall**:
```bash
# Host firewall
sudo ufw status

# Container firewall
docker exec zerotier-sidecar iptables -L -n
```

### Container name not resolving

**1. Ensure same network**:
```yaml
services:
  zerotier-sidecar:
    networks:
      - app_network

  target-service:
    networks:
      - app_network  # Must be same!
```

**2. Check DNS**:
```bash
docker exec zerotier-sidecar nslookup target-service
```

**3. Use IP as fallback**:
```bash
docker inspect target-service | grep IPAddress
```

### ZeroTier not connecting

**1. Check internet connection**

**2. Check ZeroTier service**:
```bash
docker exec zerotier-sidecar zerotier-cli status
```

**3. Rejoin network**:
```bash
docker exec zerotier-sidecar zerotier-cli leave NETWORK_ID
docker exec zerotier-sidecar zerotier-cli join NETWORK_ID
```

**4. Check my.zerotier.com** - Authorize the device

### Gateway mode not working

**1. Verify you're using latest image**:
```yaml
image: alexbic/zerotier-sidecar:latest  # v2.x with Gateway support
```

**2. Enable gateway mode**:
```bash
GATEWAY_MODE=true
```

**3. Expose ports**:
```yaml
ports:
  - "80:80"
  - "443:443"
```

**4. Check public IP**:
```bash
curl ifconfig.me
```

## 🆚 Comparisons

### ZeroTier Sidecar vs VPN?

| Feature | ZeroTier Sidecar | Traditional VPN |
|---------|------------------|-----------------|
| **Setup** | Simple (Docker Compose) | Complex (VPN server setup) |
| **Overhead** | Low | Medium-High |
| **Peer-to-peer** | Yes (direct connections) | No (via VPN server) |
| **Selective access** | Yes (per-container) | No (all-or-nothing) |
| **Port forwarding** | Built-in | Manual setup |
| **Best for** | Container access | Full network access |

### ZeroTier Sidecar vs Docker port mapping?

| Feature | ZeroTier Sidecar | Docker Ports (-p) |
|---------|------------------|-------------------|
| **Remote access** | Anywhere (ZeroTier) | Local network only |
| **Security** | Encrypted (ZeroTier) | Unencrypted |
| **Public IP** | Not required | Required for internet |
| **Firewall** | ZeroTier flow rules | Host firewall |
| **Best for** | Secure remote access | Local development |

### v1.x vs v2.x?

| Feature | v1.x (`:core`, `:v1.1.1`) | v2.x (`:latest`) |
|---------|---------------------------|------------------|
| **Backend mode** | ✅ Yes | ✅ Yes |
| **Gateway mode** | ❌ No | ✅ Yes |
| **Hybrid mode** | ❌ No | ✅ Yes |
| **Image size** | Smaller | Slightly larger |
| **Dependencies** | Minimal | Includes socat |
| **Status** | Legacy | Current |
| **Recommended** | Backward compatibility | All new deployments |

## 📚 Resources

### Where can I learn more?

- **[Quick Start Guide](Quick-Start-Guide)** - 5-minute setup
- **[Configuration Reference](Configuration)** - All options
- **[Operation Modes](Modes)** - Backend, Gateway, and Hybrid modes
- **[Troubleshooting](Troubleshooting)** - Problem solving

### Where do I get help?

- **GitHub Issues**: [Report bugs](https://github.com/alexbic/zerotier-sidecar/issues)
- **GitHub Discussions**: [Ask questions](https://github.com/alexbic/zerotier-sidecar/discussions)
- **ZeroTier Docs**: [ZeroTier documentation](https://docs.zerotier.com/)

### How do I contribute?

1. Fork the repository
2. Create feature branch
3. Make your changes
4. Submit pull request

See [GitHub repository](https://github.com/alexbic/zerotier-sidecar) for details.

## 💡 Advanced Topics

### Can I use Docker Swarm / Kubernetes?

**Docker Swarm**: Yes, with considerations:
```yaml
services:
  zerotier-sidecar:
    deploy:
      mode: global  # One per node
    volumes:
      - zerotier-data:/var/lib/zerotier-one
```

**Kubernetes**: Possible but not officially supported. Consider using ZeroTier DaemonSet.

### Can I automate device authorization?

Not directly (security feature), but you can:

1. **Use API**: ZeroTier Central API for automation
2. **Flow rules**: Auto-allow based on identity
3. **Scripts**: Monitor and authorize via API

### Can I monitor traffic?

Yes:

```bash
# Real-time traffic
docker exec zerotier-sidecar iftop -i zt0

# Connection stats
docker exec zerotier-sidecar netstat -an | grep ESTABLISHED

# Docker stats
docker stats zerotier-sidecar
```

### Can I use custom ZeroTier root servers?

Yes, mount custom configuration:

```yaml
volumes:
  - ./planet:/var/lib/zerotier-one/planet
```

See [ZeroTier documentation](https://docs.zerotier.com/) for custom roots.

### Does it support IPv6?

ZeroTier supports IPv6. If you have issues:

```yaml
sysctls:
  - net.ipv6.conf.all.disable_ipv6=1  # Disable if needed
```

---

**Still have questions?** Check the [Troubleshooting Guide](Troubleshooting) or ask on [GitHub Discussions](https://github.com/alexbic/zerotier-sidecar/discussions).
