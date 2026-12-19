# Nokia FastMile 5G ODU (AOD311NK) — Full-Speed Setup

Self-contained scripts for the **Airtel / Nokia FastMile 5G ODU (`AOD311NK`)** that fix the **~40 Mbps CPU speed cap**, disable the interfering **carrier EoGRE tunnel**, enable **Qualcomm IPA hardware download offload**, and provide **persistent untagged Ethernet DHCP across reboots**.

> **Upstream Credits & Core Engine:**
> All kernel modules (`aod_dbpump.ko`), IPA offload architecture (`offload.sh`), switch configuration, and EoGRE teardown logic come from **[DeX (`dexapro-on-lexapro/Nokia-Fastmile-IPA`)](https://github.com/dexapro-on-lexapro/Nokia-Fastmile-IPA)** (GPL-2.0).

---

## Script Versions in This Repository

> [!WARNING]
> **Version 2.1 (R7) Temporarily Withdrawn:** `nokiar1fullspeed_v2.1.sh` has been removed from this repository due to user reports of a boot-loop issue on some devices and will remain unpublished while under investigation. Please use **Version 2.0 (`nokiar1fullspeed_v2.sh`)** below.

| Version | File | Status | Summary |
| --- | --- | --- | --- |
| **v2.0** | **`nokiar1fullspeed_v2.sh`** | **Recommended** | Pure offload + dual-LAN (`1 2`) DHCP, duplicate-`MASQUERADE` fix (`nf_nat_core.c:614`), reduced-CPU switch polling, R7/boot fixes, zero `sshd`/account changes |
| **v1.0** | [`nokiar1fullspeed.sh`](nokiar1fullspeed.sh) | Legacy (kept) | Original `0cb3ee4` wrapper + sets `OperatorID=FWAG` via `ri_host` (`R1` defaults to port `1` only) |

---

## What's Fixed & Changed in Version 2.0 (`nokiar1fullspeed_v2.sh`)

1. **Duplicate `MASQUERADE` / Kernel `nf_nat_core.c:614` Fix:**
   - Avoids inserting a duplicate `-s 192.168.0.0/24 -o <wan> -j MASQUERADE` rule when the firmware's own `-o <wan> -j MASQUERADE --random` rule is already present (eliminates `nf_nat_core.c:614` kernel `WARNING` stack-trace floods in `dmesg`, while still adding the fallback rule at early boot before vendor NAT appears).
2. **Reduced CPU Spikes (`quiet-nosw` 120s Switch Polling):**
   - Running `/usr/sbin/switch reg r` takes ~`1.15s` of single-core CPU per call. `v2.0` polls switch registers (`1962`, `0x2e`, `0x4e`) once every **`120s`** (or immediately whenever `eth0` leaves `bridge0`) instead of 3 times every `20s` — dropping idle CPU spikes from `70%–100%` down to normal `~23%` avg.
3. **Persistent Untagged DHCP on Both LAN Ports (`1 2`) Across Reboots:**
   - Defaults `LAN_PORTS="1 2"` on **all** supported revisions (`R1`, `R3`, `R4`, `R7`) and enforces `"1 2"` unless `--lan-ports` is overridden, keeping both RJ45 LAN ports untagged and handing out DHCP after reboots.
4. **Zero `sshd` / Account / `OperatorID` Modifications:**
   - Removed all `--rescue-sshd`, `rescue_sshd()`, `:2227` `sshd`/`iptables` logic, and removed `ri_host set OperatorID FWAG`. Enable/manage SSH manually whenever you need it; `v2.0` touches only the network/offload/EoGRE stack.
5. **ODU NIC/Queue Tuning & R7/Boot Reliability Upgrades:**
   - Enables `ethtool -K eth0 rx on sg on gso on` (when `ethtool` is available) and keeps `/proc/sys/net/core/netdev_max_backlog >= 10000`.
   - Sets `umask 022` & `chmod 755 /systemrw/offload`, `BOOT_DELAY=65` on `R7` (`45` on `R1`/`R3`/`R4`), `8s`/`15s` `cfgcli` timeouts, a `90s` `eogre_config` readiness wait before incrementing `bootcount`, and preserves EoGRE off on transient `rc = 2`.
   - Preflight reads both Switch Port `1` and `2` (`Up`-only speed warnings) and checks `CellularMgr.0` for `LPM` (`CFUN=0`, read-only).

---

## Supported Firmware Revisions (`v2.0`)

| Revision | Kernel | Default Switch LAN Ports | Pump | Boot Hook |
| --- | --- | --- | --- | --- |
| `R1` | `5.4.265` | `1 2` | `on` | Stock `ipacm.service` |
| `R3` | `5.4.268` | `1 2` | `on` | Firmware AIC startup script |
| `R4` | `5.4.281` | `1 2` | `on` (optional `--no-pump`) | Firmware AIC startup script |
| `R7` | `5.4.289` | `1 2` | `off` (`--no-pump`) | `ipacm` or AIC |

---

## Prerequisites

1. **Root shell access on the ODU** (enable SSH yourself whenever needed).
2. **Gigabit Ethernet chain:** Ensure your PoE injector, Ethernet cables, and router/PC NIC all negotiate **1000M Full** (`100M` injectors/cables physically cap Ethernet below ~94 Mbps even with IPA offload active).
3. **Single untagged WAN interface on your downstream router (e.g., OpenWrt):** Connect your router WAN directly to untagged Ethernet (`eth1`) via DHCP and **disable/remove `eth1.1999`**. Running two IPs on the same client MAC prevents one IP from staying on IPA offload.

---

## Usage (Version 2.0)

Copy `nokiar1fullspeed_v2.sh` to `/tmp/` on the ODU (or pipe it over your own SSH session) and run:

```sh
curl -fsSL https://raw.githubusercontent.com/dexdigi-tech/Nokia-FastMile-AOD311NK-FullSpeed/main/nokiar1fullspeed_v2.sh -o /tmp/nokiar1fullspeed_v2.sh && sh /tmp/nokiar1fullspeed_v2.sh
```

Other options:

```sh
sh /tmp/nokiar1fullspeed_v2.sh --check            # Read-only preflight + switch/EoGRE diagnostic check
sh /tmp/nokiar1fullspeed_v2.sh --lan-ports "1 2"  # Override RTL8367C switch LAN ports (default: "1 2")
sh /tmp/nokiar1fullspeed_v2.sh --no-pump          # Disable doorbell pump (R4 and R7 only)
sh /tmp/nokiar1fullspeed_v2.sh --no-start         # Stage files + boot persistence without starting offload yet
sh /tmp/nokiar1fullspeed_v2.sh uninstall          # Revert offload, switch registers, and restore carrier EoGRE
```

> **First-run note:** When `X_ALU-COM_GRE.Tunnel.1.Enable` flips from `true` to `false`, the ODU's `cfgmgr` may restart services or reboot once. Boot persistence is installed *before* that step, so the unit comes back up with untagged DHCP on both LAN ports, EoGRE disabled, and IPA hardware offload active.

*(Legacy v1.0 [`nokiar1fullspeed.sh`](nokiar1fullspeed.sh) remains in the repository for anyone still using the original `0cb3ee4` + `OperatorID FWAG` setup.)*

---

## Verify It Worked

1. **Check status, EoGRE & offloaded clients:**
   ```sh
   sh /systemrw/offload/offload.sh status
   ```
   Look for:
   - `offload:  enabled, daemon active`
   - `EoGRE:    carrier profile=false   br_gre tap=absent` (or `down`)
   - `routing:  ok`
   - Your router/PC IP listed as `offloaded`

2. **Check Switch Port 1 & Port 2 speed + untagged config:**
   ```sh
   switch port dump
   ```
   Confirm connected ports show `Up 1000M Full` (not `100M`).

3. **Confirm packets bypass Linux CPU during a download:**
   Run a sustained IPv4 TCP download (`HTTP/1.1` or native Ookla Speedtest app) while checking packet counters before and after:
   ```sh
   switch esw_cnt | grep "TX Unicast Pkts"
   cat /sys/class/net/eth0/statistics/tx_packets
   iptables -v -n -L FORWARD | head -n 6
   ```
   During offloaded downloads, switch `TX Unicast Pkts` rises rapidly while Linux `eth0 tx_packets` and `iptables FORWARD` barely move.
   *(Note: Qualcomm `ep:2` filter rules route `UDP/443` QUIC traffic to the CPU, so disable QUIC in browser flags if testing browser speedtests. IPA hardware offload accelerates **download** and removes carrier GRE tunnel overhead on both download and upload.)*

---

## Credits & License

- **Core IPA Offload, `aod_dbpump.ko`, `offload.sh`, and EoGRE Fix:** [DeX (`dexapro-on-lexapro`)](https://github.com/dexapro-on-lexapro/Nokia-Fastmile-IPA) (licensed under **GPL-2.0**).
- **License:** [GNU General Public License v2.0](LICENSE) (`GPL-2.0`).
