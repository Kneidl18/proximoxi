# Samba-Share (CT 102) – geplant

← [README](README.md)

Netzlaufwerk auf `tank/data` (HDD) für Mac und CachyOS. Läuft als eigener LXC-Container,
die Daten liegen aber direkt im ZFS-Dataset auf dem Host und werden per **Bind-Mount** eingehängt.
Dadurch landen sie nicht im Container-Backup (sonst würden täglich hunderte GB gesichert)
und bleiben erhalten, wenn der Container neu gebaut wird.

| | |
|---|---|
| Container | CT 102 `samba`, Debian 13, unprivileged |
| IP | `192.168.178.9` (unterwegs `10.77.178.9`) |
| Daten | Host `/tank/data` → Container `/srv/data` |
| Share | `smb://192.168.178.9/data` |

## 1. Dataset vorbereiten (Proxmox-Host, Shell)

```bash
zfs set xattr=sa tank/data        # macOS-Metadaten schnell als Extended Attributes
zfs set acltype=posixacl tank/data
```

**Rechte für unprivilegierte Container:** Im Container ist `root` = UID 0, auf dem Host aber UID 100000.
Ein Benutzer mit UID 1000 im Container ist auf dem Host **101000**. Damit der Samba-Benutzer
(UID 1000) schreiben darf:

```bash
chown -R 101000:101000 /tank/data
```

## 2. Container anlegen

Create CT wie gehabt:

| Tab | Einstellung |
|---|---|
| General | CT ID `102`, Hostname `samba`, Unprivileged ✅, Nesting ✅ |
| Template | `debian-13-standard` |
| Disks | `local-zfs`, 4 GB |
| CPU / Memory | 1 Core, 512 MB RAM, 512 MB Swap |
| Network | `vmbr0`, statisch `192.168.178.4/24`, Gateway `192.168.178.1` |

**Noch nicht starten.** Erst den Bind-Mount hinzufügen (Host-Shell):

```bash
pct set 102 -mp0 /tank/data,mp=/srv/data
```

Optional `backup=0` ist bei Bind-Mounts Standard – `tank/data` wird **nicht** mit vzdump gesichert
(eigene Backup-Strategie, siehe unten).

Dann: Options → **Start at boot: Yes**, Container starten.

## 3. Samba installieren (Konsole von CT 102)

```bash
apt update && apt full-upgrade -y
apt install -y samba

# Benutzer mit UID 1000 (passt zum chown oben), ohne Login-Shell
useradd -u 1000 -M -s /usr/sbin/nologin andreas
smbpasswd -a andreas        # Samba-Passwort festlegen (eigenes, nicht das root-Passwort)

ls -ln /srv/data            # Besitzer sollte 1000 1000 sein
```

## 4. Konfiguration

`/etc/samba/smb.conf` sichern und ersetzen:

```bash
mv /etc/samba/smb.conf /etc/samba/smb.conf.orig
nano /etc/samba/smb.conf
```

```ini
[global]
   server string = proximoxi
   server role = standalone server
   server min protocol = SMB2_10
   # Nur Heimnetz (VPN-Zugriffe kommen per NAT als 192.168.178.7 an)
   hosts allow = 192.168.178.0/24 127.0.0.1
   hosts deny = 0.0.0.0/0
   map to guest = never
   disable netbios = yes
   smb ports = 445
   # macOS-Kompatibilität (Finder, Umlaute, Metadaten)
   vfs objects = fruit streams_xattr
   fruit:metadata = stream
   fruit:model = MacSamba
   fruit:posix_rename = yes
   fruit:veto_appledouble = no
   fruit:nfs_aces = no
   fruit:wipe_intentionally_left_blank_rfork = yes
   fruit:delete_empty_adfiles = yes
   log file = /var/log/samba/%m.log
   max log size = 1000

[data]
   path = /srv/data
   valid users = andreas
   read only = no
   create mask = 0664
   directory mask = 0775
```

```bash
testparm -s                 # Syntax prüfen
systemctl restart smbd
systemctl enable smbd
systemctl disable --now nmbd 2>/dev/null   # NetBIOS brauchen wir nicht
```

## 5. Verbinden

**Mac:** Finder → Gehe zu → Mit Server verbinden (⌘K)
- zu Hause: `smb://192.168.178.9/data`
- unterwegs (VPN an): `smb://10.77.178.9/data`

**CachyOS (Dolphin):** Adresszeile `smb://192.168.178.9/data`

**CachyOS dauerhaft einhängen** (optional):
```bash
sudo pacman -S cifs-utils
sudo mkdir -p /mnt/proximoxi
printf 'username=andreas\npassword=DEIN_SAMBA_PASSWORT\n' | sudo tee /root/.smb-proximoxi >/dev/null
sudo chmod 600 /root/.smb-proximoxi
echo '//192.168.178.9/data /mnt/proximoxi cifs credentials=/root/.smb-proximoxi,uid=1000,gid=1000,iocharset=utf8,_netdev,nofail,x-systemd.automount 0 0' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload && sudo mount -a
```

## 6. Prüfen

```bash
# im Container
smbstatus                   # wer ist verbunden
# Mac
smbutil statshares -a       # SMB-Version (sollte 3.x sein)
```

Geschwindigkeit testen: große Datei kopieren → bei 1 Gbit/s ca. 100–110 MB/s (HDD-limitiert).

## Backups von `tank/data`

vzdump sichert den Bind-Mount nicht. Für die Daten selbst später:
- **ZFS-Snapshots** (Schutz vor versehentlichem Löschen), z. B. mit `zfs-auto-snapshot` oder `sanoid` auf dem Host
- **Extern** (Schutz vor Plattentod): `zfs send` oder `rsync`/`restic` auf externe Platte oder den VPS

## Optional: Time Machine für den Mac

Eigenes Dataset mit Größenlimit, damit Time Machine nicht die ganze Platte füllt:

```bash
# Host
zfs create -o quota=300G -o xattr=sa tank/timemachine
chown 101000:101000 /tank/timemachine
pct set 102 -mp1 /tank/timemachine,mp=/srv/timemachine
```

Zusätzlicher Share in `smb.conf`:

```ini
[timemachine]
   path = /srv/timemachine
   valid users = andreas
   read only = no
   fruit:time machine = yes
   fruit:time machine max size = 300G
```

Mac: Systemeinstellungen → Allgemein → Time Machine → Backup-Volume hinzufügen → `timemachine`.
