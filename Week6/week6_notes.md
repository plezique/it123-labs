# Week 6 – Network Configuration and Management (Ubuntu Server)

## Part 1 – Checking Current Network Configuration

| Command | Explanation |
|---|---|
| `ip a` | Shows active network interfaces and their assigned IP addresses (e.g. `enp0s3` with `10.0.2.15/24`). |
| `ip route` | Displays the routing table, including the default gateway (`10.0.2.2`). |
| `cat /etc/resolv.conf` | Shows the DNS resolver settings (stub resolver at `127.0.0.53`). |

## Part 2 – Configuring a Static IP Address

| Command | Explanation |
|---|---|
| `sudo nano /etc/netplan/00-installer-config.yaml` | Opens the netplan config file for editing. |
| `sudo netplan apply` | Applies the new netplan YAML configuration. |
| `ip a` | Verifies the interface still has the expected address after applying static settings. |
| `ping -c 4 8.8.8.8` | Tests internet connectivity by IP (bypasses DNS). |
| `ping -c 4 google.com` | Tests connectivity and confirms DNS resolution works. |

**Static netplan example (`enp0s3`):**

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: no
      addresses:
        - 10.0.2.15/24
      routes:
        - to: default
          via: 10.0.2.2
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```

## Part 3 – Switching Back to DHCP

| Command | Explanation |
|---|---|
| `sudo nano /etc/netplan/00-installer-config.yaml` | Re-edit netplan and set `dhcp4: yes`. |
| `sudo netplan apply` | Applies the DHCP configuration. |
| `ip a` | Confirms the interface received an address dynamically again. |

**DHCP netplan example:**

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: yes
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```

## Part 4 – Troubleshooting with CLI Tools

| Command | Explanation |
|---|---|
| `ping -c 4 10.0.2.2` | Tests reachability of the default gateway. |
| `sudo apt install traceroute -y` | Installs the traceroute utility (if not already present). |
| `traceroute google.com` | Traces the hop-by-hop path toward google.com. |
| `nslookup google.com` | Tests DNS resolution and shows the resolved A/AAAA records. |
| `ss -tuln` | Lists listening TCP/UDP sockets (active network services). |

## Part 6 – Student Exercise (Ubuntu CLI Focus)

**Scenario:** Server A uses a fixed address; Server B uses DHCP. Both must reach each other and the internet.

| Task | Setting |
|---|---|
| Server A static IP | `192.168.1.150/24` |
| Gateway | `192.168.1.1` |
| DNS | `8.8.8.8` |
| Server B | DHCP enabled (`dhcp4: yes`) |

| Command | Explanation |
|---|---|
| `ping -c 4 10.0.2.2` | Verifies local gateway reachability after reconfiguration. |
| `ping -c 4 8.8.8.8` | Verifies internet reachability by IP. |
| `ping -c 4 google.com` | Verifies internet reachability via DNS. |

**Server A netplan (static):**

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: no
      addresses:
        - 192.168.1.150/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8]
```

## Issues Encountered & Fixes

- **YAML indentation errors in netplan** — invalid spacing prevented `netplan apply` from loading the config; fixed by aligning keys under `ethernets` / `enp0s3` correctly.
- **Unreachable placeholder gateway** — using a gateway outside the real VirtualBox NAT path (`192.168.1.1` on a `10.0.2.0/24` host) can break outbound connectivity even when YAML is valid.
- **Broken DHCP-provided DNS** — temporarily fixed by setting Google DNS (`8.8.8.8`, `8.8.4.4`) under `nameservers` in netplan.
- **Open vSwitch warning on `netplan apply`** — `WARNING: Cannot call Open vSwitch: ovsdb-server.service is not running` is harmless when OVS is not used.

## Screenshots

### Netplan config – before (DHCP) and after (static)

#### 1. Before – original DHCP netplan (`dhcp4: yes`)
![Netplan before - DHCP only](image17.png)

#### 2. After – static IP netplan (`10.0.2.15/24`, gateway `10.0.2.2`, Google DNS)
![Netplan after - static IP](image5.png)

#### 3. After – switched back to DHCP with custom nameservers
![Netplan DHCP with nameservers](image8.png)

#### 4. Student exercise – Server A static (`192.168.1.150/24`)
![Server A static netplan](image16.png)

### Current network state (before static change)

#### 5. `ip a` – active interfaces
![ip a showing enp0s3 10.0.2.15](image2.png)

#### 6. `ip route` and `/etc/resolv.conf`
![ip route and resolv.conf](image3.png)

#### 7. Opening netplan in nano
![sudo nano netplan config](image4.png)

#### 8. Applying static config (`sudo netplan apply`)
![sudo netplan apply static](image6.png)

### Ping and traceroute results

#### 9. Ping after static config – `8.8.8.8` and `google.com`
![ping 8.8.8.8 and google.com](image7.png)

#### 10. Ping gateway – `ping -c 4 10.0.2.2`
![ping gateway 10.0.2.2](image11.png)

#### 11. Install traceroute + `traceroute google.com` (start)
![traceroute google.com start](image12.png)

#### 12. Traceroute continued (hops timing out)
![traceroute hops timeout](image13.png)

#### 13. Student exercise – ping gateway and `8.8.8.8`
![ping gateway and 8.8.8.8](image18.png)

#### 14. Student exercise – `ping -c 4 google.com`
![ping google.com](image19.png)

### DNS resolution test (nslookup)

#### 15. `nslookup google.com`
![nslookup google.com](image14.png)

### Additional verification

#### 16. Apply DHCP config (`sudo netplan apply`)
![sudo netplan apply DHCP](image9.png)

#### 17. `ip a` after returning to DHCP
![ip a after DHCP](image10.png)

#### 18. `ss -tuln` – listening sockets
![ss -tuln listening sockets](image15.png)
