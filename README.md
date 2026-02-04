# C2 Server Toolkit

Command & Control (C2) infrastructure setup using Docker with Cloudflare Tunnel for secure remote access.

## SECURITY & LEGAL WARNINGS

**AUTHORIZED USE ONLY:**
- **Authorized penetration testing** with written permission
- **Red team exercises** in controlled environments
- **CTF (Capture The Flag)** competitions
- **Security research** and education
- **Defensive security** (blue team) testing

**STRICTLY PROHIBITED:**
- **Unauthorized system access**
- **Malicious activities**
- **Attacks on production systems without permission**
- **Any illegal use**

**LEGAL RESPONSIBILITY:**
- User assumes all legal responsibility
- Ensure written authorization before deployment
- Follow laws and regulations in your jurisdiction
- Respect ethical hacking guidelines

## Components

### ubuntu-reverse
- Custom Ubuntu container (`ubuntutools_flat:v1`)
- Reverse shell endpoint
- Isolated internal network

### cloudflared
- Cloudflare Tunnel for secure external access
- No port forwarding required
- Encrypted connection

## Prerequisites

- Docker & Docker Compose
- Cloudflare account with tunnel configured
- Custom Ubuntu image: `ubuntutools_flat:v1`

## Setup

1. **Build custom Ubuntu image:**
```bash
# Build your custom tools image first
docker build -t ubuntutools_flat:v1 .
```

2. **Configure environment:**
```bash
cp .env.example .env
# Edit .env and add your Cloudflare tunnel token
```

3. **Start services:**
```bash
docker-compose up -d
```

## Configuration

### Cloudflare Tunnel

1. Create tunnel: https://dash.cloudflare.com/
2. Get tunnel token
3. Add to `.env`:
```
TUNNEL_TOKEN=your_actual_token
```

### Network Isolation

Services run on isolated `internal` bridge network for security.

## Usage

### Access Ubuntu Container

```bash
docker exec -it ubuntu-reverse bash
```

### Monitor Logs

```bash
docker-compose logs -f
```

### Stop Services

```bash
docker-compose down
```

## Security Best Practices

1. **Never commit** `.env` with real tunnel tokens
2. **Rotate tokens** regularly
3. **Monitor access** logs
4. **Use strong authentication** if exposing services
5. **Limit network exposure** to necessary services only
6. **Document all authorized testing** activities

## Ethical Guidelines

This toolkit is designed for:
- Learning C2 infrastructure concepts
- Red team training in controlled environments
- Understanding attacker techniques for defense
- Authorized security testing ONLY

**Always:**
- Get written authorization before deployment
- Follow responsible disclosure
- Respect scope of engagement
- Document all activities
- Comply with laws and ethics

## Network Architecture
 **Authorized penetration testing** with written permission
-  **Red team exercises** in controlled environments
-  **CTF (Capture The Flag)** competitions
-  **Security research** and education
-  *
```
Internet
    v
Cloudflare Tunnel (encrypted)
    v
cloudflared container
    v
internal bridge network
    v
ubuntu-reverse container
```

## Troubleshooting

**"Image not found: ubuntutools_flat:v1":**
- Build your custom image first
- Or change to a standard Ubuntu image in docker-compose.yml

**Tunnel not connecting:**
- Verify tunnel token is valid
- Check Cloudflare dashboard for tunnel status
- Ensure docker has internet access

**Container exits immediately:**
- Check logs: `docker-compose logs ubuntu`
- Verify command keeps container running

## Disclaimer

This tool is provided for **educational and authorized security testing purposes only**. Misuse for illegal activities is strictly prohibited. The author assumes no liability for misuse or damage caused by this tool.

**Use responsibly and ethically.**
