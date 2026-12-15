# Proxmox-Host `pve`

← [README](README.md)

- Hostname-Schema: `name.home.arpa` (kein `.local`!)
- Login Web-UI: `https://<proxmox-ip>:8006`, User `root`, Realm **Linux PAM**
- Repos: Enterprise deaktiviert, **No-Subscription** aktiviert
- Pakete: `intel-microcode`, `smartmontools`
- HA-Dienste deaktiviert (weniger SSD-Writes):
  `systemctl disable --now pve-ha-lrm pve-ha-crm`

## Storage

| Pool | Disks | Zweck |
|---|---|---|
| `rpool` | ZFS mirror, beide Kingston-SSDs | System + `local-zfs` (Container/VMs), ~103 GB frei |
| `tank` | ZFS single disk, 1 TB HDD | Daten, ~899 GB frei |

Datasets auf `tank` (`atime=off`, lz4):
- `tank/backups` → als Proxmox-Storage **`backup`** (Directory, nur VZDump)
- `tank/media` → für Jellyfin
- `tank/data` → für Samba-Share

Einstellungen:
- `zpool set autotrim=on rpool`
- ZFS-ARC-Limit: **4 GB** seit RAM-Upgrade (`/etc/modprobe.d/zfs.conf`, dann `update-initramfs -u -k all`)
- Beide SSDs bootfähig (`proxmox-boot-tool status` → 2 ESPs)
- Monatlicher Scrub läuft automatisch

## Nützliche Befehle
```bash
zpool status
zfs list
smartctl -a /dev/sdX
proxmox-boot-tool status
```

## Backups

- Job: Datacenter → Backup → Storage `backup`, täglich 03:00, alle Gäste, Modus Snapshot, keep 7 daily / 4 weekly
- Liegt auf `tank/backups` (HDD) – schützt vor kaputter SSD/Fehlbedienung, **nicht** vor Diebstahl/Brand → TODO: extern sichern

## Container

| CT | Name | Zweck | IP | Ressourcen |
|---|---|---|---|---|
| 100 | `vpn-gw` | WireGuard-Gateway | `192.168.178.7` | 1 Core, 256 MB, 2 GB |
| 101 | `adguard` | DNS-Werbeblocker | `192.168.178.8` | 1 Core, 512 MB, 4 GB, Start order 1 |
| 102 | `samba` | Netzlaufwerk *(geplant)* | `192.168.178.9` | 1 Core, 512 MB, 4 GB |

Alle: Debian 13 (`debian-13-standard`), unprivileged, Nesting, Start at boot, Disk auf `local-zfs`.
