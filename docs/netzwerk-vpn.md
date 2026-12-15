# Netzwerk & VPN

← [README](README.md)

## Überblick

- Heimnetz: **192.168.178.0/24** (FRITZ!Box)
- VPN-Hub: `mander` (`vpn.mander-finance.com:51820`), Hub-IP `10.77.0.1`
- VPN-Netze: `10.77.0.0/24`, `10.77.1.0/24`

## Container `vpn-gw` (CT 100)

- Debian 13, unprivileged, 1 Core, 256 MB RAM, 2 GB Disk, Start at boot
- IP: **192.168.178.7**
- WireGuard-Peer `proximoxi`, VPN-IP **10.77.0.40**
- Config: `/etc/wireguard/proximoxi.conf`
- Dienst: `systemctl enable --now wg-quick@proximoxi`
- IP-Forwarding: `/etc/sysctl.d/99-forward.conf` → `net.ipv4.ip_forward=1`
- PostUp/PostDown: FORWARD proximoxi ↔ eth0 + MASQUERADE für `10.77.0.0/23` (Heimnetz sieht VPN-Zugriffe als 192.168.178.7)
  + **NETMAP** `PREROUTING -i %i -d 10.77.178.0/24 -j NETMAP --to 192.168.178.0/24`
- Hub-Seite (Ansible-Repo `Programmieren/Python/akzienWarner/ansible_private_server`):
  neues Feld **`networks:`** am Gerät, `proximoxi` → `networks: [10.77.178.0/24]`.
  Wirkt in `wg0.conf.j2` (Peer-AllowedIPs), `nftables.conf.j2` (Macro `addrs`),
  `client-wireguard.conf.j2` (AllowedIPs), `openvpn-ccd.j2` (push route), `validate.yml`.
  Zugriff haben Geräte mit `proximoxi` im `access` (mac, cachy).
- Ausrollen: `pixi run render` → `pixi run check` → `pixi run vpn` → `pixi run vpn-clients` → Mac/Cachy-Config neu importieren
- Proxmox von unterwegs: **`https://10.77.178.2:8006`** (über VPN), zu Hause `https://192.168.178.2:8006`

Checks:
```bash
wg show
iptables -L FORWARD -v -n
iptables -t nat -L POSTROUTING -v -n
```

Hinweise:
- Endpoint wird per IPv6 verbunden – falls der Tunnel nach Router-Neustart hängt, IPv4 im Endpoint eintragen.
- 192.168.178.0/24 ist FRITZ!Box-Standard → deshalb von unterwegs die NETMAP-Adressen `10.77.178.x` benutzen.
- Mac mit `wg-quick`: Config in `/opt/homebrew/etc/wireguard/mac.conf` (chmod 600); `sudo wg-quick up mac` / `down mac` einzeln, nicht mit `&&`.

## Zugriff von unterwegs per NETMAP

Von unterwegs: Heimnetz-Host `192.168.178.x` → **`10.77.178.x`** (z. B. Proxmox `https://10.77.178.2:8006`). Zu Hause weiter `192.168.178.x`.

Problem war: Fremdes Netz ist ebenfalls eine FRITZ!Box (192.168.178.0/24) → Kollision.
Lösung: vpn-gw übersetzt `10.77.178.0/24 ⇄ 192.168.178.0/24` (NETMAP), Hub routet `10.77.178.0/24` zu `proximoxi`.

Debug-Checks, falls es mal wieder hakt:
- Hub: `sudo wg show wg0 allowed-ips`, `ip route | grep 10.77.178`
- vpn-gw: `iptables -t nat -L PREROUTING -v -n`
- Mac: `grep AllowedIPs /opt/homebrew/etc/wireguard/mac.conf`, `sudo wg show`, `route -n get 10.77.178.7`

## Keys erneuern (`pixi run vpn-keys-renew`)

Neu im Ansible-Repo (`filter_plugins/vpn.py` → `vpn_renew_names`, `roles/vpn/tasks/keys.yml`, `pixi.toml`, `docs/vpn.md`).
Namen = Geräte und/oder Personen (eine Person = alle ihre Geräte), kommagetrennt:

```bash
pixi run vpn-keys-renew "proximoxi"      # z. B. auch "mac,sarah" oder "andreas"
pixi run vpn                             # Hub bekommt die neuen Public Keys/PSKs (+ CRL)
pixi run vpn-clients                     # neue Configs in clients/
```

- Pro Gerät: neues WireGuard-Schlüsselpaar + PSK, neues OpenVPN-Zertifikat (altes wird widerrufen). Hub-Key und CA bleiben.
- Ab `pixi run vpn` geht der alte Tunnel nicht mehr, bis die neue Config drin ist.
- Unbekannter Name → Abbruch mit Liste der gültigen Namen.
- Für `proximoxi`: auf vpn-gw in `/etc/wireguard/proximoxi.conf` **nur** `PrivateKey` und `PresharedKey` durch die Werte aus `clients/proximoxi.conf` ersetzen (PostUp/PostDown bleiben!), dann `systemctl restart wg-quick@proximoxi` – am besten über die **Proxmox-Konsole**, denn per VPN-SSH sägst du dir dabei den Ast ab.
- Danach `clients/proximoxi.conf` löschen (enthält den Private Key).

### Lehre aus dem ersten Versuch
Nach `pixi run vpn-keys-renew "proximoxi"` + `pixi run vpn` kennt der Hub nur noch die **neuen** Keys –
vpn-gw läuft aber mit den **alten** weiter → Tunnel tot, Server von unterwegs nicht mehr erreichbar.
Darum: **Keys von `proximoxi` nur erneuern, wenn man zu Hause ist** (oder anderweitig an die Proxmox-Konsole kommt),
und die neuen Werte sofort auf vpn-gw eintragen.

## Firewall auf vpn-gw

Ziel: zweites Schloss hinter dem Hub. Nur **mac** (`10.77.0.10`, OpenVPN `10.77.1.10`) und **cachy** (`10.77.0.20`) dürfen aus dem Tunnel ins Heimnetz; vpn-gw selbst nimmt aus dem Tunnel nur Ping und SSH von diesen Geräten an. Alles andere aus dem Tunnel wird verworfen.

Wichtig wegen NETMAP: In FORWARD/INPUT sind die Ziele **schon zurückübersetzt** → dort steht `192.168.178.x`, nicht `10.77.178.x`.

Statt der langen PostUp/PostDown-Zeilen kommt alles in ein Script.

**1. Script anlegen** – `nano /etc/wireguard/proximoxi-fw.sh`:

```sh
#!/bin/sh
# Firewall + NAT für den Tunnel. Aufruf durch wg-quick: PostUp/PostDown.
#   proximoxi-fw.sh up|down <interface>
IF="${2:-proximoxi}"
LAN_IF=eth0
LAN=192.168.178.0/24
MAPPED=10.77.178.0/24                     # so sieht das LAN von unterwegs aus
VPN_NETS=10.77.0.0/23                     # WireGuard + OpenVPN des Hubs
ALLOWED="10.77.0.10 10.77.1.10 10.77.0.20"  # mac (wg), mac (ovpn), cachy

rules() {   # $1 = -A (anlegen) oder -D (entfernen)
  # NAT: 10.77.178.x -> 192.168.178.x, und Rückweg über vpn-gw
  iptables -t nat "$1" PREROUTING  -i "$IF" -d "$MAPPED" -j NETMAP --to "$LAN"
  iptables -t nat "$1" POSTROUTING -s "$VPN_NETS" -o "$LAN_IF" -j MASQUERADE
  # Einsprung in die eigenen Ketten
  iptables "$1" FORWARD -i "$IF" -j VPN_FWD
  iptables "$1" FORWARD -o "$IF" -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
  iptables "$1" FORWARD -o "$IF" -j DROP
  iptables "$1" INPUT   -i "$IF" -j VPN_IN
}

case "$1" in
up)
  iptables -N VPN_FWD
  iptables -N VPN_IN
  # Tunnel -> Heimnetz: nur erlaubte Geräte
  for ip in $ALLOWED; do
    iptables -A VPN_FWD -s "$ip" -d "$LAN" -o "$LAN_IF" -j ACCEPT
  done
  iptables -A VPN_FWD -j DROP
  # Tunnel -> vpn-gw selbst: Antworten, Ping, SSH von erlaubten Geräten
  iptables -A VPN_IN -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
  iptables -A VPN_IN -p icmp -j ACCEPT
  for ip in $ALLOWED; do
    iptables -A VPN_IN -s "$ip" -p tcp --dport 22 -j ACCEPT
  done
  iptables -A VPN_IN -j DROP
  rules -A
  ;;
down)
  rules -D 2>/dev/null
  iptables -F VPN_FWD 2>/dev/null; iptables -X VPN_FWD 2>/dev/null
  iptables -F VPN_IN  2>/dev/null; iptables -X VPN_IN  2>/dev/null
  true
  ;;
*) echo "usage: $0 up|down <interface>" >&2; exit 1 ;;
esac
```

```bash
chmod 700 /etc/wireguard/proximoxi-fw.sh
```

**2. Config umstellen** – in `/etc/wireguard/proximoxi.conf` die bisherigen `PostUp`/`PostDown`-Zeilen **ersetzen** durch:

```ini
PostUp   = /etc/wireguard/proximoxi-fw.sh up %i
PostDown = /etc/wireguard/proximoxi-fw.sh down %i
```

**3. Neu starten – über die Proxmox-Konsole von CT 100** (nicht per SSH übers VPN, falls etwas schiefgeht):

```bash
systemctl restart wg-quick@proximoxi
iptables -L VPN_FWD -v -n
iptables -L VPN_IN -v -n
iptables -t nat -L -v -n | grep -E "NETMAP|MASQUERADE"
```

Erwartet: 3 ACCEPT + DROP in `VPN_FWD`, 5 ACCEPT + DROP in `VPN_IN`, je eine NETMAP- und MASQUERADE-Regel. Nach `systemctl stop wg-quick@proximoxi` müssen alle wieder weg sein (`iptables -L -n` sauber).

**4. Testen** (Mac, unterwegs, VPN an):
- `ping 10.77.178.7`, Proxmox `https://10.77.178.2:8006` → geht
- Paketzähler steigen: `iptables -L VPN_FWD -v -n` auf vpn-gw

**Neues Gerät freischalten:** IP in `ALLOWED` ergänzen, `systemctl restart wg-quick@proximoxi` – zusätzlich zu `proximoxi` im `access` des Geräts auf dem Hub.

**Nur bestimmte Ports erlauben** (statt ganzes LAN), z. B. nur Proxmox-Web für ein Gerät:
`iptables -A VPN_FWD -s 10.77.0.20 -d 192.168.178.2 -p tcp --dport 8006 -j ACCEPT`

**Notfall:** Lässt sich immer über die Proxmox-Konsole von CT 100 reparieren; Zugriff aus dem Heimnetz (eth0) ist von diesen Regeln nicht betroffen.

## Vorfall 13.12.2026: Heimnetz von unterwegs nicht erreichbar

Symptom: `10.77.178.7` „antwortet“, `.2`/`.8` nicht.

Ursache: **WireGuard-Tunnel auf dem Mac war weg** (vermutlich nach Sleep/Wake um 15:54; `wireguard-go` lief nicht mehr, `/var/run/wireguard/mac.name` vom 12.12. blieb liegen). Heimseite war in Ordnung.

Belege:
- Mac: kein `utun` mit `10.77.0.10`, keine `10.77.x`-Routen, `route -n get 10.77.178.2` → `en0`; `10.77.0.1` nicht erreichbar.
- Die Antwort von `10.77.178.7` kam **nicht** von vpn-gw: TTL 59, `traceroute` läuft über die fremde FRITZ!Box ins Provider-Netz → dort gibt es zufällig auch eine `10.77.178.7`.
- Hub: letzter Handshake vom Mac ~15:53, von `proximoxi` < 1 min → vpn-gw-Tunnel lebt; Route `10.77.178.0/24 dev wg0` vorhanden.

Fix (nur Mac):
```bash
sudo wg-quick down mac   # falls Fehler: sudo rm /var/run/wireguard/mac.name
sudo wg-quick up mac
```

Lehren:
- Erst prüfen, ob der Tunnel auf dem Mac überhaupt steht (`route -n get 10.77.178.7` muss `utun…` zeigen) – ein Ping auf `10.77.x` kann ohne Tunnel von fremden Hosts beantwortet werden (TTL ansehen).
- Tests vom Hub aus sind wertlos: die `output`-Kette auf mander verwirft alles, was der Hub selbst in einen Tunnel öffnet.
- SSH-Key heißt `~/.ssh/home.arpa` (nicht `home_arpa`).
