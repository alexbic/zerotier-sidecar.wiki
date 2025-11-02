# 🏠 ZeroTier Sidecar

**🌐 Language**: **English** | [Русский](Home.ru)


Welcome to the **ZeroTier Sidecar** documentation! This is a powerful Docker container that bridges ZeroTier networks with Docker containers, enabling secure remote access and flexible networking solutions.

## 🎯 What is ZeroTier Sidecar?

ZeroTier Sidecar is a Docker sidecar container that creates a secure bridge between ZeroTier virtual networks and your Docker containers. It enables you to access your containerized services remotely through ZeroTier's encrypted mesh network, or expose your services to the internet through ZeroTier.

## ✨ Key Features

### 🔄 Three Operation Modes
- **Backend Mode** - Access Docker containers from ZeroTier network
- **Gateway Mode** - Expose ZeroTier services to the internet
- **Hybrid Mode** - Both directions simultaneously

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
- **[Operation Modes](Modes)** - Backend, Gateway, and Hybrid mode examples

### Reference
- **[Environment Variables](Environment-Variables)** - All configuration options
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions

## 🚀 Quick Links

- **GitHub Repository**: [alexbic/zerotier-sidecar](https://github.com/alexbic/zerotier-sidecar)
- **Docker Hub**: [alexbic/zerotier-sidecar](https://hub.docker.com/r/alexbic/zerotier-sidecar)
- **GitHub Container Registry**: [ghcr.io/alexbic/zerotier-sidecar](https://github.com/alexbic/zerotier-sidecar/pkgs/container/zerotier-sidecar)

## 📦 Quick Install

### Current Version (v2.x - All Features)
```bash
# Pull the latest version (Gateway support with backward compatibility)
docker pull alexbic/zerotier-sidecar:latest
```

### Legacy Version (v1.x - Backend Only)
```bash
# For users who prefer the legacy backend-only version
docker pull alexbic/zerotier-sidecar:core
docker pull alexbic/zerotier-sidecar:v1.1.1
```

**Note**: Since the `main` and `gateway` branches have been unified, `:latest` now provides all features (v2.x). The legacy v1.x Core version is available via `:core` and `:v1.1.1` tags for backward compatibility.

## 🎓 Learning Path

**New to ZeroTier Sidecar?** Follow this path:

1. 📖 Read the [Quick Start Guide](Quick-Start-Guide)
2. 🔧 Review [Configuration](Configuration) options
3. 💡 Check [Operation Modes](Modes)
4. ❓ Visit [FAQ](FAQ) for common questions

## 🤝 Community & Support

- **Issues**: Report bugs on [GitHub Issues](https://github.com/alexbic/zerotier-sidecar/issues)
- **Discussions**: Ask questions in [GitHub Discussions](https://github.com/alexbic/zerotier-sidecar/discussions)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/alexbic/zerotier-sidecar/blob/main/LICENSE) file for details.

---

**Ready to get started?** Head over to the [Quick Start Guide](Quick-Start-Guide) →
