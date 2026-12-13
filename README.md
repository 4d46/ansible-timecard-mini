# ansible-timecard-mini

Ansible playbook to configure a Raspberry Pi CM4 + [TimeBeat Mini HAT Essential](https://www.timebeat.app) as a stratum-1 NTP/PTP/NTS timeserver. Runs against a freshly-flashed Raspberry Pi OS Lite (64-bit, Bookworm), replacing the full TimeBeat desktop image with a lightweight, reproducible, config-as-code setup.

---

## Background

I have wanted to experiment with timing servers for a while, and recently found the time to build one for my home network. With a bunch of parts already to hand, the addition of a [TimeBeat Timecard Mini Essential](https://store.timebeat.app/products/open-timecard-mini-essential) board, designed for the Raspberry Pi CM form factor, was enough to put together a neat little stratum-1 server. After trying out their [example CM4 image](https://www.timebeat.app/downloads) and [guides](https://community.timebeat.app/timecard-mini-ecosystem-guides-1ah27h7i), I wanted something more lightweight, reproducible, and hackable.

This repo is the result: an Infrastructure as Code Ansible playbook that builds the server from a plain Raspberry Pi OS Lite image. Alongside the core setup it includes tooling for experimenting with GNSS data and timing protocols, and I used the project as an opportunity to explore several technologies, including using Claude Code and Gemini as AI pair-programmers throughout. I also designed and 3D printed cases to make the installation a bit neater. This is very much a starting point rather than a finished project, and I intend to continue exploring GNSS data, timing accuracy, and precision time protocols.

---

## Architecture

```mermaid
flowchart LR
    GNSS["u-blox MAX-F10S\nGNSS + PPS"]
    RTC["DS3231 RTC"]
    TB["TimeBeat"]
    CLK["System clock\nstratum 1"]
    NTP["NTP  udp/123"]
    PTP["PTP grandmaster\ndomain 0"]
    NTS["NTS / NTPsec\ntcp/4460"]

    GNSS -->|"UART /dev/ttyS0"| TB
    GNSS -->|"PPS via eth0 PHC"| TB
    RTC -->|"rough time on boot"| CLK
    TB -->|"nanosecond discipline"| CLK
    CLK --> NTP
    CLK --> PTP
    CLK -.->|"disabled"| NTS
```

- **TimeBeat** disciplines the system clock from GPS/PPS, serves NTP directly, and serves PTP (IEEE 1588) to the network
- **DS3231 RTC** sets a rough system time on boot via the kernel `i2c-rtc` driver, allowing the clock to be sane before GNSS lock
- **NTPsec** is installed and configured but currently disabled — TimeBeat's built-in NTP server is used instead. NTPsec (with NTS) is worth revisiting once timing accuracy has been investigated further.

---

## Hardware

| Component | Details |
| --- | --- |
| Compute module | Raspberry Pi CM4 |
| HAT | TimeBeat Open Timecard Mini HAT Essential (GNSS u-blox MAX-F10S (UART on `/dev/ttyS0`, also I2C bus 1 addr 0x42)) |
| Carrier board | Waveshare CM4-IO-BASE-A |
| Storage | NVMe SSD via PCIe |
| RTC | DS3231 connected to Standard 40-Pin GPIO Header |

> [!Note]
> Project was largely made of parts that I already had so slightly ecletic in nature. I also took some time to design and 3d print some cases for neater installation

### DS3231 RTC wiring

| DS3231 Pin | [Pi 40-pin header](https://pinout.xyz/) | BCM GPIO | Description |
| --- | --- | --- | --- |
| VCC | Pin 1 | — | 3.3V power |
| GND | Pin 6 | — | Ground |
| SDA | Pin 3 | GPIO 2 | I²C data |
| SCL | Pin 5 | GPIO 3 | I²C clock |

---

## Prerequisites

### Software (on your laptop/control machine)

- Python at the version in `.tool-versions` (e.g. via [asdf](https://asdf-vm.com/))
- [1Password CLI (`op`)](https://developer.1password.com/docs/cli/get-started/) — for secret injection
- `make`

Install Ansible, ansible-lint and the Ansible collections at their pinned versions:

```bash
make deps
```

#### Pinned dependencies

Everything is pinned to an exact version, so installs are reproducible and every update arrives as a reviewable PR:

| What | Where | How it's pinned | Updated by |
| --- | --- | --- | --- |
| Python | `.tool-versions` | exact version, used locally and in CI | by hand |
| Python packages | `requirements.in` → `requirements.txt` | exact versions **and SHA-256 hashes**, indirect dependencies included | Dependabot |
| Ansible collections | `requirements.yml` | exact versions (Galaxy has no hash pinning) | Renovate |
| TimeBeat | `group_vars/timeservers/vars.yml` | version + SHA-256 checksum of the `.deb` (TimeBeat publishes none, so it is computed on first download) | by hand |
| GitHub Actions | `.github/workflows/` | commit SHA | Dependabot |

#### Local tooling check

Merging a dependency PR changes the lock, not what's installed on your machine. Ansible runs locally and ships module code to the timeserver, so until `make deps` is run, `make check` and `make deploy` would use versions CI never tested. `scripts/check-deps` runs first and stops them if any of these differ:

- the running Python vs `.tool-versions`
- the interpreter `ansible` uses vs this one (so the packages checked are the ones it loads)
- each package in `requirements.txt` vs what's installed
- each collection in `requirements.yml` vs the copy Ansible will actually use (the first on its search path; the `ansible` package bundles older copies that win if yours is missing)

```
ERROR: local tooling doesn't match the lock:
  ansible-core: installed 2.20.9, locked 2.21.5

Run 'make deps' to install the locked versions.
```

The fix is `make deps`. To proceed anyway, for example when deliberately trying a newer version, set `SKIP_DEPS_CHECK=1` (`SKIP_DEPS_CHECK=1 make deploy`); it prints a warning so the run isn't mistaken for a normal one. The check needs no network access and takes under a second. The script and its tests are kept identical to the pi-rack repo's.

`requirements.txt` is generated by [pip-tools](https://pip-tools.readthedocs.io/) (`pip-compile --generate-hashes`): edit `requirements.in`, then run `make lock` (add `ARGS="--upgrade-package <name>"` to upgrade one package). `make deps` and CI install with `pip install --require-hashes`, so pip rejects any downloaded file whose hash doesn't match the lock. The lock is resolved for the Python in `.tool-versions`; after changing that, run `make lock` and `make deps`.

### 1Password vault setup

Create an item in 1Password with the following structure:

| Vault | Item | Field | Value |
| --- | --- | --- | --- |
| System Credentials | Timeserver | `password` | Admin user password (set during Pi Imager flash) |
| System Credentials | Timeserver | `ssh-public-key` | Your SSH public key (`cat ~/.ssh/id_ed25519.pub`) |
| System Credentials | Timeserver | `hostname-fqdn` | e.g. `timeserver.example.com` |
| System Credentials | Timeserver | `hostname-short` | e.g. `timeserver` |
| System Credentials | Timeserver | `gandi-livedns-token` | Gandi Personal Access Token (DNS scope, domain-restricted) |
| System Credentials | Timeserver | `license` | TimeBeat license file contents |
| System Credentials | Timeserver | `ntp-allowed-network` | Network address allowed to query NTP (e.g. `192.168.1.0`) |
| System Credentials | Timeserver | `ntp-allowed-netmask` | Netmask for NTP access control (e.g. `255.255.255.0`) |
| System Credentials | Timeserver | `timebeat-cli-password` | TimeBeat local CLI password (localhost only) |

The Gandi token should be scoped to **DNS permissions only** for the specific domain — see [Gandi PAT documentation](https://docs.gandi.net/en/domain_names/advanced_users/api.html).

### DNS prerequisite

The FQDN (e.g. `timeserver.example.com`) **must resolve** to the device's IP before the first deploy — the TLS role uses DNS-01 challenge to issue the Let's Encrypt certificate.

Add an A record via your DNS provider:

```config
timeserver    A    <device IP>
```

---

## Flashing the base image

Use **Raspberry Pi Imager** to flash **Raspberry Pi OS Lite (64-bit, Bookworm)** to the NVMe SSD.

In the Imager customisation settings (click the gear icon):

| Setting | Value |
| --- | --- |
| Hostname | `timeserver` (or your chosen short hostname) |
| Username | `admin` |
| Password | (the password you stored in 1Password) |
| Locale | GB / UTC |
| SSH | Enable — **Allow password authentication** |
| Wi-Fi | Leave blank (Ethernet only) |

---

## First run

```bash
cp inventory.yml.example inventory.yml  # set ansible_host to the device IP
make deploy-bootstrap                   # connects with password, deploys SSH key
```

Subsequent deploys use `make deploy` (SSH key auth). Always run `make check` first to review the diff before applying.

### Host keys
Every run sends secrets to the device, so Ansible checks its SSH host key against `~/.ssh/known_hosts` before connecting. `ansible.cfg` uses `StrictHostKeyChecking=accept-new`, which is *trust on first use*:

- **A host not yet in `known_hosts`** is added automatically on first contact.
- **A host whose key has changed** stops the run with `REMOTE HOST IDENTIFICATION HAS CHANGED`. That is either a reflashed device or a different machine answering at its address, and only you can tell which.

Trust on first use is only as good as that first contact, so check the key before the first run. On the device's console (not over the network):
```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```
and compare it with what the network sees, from the control machine:
```bash
ssh-keyscan -t ed25519 <device-address> | ssh-keygen -lf -
```

**After reflashing** the device has new host keys, so the run fails until the old entry is removed. Check the new key as above, then `ssh-keygen -R <device-address>`, using the address in `ansible_host`. If the key changed and you did *not* reflash, stop and find out why before removing anything.

---

### OS updates
Every deploy runs `apt dist-upgrade`, then `autoremove`. The autoremove clears old kernels and other leftover dependencies, which otherwise pile up with each kernel update. `make check` can't preview either step, because check mode doesn't refresh the package lists. An upgrade can leave a reboot pending (`/var/run/reboot-required`). To see what autoremove would take on the device: `sudo apt-get --dry-run autoremove`. Any package a role relies on is installed by name, so autoremove never takes it.

## Makefile targets

Run `make` (or `make help`) to list the targets with one-line descriptions and the options they accept. Plain `make` only prints the list; it never deploys.

| Target | Description |
| --- | --- |
| `make help` | List the targets (the default for plain `make`) |
| `make deploy` | Normal idempotent run (SSH key auth) |
| `make deploy-bootstrap` | First-run using password auth (`admin` user) |
| `make check` | Dry-run with diff — no changes made |
| `make deps` | Install the pinned Python packages (hash-checked) and Ansible collections |
| `make deps-check` | Check installed tooling matches the lock; runs before `check` and `deploy`, which stop on a mismatch (see [Local tooling check](#local-tooling-check)) |
| `make lock` | Regenerate `requirements.txt` from `requirements.in` |
| `make lint` | Run ansible-lint |
| `make test` | Run the gnsstool and helper-script tests |
| `make clean` | Remove generated vault.yml and fact cache |

---

## Services

**NTP** — TimeBeat serves NTP directly on `udp/123`. All variables are in `group_vars/timeservers/vars.yml`.

**NTS** — NTPsec is configured to serve NTS on `tcp/4460` but is currently disabled (`ntpsec_enabled: false`). When re-enabled, clients connect using the FQDN against the Let's Encrypt certificate:

```config
server timeserver.example.com nts iburst
```

**PTP** — TimeBeat serves PTPv2 multicast as grandmaster on domain 0. Clients on the same L2 segment receive Sync/Announce/Follow_Up messages every second.

**TLS** — Certificates are issued by Let's Encrypt via DNS-01 challenge using the Gandi LiveDNS API (no port 80 required). Auto-renewed by cron at 00:00 and 12:00 daily; renewal hook copies certs to NTPsec at `/etc/ntpsec/ssl/`.

---

## Firewall

| Port | Protocol | Service |
| --- | --- | --- |
| 22 | TCP | SSH |
| 123 | UDP | NTP |
| 319 | UDP | PTP event messages |
| 320 | UDP | PTP general messages |
| 4460 | TCP | NTS key exchange |

Default policy: deny inbound, allow outbound.

---

## Verification

After deployment, run these on the device to confirm everything is working:

```bash
# TimeBeat GPS/PPS lock — look for nanosecond offsets on pps lines
sudo journalctl -u timebeat --no-pager -n 50

# PTP multicast traffic on eth0
sudo tcpdump -i eth0 udp port 319 or port 320 -c 5 --immediate-mode

# GNSS position monitoring service
gnsstrack status

# I2C GNSS module (expect address 0x42 on bus 1)
sudo i2cdetect -y 1

# gnsstool build on the device (version and repository commit it was deployed from)
gnsstool version
```

---

## Manual GNSS Hardware Configuration (u-blox MAX-F10S)

Two receiver settings improve timing for a fixed antenna. Neither is applied by Ansible — set them by hand with `gnsstool` (installed by the `gnsstool` role). It talks to the chip over I2C, so TimeBeat keeps running on the UART throughout.

| Setting | Why |
| --- | --- |
| **Dynamic platform model → Stationary** | Tells the receiver the antenna doesn't move, so it stops solving for velocity and converges on a steadier position — which reduces timing noise. |
| **Minimum elevation mask → 15°** | Ignores satellites near the horizon. Their signals cross far more atmosphere (residual tropospheric delay) and pick up more ground/building reflections (multipath), both of which add timing error even when the signal is strong. |

```bash
# Check current values (and which satellites a mask would exclude)
gnsstool platform
gnsstool elevation

# Apply — one at a time, so the effect of each can be measured
gnsstool platform set stationary
gnsstool elevation set 15

# Revert
gnsstool platform set portable
gnsstool elevation set <value from baseline>
```

Changes are written to the chip's **RAM only** — they are lost on a chip reset or power cycle, so reapply with the commands above. See `/opt/gnsstool/README.md` on the device ([source](roles/gnsstool/files/README.md)) for the reasoning behind each setting and a step-by-step experiment workflow.

---

## Troubleshooting

**TimeBeat not starting** — run in the foreground to see errors directly:

```bash
sudo /usr/share/timebeat/bin/timebeat \
  -c /etc/timebeat/timebeat.yml \
  -path.home /usr/share/timebeat \
  -path.config /etc/timebeat \
  -path.data /var/lib/timebeat \
  -path.logs /var/log/timebeat \
  -e
```

**GNSS not locking** — allow 5–15 minutes for cold acquisition. Check `journalctl -u timebeat` for lock status.

**PPS not working** — verify eth0 supports hardware timestamping: `ethtool -T eth0`. TimeBeat uses NIC hardware timestamping for PPS, not GPIO.

**Certificate issuance failing** — confirm the DNS A record is live (`dig timeserver.example.com`), the Gandi token has DNS write permissions, and the domain matches what's in 1Password.

**SSH lockout** — connect a keyboard/monitor, log in at console. The `admin` user has sudo access. Check `/etc/ssh/sshd_config`.

**NetworkManager profile conflict** — if a "Wired connection 1" profile exists from Pi Imager, check with `nmcli con show` and delete the old profile if needed.

---

## Licence

MIT — see [LICENSE](LICENSE)
