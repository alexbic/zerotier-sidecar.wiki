**🌐 Language**: **English** | [Русский](Home.ru)

---

# 🌐 ZeroTier Sidecar - Documentation

Welcome to the **ZeroTier Sidecar** documentation! This is a powerful Docker container that bridges ZeroTier networks with Docker containers, enabling secure remote access and flexible networking solutions.

## 🎯 What is ZeroTier Sidecar?

ZeroTier Sidecar is a Docker sidecar container that creates a secure bridge between ZeroTier virtual networks and your Docker containers. It enables you to access your containerized services remotely through ZeroTier's encrypted mesh network, or expose your services to the internet through ZeroTier.

## ✨ Key Features

### 🔄 Three Operation Modes
- **Backend Mode** (v1.x) - Access Docker containers from ZeroTier network
- **Gateway Mode** (v2.x) - Expose ZeroTier services to the internet
- **Hybrid Mode** (v2.x) - Both directions simultaneously

### 🏷️ Smart Features
- **Container Name Resolution** - Use container names instead of IP addresses
- **Automatic IP Discovery** - Resolves container names to IPs at startup
- **Flexible Port Forwarding** - Forward multiple ports with simple configuration
- **Docker DNS Compatible** - Preserves Docker's embedded DNS (127.0.0.11)

### 🔐 Security
- **Encrypted Communication** - All traffic through ZeroTier's secure mesh
- **IP Filtering** - Control access with ALLOWED_SOURCES parameter
- **No VPN Required** - Direct peer-to-peer connections

## 📚 Documentation Structure

### Getting Started
- **[Quick Start Guide](Quick-Start-Guide)** - Get up and running in 5 minutes
- **[Installation](Installation)** - Detailed installation instructions
- **[Configuration](Configuration)** - Complete configuration reference

### Usage
- **[Backend Mode Examples](Backend-Mode)** - Access containers via ZeroTier
- **[Gateway Mode Examples](Gateway-Mode)** - Expose services to internet
- **[Hybrid Mode Examples](Hybrid-Mode)** - Combined mode usage

### Reference
- **[Environment Variables](Environment-Variables)** - All configuration options
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions

## 🚀 Quick Links

- **GitHub Repository**: [alexbic/zerotier-sidecar](https://github.com/alexbic/zerotier-sidecar)
- **Docker Hub**: [alexbic/zerotier-sidecar](https://hub.docker.com/r/alexbic/zerotier-sidecar)
- **GitHub Container Registry**: [ghcr.io/alexbic/zerotier-sidecar](https://github.com/alexbic/zerotier-sidecar/pkgs/container/zerotier-sidecar)

## 📦 Quick Install

### Core Mode (v1.x - Backend Only)
```bash
docker pull alexbic/zerotier-sidecar:latest
```

### Gateway Mode (v2.x - All Features)
```bash
docker pull alexbic/zerotier-sidecar:gateway
```

## 🎓 Learning Path

**New to ZeroTier Sidecar?** Follow this path:

1. 📖 Read the [Quick Start Guide](Quick-Start-Guide)
2. 🔧 Review [Configuration](Configuration) options
3. 💡 Check [Usage Examples](Backend-Mode)
4. ❓ Visit [FAQ](FAQ) for common questions

## 🤝 Community & Support

- **Issues**: Report bugs on [GitHub Issues](https://github.com/alexbic/zerotier-sidecar/issues)
- **Discussions**: Ask questions in [GitHub Discussions](https://github.com/alexbic/zerotier-sidecar/discussions)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/alexbic/zerotier-sidecar/blob/main/LICENSE) file for details.

---

**Ready to get started?** Head over to the [Quick Start Guide](Quick-Start-Guide) →
