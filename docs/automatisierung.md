# Automatisierung mit Ansible (Idee)

← [README](README.md)

Frage: Kann man den ganzen Server mit Ansible aufsetzen, so wie man es sonst von Hand macht?
**Ja, fast alles.** Die Grenze ist Hardware/Firmware und Geräte ohne brauchbare API.

## Was geht

| Bereich | Wie | Werkzeug |
|---|---|---|
| Proxmox-Grundsetup | Repos (No-Subscription), Pakete, HA-Dienste aus, ZFS-ARC, `autotrim`, Datasets auf `tank`, Storage `backup` | normale Ansible-Module per SSH auf den Host (`apt`, `copy`, `command: zfs …`, `pvesm`) |
| Container/VMs anlegen | CT 100–102 mit IP, RAM, Disk, Bind-Mounts, Start order | Collection **`community.proxmox`** (Modul `proxmox` für LXC, `proxmox_kvm` für VMs) über die Proxmox-API |
| Backup-Job | Zeitplan, Retention | `community.proxmox.proxmox_backup_schedule` oder `pvesh` |
| Inhalt der Container | WireGuard + Firewall-Script (vpn-gw), AdGuard (Config-Datei `AdGuardHome.yaml`), Samba (`smb.conf`, Benutzer) | Ansible verbindet sich per SSH in die Container wie in jeden Linux-Host |
| Secrets | WireGuard-Keys, Samba-Passwort, API-Token | Ansible Vault – wie im Hub-Repo |
| Hub-Seite | ist schon Ansible (`ansible_private_server`) | gleiches Repo oder eigenes, das die Keys teilt |

**Proxmox selbst installieren** geht seit PVE 8.2 automatisiert: Installer mit Antwortdatei (`answer.toml`,
Tool `proxmox-auto-install-assistant`) – Disks/ZFS-RAID1, Netzwerk, Hostname, Root-Passwort/SSH-Key.
Danach übernimmt Ansible.

## Was nicht (sinnvoll) geht

- **BIOS** (XMP/Takt, VT-x/VT-d, Restore on AC Power Loss, UEFI) – bleibt Handarbeit, steht in [hardware.md](hardware.md)
- **FRITZ!Box** (DNS-Server, ULA, DHCP-Reservierungen) – keine richtige API, Änderungen brauchen ohnehin Tastenbestätigung
- **Einmalige Klicks in Web-UIs** wie AdGuards Setup-Assistent → stattdessen Config-Datei direkt mit Ansible schreiben

## Vorschlag für die Struktur

```
proximoxi/
├── docs/                    # diese Doku
├── ansible.cfg
├── pixi.toml                # wie im Hub-Repo: ansible-core, proxmoxer, requests
├── requirements.yml         # community.proxmox, community.general, ansible.posix
├── inventory/
│   ├── hosts.yml            # pve + die Container (vpn-gw, adguard, samba)
│   ├── group_vars/all/vault.yml
│   └── host_vars/pve/main.yml   # "Control Panel": Container-Liste, IPs, Datasets
├── playbooks/
│   ├── host.yml             # Proxmox-Grundsetup
│   ├── guests.yml           # Container anlegen
│   ├── vpn-gw.yml / adguard.yml / samba.yml
│   └── site.yml             # alles
└── roles/
    ├── pve_base/  pve_storage/  pve_guests/
    └── vpn_gw/  adguard/  samba/
```

Container-Liste als Daten statt als Klicks, z. B.:

```yaml
pve_guests:
  - { vmid: 100, name: vpn-gw,  ip: 192.168.178.7, cores: 1, memory: 256, disk: 2 }
  - { vmid: 101, name: adguard, ip: 192.168.178.8, cores: 1, memory: 512, disk: 4, startup: "order=1" }
  - { vmid: 102, name: samba,   ip: 192.168.178.9, cores: 1, memory: 512, disk: 4,
      mounts: { mp0: "/tank/data,mp=/srv/data" } }
```

## Reihenfolge, wenn wir es angehen

1. Zugriff wiederherstellen (vpn-gw-Keys), damit Ansible den Server überhaupt erreicht
2. Repo-Gerüst + `pixi`, Proxmox-API-Token anlegen (Datacenter → Permissions → API Tokens), Token ins Vault
3. **Ist-Zustand abbilden**, nicht neu bauen: zuerst `--check --diff` gegen die laufenden Container, bis Ansible „nichts zu tun“ meldet
4. Dann neue Dienste (Samba, Jellyfin …) nur noch über Ansible

Vorteil gegenüber dem Lockout von heute: Die vpn-gw-Keys kämen aus demselben Vault wie die Hub-Keys
→ `vpn-keys-renew` + ein Playbook-Lauf aktualisiert **beide** Seiten auf einmal (sofern man noch reinkommt,
z. B. von zu Hause oder über einen zweiten Weg).
