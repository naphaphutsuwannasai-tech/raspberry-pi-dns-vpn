# Raspberry Pi DNS & VPN Server

A Raspberry Pi-based network infrastructure project that provides secure remote access using WireGuard VPN and internal domain name resolution with BIND9 DNS Server.

## Overview

This project implements a secure network infrastructure on a Raspberry Pi running Debian GNU/Linux. It combines BIND9 as an internal DNS server and WireGuard as a VPN server to provide secure remote access to local network resources.

The project demonstrates Linux server administration, DNS configuration, VPN deployment, secure authentication, IP forwarding, routing, deployment validation, and network troubleshooting.

## Project Objectives

- Deploy an internal DNS server using BIND9.
- Implement secure remote access using WireGuard VPN.
- Configure DNS forwarding and caching.
- Enable encrypted communication between remote clients and the local network.
- Practice Linux server administration and network troubleshooting.

## Features

### Internal DNS Server

- Internal domain name resolution using BIND9
- DNS forwarding to upstream DNS servers
- DNS caching for improved query performance
- Automatic service startup with systemd

### Secure Remote Access

- WireGuard VPN implementation
- Public/private key authentication
- Secure peer-to-peer encrypted communication
- Internal subnet routing
- IP forwarding configuration

### Monitoring and Troubleshooting

- DNS validation using `nslookup`
- DNS testing using `dig`
- Configuration validation using `named-checkconf`
- Zone validation using `named-checkzone`
- Network connectivity testing using `ping`
- Public IP verification using `curl`
- WireGuard tunnel monitoring
- Service management using `systemctl`

## Technology Stack

### Hardware

- Raspberry Pi 

### Operating System

- Debian GNU/Linux

### Networking Services

- BIND9 DNS Server
- WireGuard VPN

### Networking Tools

- systemctl
- nslookup
- dig
- ping
- curl
- named-checkconf
- named-checkzone

## Network Architecture

```mermaid
graph TD

Internet((Internet)) --- Router[Router]

subgraph RaspberryPi["Raspberry Pi VPN & DNS Server"]
    BIND[BIND9 DNS Server]
    WG[WireGuard VPN]
end

Router --- RaspberryPi
Router --- LAN[Internal Network]

LAN --- PC[Desktop PC]
LAN --- Mobile[Mobile Device]

RemoteClient[Remote Client] -. Encrypted VPN Tunnel .-> WG
```

## Repository Structure

```text
raspberry-pi-dns-vpn/
│
├── README.md
│
├── bind9/
│   ├── named.conf.options
│   ├── named.conf.local
│   └── db.home
│
├── wireguard/
│   └── wg0.conf
│
├── images/
│   ├── bind9-status.png
│   ├── dns-test.png
│   └── wireguard-vpn.png
│
├── docs/
│   ├── Installation-Guide.pdf
│   └── Network-Configuration.pdf
```

## Deployment and Testing

### BIND9 Service

The BIND9 DNS server was deployed successfully and verified using `systemctl`.

```bash
sudo systemctl status named
```

![BIND9 Status](images/bind9-status.png)

### DNS Resolution

DNS resolution was validated using `nslookup` and `dig`. DNS forwarding and network connectivity were verified successfully.

![DNS Test](images/dns-test.png)

### WireGuard VPN

A Windows client successfully established an encrypted WireGuard VPN tunnel with the Raspberry Pi server. Secure communication was verified through WireGuard handshakes and ICMP connectivity tests.

![WireGuard VPN](images/wireguard-vpn.png)

## Installation

### Install Required Packages

```bash
sudo apt update
sudo apt install bind9 bind9utils bind9-doc wireguard
```

### Configure BIND9

Edit the following configuration files.

```text
/etc/bind/named.conf.options
/etc/bind/named.conf.local
/etc/bind/db.home
```

Validate the configuration.

```bash
sudo named-checkconf
sudo named-checkzone lab.home /etc/bind/db.home
```

Restart the DNS service.

```bash
sudo systemctl restart named
sudo systemctl enable named
```

### Configure WireGuard

Generate a key pair.

```bash
wg genkey | tee privatekey | wg pubkey > publickey
```

Edit the configuration file.

```text
/etc/wireguard/wg0.conf
```

Enable IP forwarding.

```text
net.ipv4.ip_forward=1
```

Start the VPN service.

```bash
sudo systemctl start wg-quick@wg0
sudo systemctl enable wg-quick@wg0
```

## My Contributions

- Designed and deployed a BIND9 DNS server on Raspberry Pi running Debian GNU/Linux.
- Configured DNS forwarding, caching, and internal domain name resolution.
- Implemented a WireGuard VPN server for secure remote access.
- Configured peer authentication, IP forwarding, and VPN routing.
- Validated DNS and VPN functionality using Linux networking tools.
- Performed deployment testing, troubleshooting, and service verification.

## Key Highlights

- Raspberry Pi Infrastructure
- Linux Server Administration
- BIND9 DNS Server
- WireGuard VPN
- Secure Remote Access
- DNS Forwarding and Caching
- Internal Domain Name Resolution
- Network Configuration
- Network Troubleshooting

## Future Improvements

- DNS-over-HTTPS (DoH)
- Pi-hole integration
- IPv6 support
- Dynamic DNS
- VPN client management dashboard
- Automated firewall configuration

## License

This project is intended for educational and portfolio purposes.
