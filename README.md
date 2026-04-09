# Kali Remote Access Lab

## Overview
This project documents the setup of a remote-access Kali Linux machine that can be securely reached from other devices using Tailscale, SSH, and remote desktop tools. The goal of this lab was to build a practical environment for remote administration, cybersecurity experimentation, and system management.

## Objectives
- Set up secure remote command-line access using SSH
- Configure remote desktop access for GUI-based administration
- Use Tailscale to connect to the machine over a private mesh network
- Make core services persistent across reboots
- Document troubleshooting steps and lessons learned

## Technologies Used
- Kali Linux
- Tailscale
- OpenSSH Server
- XRDP or another remote desktop solution
- Linux systemd services

## Features
- Remote SSH access over Tailscale
- Remote GUI access for desktop control
- Private remote connectivity without exposing services directly to the public internet
- Persistent startup configuration for remote services

## Lab Setup
This lab environment includes:
- 1 Kali Linux machine acting as the remote host
- 1 client device used to connect remotely
- Tailscale for encrypted remote networking
- SSH for terminal access
- Remote desktop software for GUI access

## Configuration Summary

### 1. SSH Setup
OpenSSH Server was installed and enabled to allow remote terminal access.

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable ssh
sudo systemctl start ssh
```

### 2. Tailscale Setup
Tailscale was used to connect the Kali machine to a private network, making remote access simpler and more secure than direct public exposure.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

### 3. Remote Desktop Setup
A remote desktop service was configured to allow GUI access to the Kali system from another machine.

Possible tools:
- XRDP
- VNC
- Other Linux-compatible remote desktop solutions

## Problems Encountered
During the setup process, several issues appeared:

- Tailscale was not running, which prevented remote connectivity
- SSH was unavailable until the service was started and enabled
- Remote desktop setup required additional troubleshooting for stable GUI access
- Sleep or power-saving settings could interfere with remote availability
- Network confusion between local IP addresses and Tailscale IP addresses

## Troubleshooting Notes

### Issue: Could not connect through SSH
**Cause:**  
Tailscale service was not running.

**Fix:**
```bash
sudo systemctl start tailscaled
sudo systemctl enable tailscaled
```

### Issue: SSH connection failed
**Cause:**  
SSH service was not started.

**Fix:**
```bash
sudo systemctl start ssh
sudo systemctl enable ssh
```

### Issue: Need to confirm SSH is listening
**Check:**
```bash
sudo ss -tulpn | grep :22
```

### Issue: Need to confirm Tailscale IP
**Check:**
```bash
tailscale ip -4
tailscale status
```

## Security Considerations
This setup was designed with some basic security practices in mind:

- Tailscale was used instead of exposing services directly to the public internet
- Private network access reduces unnecessary external exposure
- Core services are managed and monitored using systemd
- Remote administration was configured with controlled access in mind

## Learning Outcomes
This project helped strengthen understanding of:

- Linux service management
- Secure remote administration
- Private networking with Tailscale
- SSH configuration and troubleshooting
- Practical system hardening concepts
- Real-world debugging and documentation

## Future Improvements
- Add host-based firewall hardening with UFW
- Restrict SSH access even more tightly
- Use SSH key authentication only
- Disable password-based SSH login
- Document the remote desktop setup in more depth
- Add screenshots and a network diagram
- Expand the project into a full cybersecurity homelab

## Conclusion
This lab is a practical example of how to set up and manage remote access to a Linux system. It demonstrates useful skills in networking, Linux administration, troubleshooting, and secure remote connectivity.

## Author
Abhai Renjith
