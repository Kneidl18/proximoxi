# AdGuard Home (CT 101)

← [README](README.md)

## Setup

- Debian 13, unprivileged, 1 Core, 512 MB RAM, 4 GB Disk, Start at boot, **Start order 1**
- IP: **192.168.178.8** (unterwegs: `10.77.178.8`)
- IPv6 (ULA, stabil): **`fd2c:d79c:5f7c:0:be24:11ff:feac:4a09`** – für die FRITZ!Box (nicht die `2003:…`-Adresse, deren Präfix wechselt)
- Installiert per offiziellem Script nach `/opt/AdGuardHome`
- Web-UI: `http://192.168.178.8` (Setup lief auf Port 3000), DNS auf Port 53
- Upstreams (DoH, parallel): `https://dns.quad9.net/dns-query`, `https://cloudflare-dns.com/dns-query`
- `[/fritz.box/]192.168.178.1` → nur `*.fritz.box` geht an die FRITZ!Box (lokale Gerätenamen)
- Bootstrap: `9.9.9.9`, `1.1.1.1` · Fallback: `9.9.9.9`, `1.1.1.1` (bewusst **nicht** die FRITZ!Box)
- Private Reverse-DNS: `192.168.178.1` · DNSSEC an
- Sperrlisten: AdGuard DNS filter + OISD Big (Stand 13.12.: OISD war noch nicht hinzugefügt, AdAway Default = aus)
- Test: `dig @192.168.178.8 doubleclick.net +short` → `0.0.0.0` ✅

## Einbindung: Variante A (FRITZ!Box verteilt AdGuard per DHCP) ✅ 13.12.2026
- IPv4: Heimnetz → Netzwerk → Netzwerkeinstellungen → IPv4-Einstellungen → **Lokaler DNS-Server: 192.168.178.8**
- IPv6: AdGuard bekommt eine ULA per SLAAC, FRITZ!Box → IPv6-Einstellungen → **Lokaler DNSv6-Server** = diese ULA
- Nachteil: Ist AdGuard aus, haben die Geräte kein DNS → Start at boot / Start order 1
- ⚠️ FRITZ!Box verlangt für diese Änderungen eine **Bestätigung vor Ort** (Taste an der Box oder Telefon-Code) → nur zu Hause machbar, nicht übers VPN

### Schritte FRITZ!Box (zu Hause)

**IPv4:** Heimnetz → Netzwerk → Netzwerkeinstellungen → IP-Adressen → IPv4-Einstellungen →
DHCP-Server → **Lokaler DNS-Server: `192.168.178.8`** → Übernehmen (+ Tastenbestätigung)

**IPv6:**
1. Heimnetz → Netzwerk → Netzwerkeinstellungen → IPv6-Einstellungen → **„ULA immer zuweisen“**
2. CT 101 neu starten, dann im Container: `ip -6 addr show eth0 | grep fd` → `fd…`-Adresse notieren
3. IPv6-Einstellungen → **Lokaler DNSv6-Server** = diese `fd…`-Adresse,
   ✅ „DNSv6-Server auch über Router Advertisement bekanntgeben (RFC 5006)“

**Prüfen** (Mac zu Hause, VPN aus, WLAN einmal aus/an):
```bash
scutil --dns | grep nameserver | sort -u   # nur 192.168.178.8 und die fd…-Adresse
dig doubleclick.net +short                 # 0.0.0.0
```
In AdGuard → Abfrageprotokoll sollten Geräte mit Namen auftauchen.

## Warum kein FRITZ!Box-Fallback
- `[/fritz.box/]192.168.178.1` ist nur eine Regel für lokale Namen, kein Standard-DNS.
- Zwei DNS-Server an Geräte verteilen (AdGuard + FRITZ!Box) → Geräte nutzen beide abwechselnd, Werbung rutscht durch.
- Fallback läuft in AdGuard selbst (`9.9.9.9`, `1.1.1.1`).

## Ergebnis-Check (13.12.2026)
`scutil --dns` am Mac zeigt `192.168.178.8` + `fd2c:d79c:5f7c:0:be24:11ff:feac:4a09` ✅
(`10.77.0.1` = DNS des VPN-Hubs, nur bei aktivem VPN – sollte nur für `vpn.internal` gelten.)
