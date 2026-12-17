# Nmap — Basic Introduction

## What is Nmap?

Nmap (Network Mapper) is an open-source tool used to discover hosts and identify open ports on computer networks.

## Basic Commands

### 1. Check Nmap version
```bash
nmap --version
```

### 2. Scan your own machine
```bash
nmap 127.0.0.1
```

### 3. Detect services on your own machine
```bash
nmap -sV 127.0.0.1
```

## Key Learning Points

- Nmap helps identify open ports.
- Ports provide access points for network services.
- Service detection helps identify software running on open ports.
- Scanning should only be performed on systems you own or have permission to test.

## Practice Status

Commands documented. Practical testing will be performed in an authorised lab environment.

---

*Learning entry #03*
