<a id="begin"></a>
# Simple iptables Firewall

A simple and beginner-friendly firewall script using **iptables**.  
This script blocks all traffic by default and allows only essential outbound connections.

It save the rules at the `fw.rules` file. Then you should create and enable a .service (persistence_firewall.service) for initialize in the boot by root.
For this, look the [Persistence file Section](#usage)

It was created for learning purposes and to help people who have difficulties configuring a basic Linux firewall.



---


## 🔐 Features

- Default **DROP** policy (INPUT, OUTPUT, FORWARD)
- Stateful firewall using **conntrack**
- Allows essential outbound traffic:
  - SSH (22/TCP)
  - HTTP (80/TCP)
  - HTTPS (443/TCP)
  - DNS (53/TCP & UDP)
  - QUIC / HTTP3 (443/UDP)
- SSH inbound access **optional**
- Loopback traffic allowed
- Simple and readable configuration


---


## ⚙️ Requirements

- Linux
- `iptables` installed
- Root privileges

---

<a id="usage"></a>
## 🚀 Usage

1. Clone the repository:
   ```bash
    git clone https://github.com/d4vidlinux/linux-firewall.git
    cd linux-firewall
    ```
2. Give execute permission:
    ```bash
    chmod +x fw_iptables.sh
    ```

3. Run as root:
    ```bash
    sudo ./fw_iptables.sh
    ```

4. Persistence file:
    ```bash
    cp persistence_firewall.service /etc/systemd/system
    sudo cp fw_iptables.sh /root
    sudo systemctl daemon-reload
    sudo systemctl enable persistence_firewall.service
    ```

Reboot the system to apply configuration.

---


## ⚠️ Warning

If you are connected via SSH, running this script may disconnect you

This firewall does not handle IPv6

This script is intended for learning and basic setups, not enterprise environments.


---


## 💾 Saving Rules

The script saves the rules to a file named `fw.rules`.

