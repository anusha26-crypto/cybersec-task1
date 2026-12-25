# Fundamentals

## CIA Triad
- **Confidentiality:** only authorised people can read data (encryption).
- **Integrity:** data is not changed without permission (hashing).
- **Availability:** systems work when needed (backups, DDoS protection).

## Threats
| Threat | Meaning | Defence |
|---|---|---|
| Phishing | Fake messages that steal information | Training, MFA |
| Malware | Harmful software | Antivirus, patching |
| DDoS | Flooding a service from many sources | Rate limiting, CDN |
| SQL injection | Input changes a database query | Parameterised queries |
| Brute force | Guessing many passwords | Lockout, MFA |
| Ransomware | Encrypts files and demands payment | Offline backups |

## Attack vectors
- **Social engineering:** tricking people.
- **Wireless attacks:** fake hotspots, weak Wi-Fi security.
- **Insider threats:** misuse by someone with legitimate access.

## Networking
- **OSI:** 7 Application, 6 Presentation, 5 Session, 4 Transport, 3 Network, 2 Data Link, 1 Physical.
- **TCP/IP:** Application, Transport, Internet, Link. TCP is reliable; UDP is faster with no delivery guarantee.
- **DNS:** turns names into IP addresses (port 53).
- **HTTP/HTTPS:** web traffic (80/443); HTTPS adds TLS.
- **IP and subnetting:** `192.168.56.0/24` has 256 addresses, 254 usable. Private ranges: 10/8, 172.16/12, 192.168/16.
- **NAT:** lets private addresses share a public IP.

## Cryptography
- **Symmetric:** one shared key (AES).
- **Asymmetric:** public and private key pair (RSA).
- **Hashing:** one-way fingerprint. SHA-256 is preferred; MD5 is broken.
- **Certificates and TLS:** a trusted authority links a public key to a domain; TLS encrypts the connection.

### OpenSSL hands-on
```bash
echo "hello lab" > msg.txt
openssl enc -aes-256-cbc -pbkdf2 -salt -in msg.txt -out msg.enc
openssl enc -d -aes-256-cbc -pbkdf2 -in msg.enc -out msg.dec
diff msg.txt msg.dec && echo "match"
sha256sum msg.txt
```

## Tools
- **Wireshark:** captures and inspects packets.
- **Nmap:** finds hosts and open ports (`nmap -sV <target-ip>`).
- **Burp Suite:** proxy to inspect web requests.
- **Netcat:** reads and writes network connections (`nc -vz <target-ip> 80`).

Use these only on my own lab or with written permission.
