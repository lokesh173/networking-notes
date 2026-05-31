# 🌐 Networking Basics for DevOps

My personal study notes on networking concepts required for a DevOps / IT Admin role.

---

## 📌 OSI Model (7 Layers)

| Layer | Name | Example |
|-------|------|---------|
| 7 | Application | HTTP, FTP, DNS |
| 6 | Presentation | SSL, Encryption |
| 5 | Session | Login sessions |
| 4 | Transport | TCP, UDP |
| 3 | Network | IP, Routing |
| 2 | Data Link | MAC Address |
| 1 | Physical | Cables, Wi-Fi |

---

## 📌 TCP/IP Basics

- **IP Address** – Unique address of a device on a network (e.g. 192.168.1.10)
- **Subnet Mask** – Defines which part is network vs host (e.g. 255.255.255.0)
- **Gateway** – The router that connects your network to the internet
- **DNS** – Translates domain names to IP addresses (e.g. google.com → 142.250.x.x)
- **DHCP** – Automatically assigns IP addresses to devices

---

## 📌 Common Ports to Know

| Port | Protocol | Use |
|------|----------|-----|
| 22 | SSH | Secure remote login |
| 80 | HTTP | Web traffic |
| 443 | HTTPS | Secure web traffic |
| 21 | FTP | File transfer |
| 3306 | MySQL | Database |
| 8080 | HTTP Alt | Dev/test servers |

---

## 📌 SSH Basics

```bash
# Connect to a remote server
ssh username@ip-address

# Example
ssh lokesh@192.168.1.100

# Connect with key file
ssh -i mykey.pem ubuntu@ec2-ip
```

---

## 📌 Useful Network Commands (Linux)

```bash
ping google.com          # Test connectivity
ifconfig                 # Show network interfaces
ip addr                  # Show IP addresses
netstat -tuln            # Show open ports
nslookup google.com      # DNS lookup
traceroute google.com    # Trace network path
curl http://example.com  # Test HTTP request
```

---

## 📌 Firewall Basics (UFW on Ubuntu)

```bash
sudo ufw status           # Check firewall status
sudo ufw enable           # Enable firewall
sudo ufw allow 22         # Allow SSH
sudo ufw allow 80         # Allow HTTP
sudo ufw deny 3306        # Block MySQL from outside
```

---

*Notes by Lokesh Reddy | DevOps Learning Journey*
