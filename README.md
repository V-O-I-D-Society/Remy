# Remy

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.8+-green.svg)
![Status](https://img.shields.io/badge/status-educational-orange.svg)

Remy — a lightweight, Python-based remote access toolbox built for learning, legitimate remote administration, and security research in controlled environments.

## ⚠️ Important Legal and Ethical Notice

**Remy is intended only for ethical use**: systems you own, administer, or have explicit written permission to test. Do not deploy Remy against third‑party machines or networks without authorization. Misuse may be illegal and harmful.

## What is Remy?

Remy is a modular Python project that demonstrates basic remote-administration concepts in a safe, auditable way. It provides components for:

- **Secure authenticated connections** (learning-focused; not production-ready for sensitive environments)
- **File transfer** between authorized peers
- **Remote command execution** restricted to explicit admin commands for maintenance and automation
- **Telemetry and monitoring** for diagnostics in lab environments

Use Remy to learn how remote tools are structured, to prototype benign automation for systems you control, or as an educational resource for defensive teams to understand attacker tooling patterns.

## 🔧 Key Features (Safe-by-Design)

- **Modular architecture** — swap components (transport, auth, commands) for learning
- **File management** — upload/download files between authorized hosts
- **Command execution** — execute a whitelist of maintenance commands (e.g., list directory, get system info)
- **Session logging** — full audit trail of actions for transparency
- **Test-mode & sandboxing** — run in an isolated VM with simulated targets
- **Extensible CLI** — simple command-line interface for operators and safe automation

> **Note**: Remy intentionally does not include persistence, privilege escalation helpers, or stealth/evasion features.

## 🏗️ Architecture (High Level)

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client CLI    │    │   Server Core   │    │   Target Host   │
│                 │    │                 │    │                 │
│ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────────┐ │
│ │ Auth Module │ │◄──►│ │ Auth Handler│ │    │ │   Agent     │ │
│ └─────────────┘ │    │ └─────────────┘ │    │ └─────────────┘ │
│ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────────┐ │
│ │File Transfer│ │◄──►│ │ File Manager│ │◄──►│ │File Handler │ │
│ └─────────────┘ │    │ └─────────────┘ │    │ └─────────────┘ │
│ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────────┐ │
│ │ CMD Execute │ │◄──►│ │ CMD Router  │ │◄──►│ │ CMD Executor│ │
│ └─────────────┘ │    │ └─────────────┘ │    │ └─────────────┘ │
│ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────────┐ │
│ │   Logger    │ │◄──►│ │Session Log  │ │◄──►│ │ Telemetry   │ │
│ └─────────────┘ │    │ └─────────────┘ │    │ └─────────────┘ │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 📋 Prerequisites

- Python 3.8 or higher
- Network access between client and target systems
- Administrative permissions on target systems (for legitimate use cases)

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/V-O-I-D-Society/remy.git
cd remy

# Install dependencies
pip install -r requirements.txt

# Run in development mode
python -m remy --help
```

### Basic Usage

```bash
# Start the server component
python -m remy server --host 0.0.0.0 --port 8080

# Connect from client
python -m remy client --target 192.168.1.100:8080 --auth-token your_token

# Execute a safe command
remy> exec ls -la

# Transfer a file
remy> upload /local/path/file.txt /remote/path/file.txt

# Download a file
remy> download /remote/path/file.txt /local/path/file.txt
```

## 📖 Documentation

### Configuration

Create a `config.yaml` file to customize Remy's behavior:

```yaml
server:
  host: "0.0.0.0"
  port: 8080
  auth_required: true
  log_level: "INFO"

client:
  timeout: 30
  retry_attempts: 3
  
security:
  allowed_commands:
    - "ls"
    - "pwd"
    - "whoami"
    - "df -h"
  max_file_size: "100MB"
  session_timeout: 3600
```

### Command Whitelist

For safety, Remy only allows execution of pre-approved commands. Modify the whitelist in `config.yaml`:

```yaml
security:
  allowed_commands:
    - "ls"           # List directory contents
    - "pwd"          # Print working directory
    - "whoami"       # Show current user
    - "df -h"        # Show disk usage
    - "ps aux"       # Show running processes
    - "netstat -an"  # Show network connections
```

## 🔐 Security Considerations

- **Authentication**: All connections require valid authentication tokens
- **Command Restriction**: Only whitelisted commands can be executed
- **Audit Logging**: All actions are logged with timestamps and user info
- **Network Security**: Use VPN or secure networks for deployment
- **File Transfer Limits**: Maximum file sizes are enforced

## 🧪 Testing and Development

### Running Tests

```bash
# Run unit tests
python -m pytest tests/

# Run integration tests
python -m pytest tests/integration/

# Run with coverage
python -m pytest --cov=remy tests/
```

### Development Setup

```bash
# Install development dependencies
pip install -r requirements-dev.txt

# Run linting
flake8 remy/
black remy/

# Run type checking
mypy remy/

```

## 🤝 Contributing

We welcome contributions! Please read our [Contributing Guidelines](CONTRIBUTING.md) before submitting pull requests.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⚠️ Disclaimer

Remy is an educational tool designed for learning and legitimate system administration. The developers are not responsible for any misuse of this software. Users must ensure they have proper authorization before using Remy on any systems.

## 🆘 Support and Community

- **Issues**: Report bugs or request features on [GitHub Issues](https://github.com/V-O-I-D-Society/remy/issues)
- **Discussions**: Join the conversation in [GitHub Discussions](https://github.com/V-O-I-D-Society/remy/discussions)
- **Security**: Report security vulnerabilities to [security@void-society.org](mailto:security@void-society.org)

## 🔗 Related Projects

- [Other VOID Society Projects](https://github.com/V-O-I-D-Society)
- [Security Research Tools](https://github.com/V-O-I-D-Society)

---

**Remember**: Always use Remy ethically and legally. When in doubt, don't deploy it.