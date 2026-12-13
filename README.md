# Nokia FastMile 5G ODU (AOD311NK) — One-Command Full-Speed Setup

A self-contained, single-script setup (`nokiar1fullspeed.sh`) for the **Airtel / Nokia FastMile 5G ODU (`AOD311NK`)** that fixes the **~40 Mbps CPU bottleneck**, enables **untagged Ethernet DHCP** (no VLAN `1999` required on your router/PC), disables the interfering **carrier EoGRE tunnel** so **Qualcomm IPA hardware download offload** actually engages, and provisions **persistent key-only SSH (`:2227`)** across reboots.

> **Upstream Credits & Core Engine:**
> All kernel modules (`aod_dbpump.ko`), IPA offload daemon (`offload.sh`), switch configuration, and EoGRE teardown logic come directly from **[DeX (`dexapro-on-lexapro/Nokia-Fastmile-IPA`)](https://github.com/dexapro-on-lexapro/Nokia-Fastmile-IPA)** (commit `0cb3ee4`, licensed under **GPL-2.0**).
> This repository packages that verified installer into a single offline-ready wrapper with pre/post link & RF checks and automatic `/configs/ssh/authorized_keys` persistence.

---

## Why Speed Was Capped at ~40 Mbps

1. **Un-offloaded traffic hits a single-core ARMv7 CPU (`SDXLEMUR`):** Stock firmware bridges `eth0` onto `br_gre` (`gretap2`) and expects VLAN `1999`. Even with NAT/forwarding added manually, Airtel's active EoGRE profile (`X_ALU-COM_GRE.Tunnel.1.Enable=true`) prevents IPA hardware from forwarding downlink traffic directly to `eth0`'s TX ring, forcing packets through Linux `iptables FORWARD` (~35–40 Mbps max).
2. **Volatile `/home/root/.ssh`:** Manually creating `/home/root/.ssh/authorized_keys` is lost on every reboot, forcing repeated manual `sshd` setup.

`nokiar1fullspeed.sh` fixes both in one run:
- Pre-checks switch port link speed (warns if stuck at `100M` instead of `1000M Full`).
- Persists existing/supplied SSH public keys to `/configs/ssh/authorized_keys` on flash and enables `aod-offload`'s persistent key-only SSH daemon on port `2227`.
- Runs the embedded `Nokia-Fastmile-IPA` (`0cb3ee4`) preflight and installer:
  - Disables `InternetGatewayDevice.X_ALU-COM_GRE.Tunnel.1.Enable` (`false`) and brings down `gretap2` (automatically restored on `offload.sh off` or `uninstall`).
  - Configures RTL8367C switch registers for untagged LAN access and isolates `eth0` in `bridge0` alongside `eth0.1999`.
  - Loads `aod_dbpump.ko` (where required) and runs the self-healing `aod-offload` daemon at boot.

---

## Supported Firmware Revisions

Inherited from `Nokia-Fastmile-IPA` (`0cb3ee4`):

| Revision | Kernel | Default Switch LAN Ports | Pump | Boot Hook |
| --- | --- | --- | --- | --- |
| `R1` | `5.4.265` | `1` | `on` | Stock `ipacm.service` |
| `R3` | `5.4.268` | `1 2` | `on` | Firmware AIC startup script |
| `R4` | `5.4.281` | `1 2` | `on` (optional `--no-pump`) | Firmware AIC startup script |
| `R7` | `5.4.289` | `1 2` | `off` (`--no-pump`) | `ipacm` or AIC |

---

## Prerequisites

1. **Key-based root SSH access (no password login):**
   - **Important:** SSH password authentication is disabled on this ODU (`PasswordAuthentication no`) — **SSH only works using an SSH key pair** (both on the initial `2226` daemon and on persistent rescue SSH `:2227`). Logging in with a password will be rejected.
   - If you don't already have an SSH key on your PC/WSL, generate one first:
     ```sh
     ssh-keygen -t ed25519 -f ~/.ssh/nokia_odu
     ```
   - Ensure your `.pub` key is authorized on the ODU before connecting (on port `2226`, connect with `ssh -p 2226 -i ~/.ssh/<your_key> root@192.168.0.1`).
2. **Gigabit Ethernet chain:** Make sure your PoE injector, Ethernet cables, and router WAN port all support **1000M Full** (many passive 4-wire 100M PoE injectors cap Ethernet at ~94 Mbps).
3. **Single untagged WAN interface on your router (e.g., OpenWrt):** Once installed, connect your router WAN directly to `eth1` (untagged DHCP) and **disable/remove `eth1.1999`**. Keeping both `eth1` and `eth1.1999` active with the same MAC causes IPACM to leave one IP on the CPU path.

---

## Step-by-Step Usage

Download `nokiar1fullspeed.sh` on your PC/WSL (or run Option C directly on the ODU if it already has internet access):

```sh
curl -fsSLO https://raw.githubusercontent.com/dexdigi-tech/Nokia-FastMile-AOD311NK-FullSpeed/main/nokiar1fullspeed.sh
```

### Option A: Run Directly Over SSH From Your PC / WSL (Recommended)

```sh
ssh -p 2226 -i ~/.ssh/<your_key> root@192.168.0.1 'sh -s' < nokiar1fullspeed.sh
```

To also add a specific SSH public key for persistent port `2227` access (recommended if `/home/root/.ssh/authorized_keys` isn't already populated):

```sh
PUBKEY=$(cat ~/.ssh/<your_key>.pub)
ssh -p 2226 -i ~/.ssh/<your_key> root@192.168.0.1 "sh -s -- --ssh-key '$PUBKEY'" < nokiar1fullspeed.sh
```

### Option B: Copy to `/tmp/` and Run Inside the ODU Shell

```sh
scp -P 2226 -i ~/.ssh/<your_key> nokiar1fullspeed.sh root@192.168.0.1:/tmp/
ssh -p 2226 -i ~/.ssh/<your_key> root@192.168.0.1
sh /tmp/nokiar1fullspeed.sh
```

### Option C: One-Line Run Directly on the ODU (If ODU Already Has Internet)

```sh
curl -fsSL https://raw.githubusercontent.com/dexdigi-tech/Nokia-FastMile-AOD311NK-FullSpeed/main/nokiar1fullspeed.sh -o /tmp/nokiar1fullspeed.sh && sh /tmp/nokiar1fullspeed.sh
```

### Other Options

```sh
sh /tmp/nokiar1fullspeed.sh --check            # Read-only preflight + switch/EoGRE/SSH check
sh /tmp/nokiar1fullspeed.sh --no-rescue-sshd   # Skip persistent SSH on port 2227
sh /tmp/nokiar1fullspeed.sh --lan-ports "1 2"  # Override switch LAN ports
sh /tmp/nokiar1fullspeed.sh uninstall          # Revert offload and restore carrier EoGRE
```

> **First-run note:** When `X_ALU-COM_GRE.Tunnel.1.Enable` flips from `true` to `false`, the ODU's `cfgmgr` may restart services or reboot once and drop your current SSH session. Boot persistence is installed *before* that step, so the unit will come back online with untagged DHCP, EoGRE disabled, IPA offload active, and key-only persistent SSH on port `2227` (if an authorized key was present).

---

## Verify It Worked

1. **Check status & EoGRE (connect using your SSH private key):**
   ```sh
   ssh -p 2227 -i ~/.ssh/<your_key> root@192.168.0.1
   sh /systemrw/offload/offload.sh status
   ```
   Look for:
   - `offload:  enabled, daemon active`
   - `EoGRE:    carrier profile=false   br_gre tap=absent` (or `down`)
   - Your router/PC IP listed as `offloaded`

2. **Check Switch Port 1 speed:**
   ```sh
   switch port dump
   ```
   Confirm Port `1` shows `Up 1000M Full` (not `100M`).

3. **Confirm packets bypass Linux CPU during a download:**
   Run a sustained TCP download (`HTTP/1.1` or native Ookla Speedtest app) while checking packet counters before and after:
   ```sh
   switch esw_cnt | grep "TX Unicast Pkts"
   cat /sys/class/net/eth0/statistics/tx_packets
   iptables -v -n -L FORWARD | head -n 6
   ```
   During offloaded downloads, `Port 1 TX Unicast Pkts` rises by tens of thousands of packets while Linux `eth0 tx_packets` and `iptables FORWARD` barely move (`< 1%`).
   *(Note: Qualcomm `ep:2` filter rules route `UDP/443` QUIC traffic to the CPU, so disable QUIC in browser flags if testing browser speedtests.)*

---

## Credits & License

- **Core IPA Offload, `aod_dbpump.ko`, `offload.sh`, and EoGRE Fix:** [DeX (`dexapro-on-lexapro`)](https://github.com/dexapro-on-lexapro/Nokia-Fastmile-IPA) — commit `0cb3ee4` (*Support R7 IPA offload and disable EoGRE before activation*).
- **License:** [GNU General Public License v2.0](LICENSE) (`GPL-2.0`).
