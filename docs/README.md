# proximoxi – Heimserver (Proxmox)

Heimserver auf einem geschenkten MSI-PC (Z170A, i5-6600K) mit Proxmox VE.
Erreichbar zu Hause im FRITZ!Box-Netz `192.168.178.0/24`, von unterwegs über den
WireGuard-Hub `mander` als `10.77.178.0/24` (NETMAP).

## Überblick

| System | Was | IP (zu Hause / unterwegs) | Doku |
|---|---|---|---|
| Hardware & BIOS | MSI Z170A, i5-6600K, 2× SSD, 1 TB HDD | – | [hardware.md](hardware.md) |
| Proxmox-Host `pve` | Proxmox VE, ZFS, Backups | `192.168.178.2` / `10.77.178.2` | [proxmox.md](proxmox.md) |
| CT 100 `vpn-gw` | WireGuard-Gateway zum Hub, NAT/NETMAP, Firewall | `192.168.178.7` / `10.77.178.7` (Tunnel `10.77.0.40`) | [netzwerk-vpn.md](netzwerk-vpn.md) |
| CT 101 `adguard` | AdGuard Home (DNS-Werbeblocker) | `192.168.178.8` / `10.77.178.8` | [adguard.md](adguard.md) |
| CT 102 `samba` | Netzlaufwerk auf `tank/data` *(geplant)* | `192.168.178.9` / `10.77.178.9` | [samba.md](samba.md) |
| Automatisierung | Ideen: Ansible für den ganzen Server | – | [automatisierung.md](automatisierung.md) |
| Ansible-Kurs | Lektionen + Aufgaben am Projekt | – | [ansible-kurs.md](ansible-kurs.md) |

## Was bisher gemacht wurde

1. **Hardware geprüft** – RX 580 bleibt draußen (iGPU reicht).
2. **BIOS-Update** von E7984IMS.100 (2015) auf die neueste Version per M-FLASH.
3. **RAM** – XMP 3733 lief nicht stabil → Takt manuell gesenkt.
4. **Proxmox** mit **ZFS RAID1** über beide SSDs installiert.
5. **HDD als ZFS-Pool `tank`** mit Datasets für Backups, Daten, Medien.
6. **`vpn-gw`** (LXC) – Tunnel zum Hub `mander`, NAT ins Heimnetz.
7. **Hub (Ansible) um `networks:` erweitert** + **NETMAP** → Heimnetz von unterwegs als `10.77.178.x`.
8. **Backup-Job** täglich 03:00 nach `backup`.
9. **AdGuard Home** installiert, getestet und in der FRITZ!Box eingebunden (IPv4 + IPv6).
10. **`pixi run vpn-keys-renew`** im Hub-Repo gebaut (Keys gezielt erneuern).

## Offene Punkte / TODO

- [x] **Zugriff wiederherstellen**: nach `vpn-keys-renew` hat vpn-gw noch die alten Keys → zu Hause über die Proxmox-Konsole (CT 100) neue `PrivateKey`/`PresharedKey` eintragen ([netzwerk-vpn.md](netzwerk-vpn.md#keys-erneuern-pixi-run-vpn-keys-renew))
- [ ] **Firewall auf `vpn-gw`** ([netzwerk-vpn.md](netzwerk-vpn.md#firewall-auf-vpn-gw))
- [x] **AdGuard in FRITZ!Box eingebunden** (Variante A, IPv4 + IPv6) ([adguard.md](adguard.md))
- [ ] AdGuard: OISD Big als Sperrliste hinzufügen
- [ ] **Samba-Share** ([samba.md](samba.md))
- [x] RAM auf 32 GB (4 Riegel, XMP aus, 2133) – [ ] Memtest steht noch aus ([hardware.md](hardware.md))
- [ ] Stille Hänger 13.12. beobachten ([hardware.md](hardware.md#vorfall-13122026-stille-hänger))
- [ ] Backups zusätzlich extern sichern (VPS oder externe Platte)
- [x] Backup-Job · Hub `networks:` + NETMAP · AdGuard installiert · CT 101 IPv6 SLAAC

## Ideen für weitere Dienste

- Jellyfin auf `tank/media` (Quick Sync: H.264, HEVC 8-Bit)
- Vaultwarden, Uptime Kuma, Home Assistant (VM)

## Konventionen

- Hostnamen: `name.home.arpa` (kein `.local`)
- Container-IDs fortlaufend ab 100
- IPs aktuell: `pve` = `.2`, Container `.7`/`.8`/`.9` – geplant: Umstellung auf fortlaufend ab `.2`
- Von unterwegs immer die `10.77.178.x`-Adressen benutzen (fremde FRITZ!Box-Netze haben auch `192.168.178.x`)
- Änderungen an vpn-gw immer über die **Proxmox-Konsole**, nicht per SSH übers VPN
