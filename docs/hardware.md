# Hardware & BIOS

← [README](README.md)

## Komponenten

| Teil | Details |
|---|---|
| Mainboard | MSI Z170A GAMING PRO (MS-7984), Z170, ATX, 4× DDR4 (max. 64 GB), 6× SATA, 1× M.2 |
| CPU | Intel Core i5-6600K (Skylake), 4C/4T, 3,5/3,9 GHz, 91 W, iGPU HD 530 (Quick Sync), VT-x/VT-d, kein ECC |
| RAM | **4× 8 GB = 32 GB** (2× 3733er + 2× 3000er, gemischte Kits), **XMP aus, 2133 MT/s (JEDEC, 1,2 V)** – seit 13.12.2026 |
| SSDs | 2× Kingston SV300S37A120G (120 GB, SandForce) – ~97–98 % Lebensdauer, 0 Fehler |
| HDD | Seagate BarraCuda ST1000DM010 (1 TB, 7200 rpm, CMR) – 0 realloc/pending sectors |
| Netzwerk | Intel I219-V, Interface `nic0` (Proxmox-Naming), läuft mit **1 Gbit/s** (geprüft mit `ethtool nic0`) |
| GPU | keine – iGPU; RX 580 liegt im Schrank |

## BIOS-Einstellungen (Click BIOS 5, F7 = Advanced)

- XMP: **3733 lief nicht stabil** → Takt manuell gesenkt (OC → DRAM Frequency)
- OC → CPU Features → **Intel Virtualization Tech: Enabled**
- OC → CPU Features → **Intel VT-D Tech: Enabled**
- Settings → Advanced → Power Management → **Restore after AC Power Loss: Power On**
- ErP Ready: Disabled (für Wake-on-LAN)
- Settings → Boot → **UEFI**, CSM aus, Secure Boot aus
- Integrated Graphics → Initiate Graphic Adapter: **IGD**
- Tasten: F6 = Defaults, F10 = Speichern, F11 = Boot-Menü

## RAM-Upgrade auf 32 GB (geplant)

Zusätzlich 2× 8 GB (3000 MT/s) einbauen → 4× 8 GB = 32 GB.

1. Server aus, Stecker raus, alle 4 Riegel einsetzen.
2. BIOS: **XMP aus**, Standard (2133) oder manuell **2400**.
3. Prüfen, ob **32 GB** erkannt werden.
4. **memtest86+ mind. 2 Durchläufe** (Ventoy-Stick).
5. Fehlerfrei → optional 2666/3000 versuchen, erneut testen. Fehler → zurück auf niedrigeren Takt.
6. Danach ZFS-ARC auf 4 GB anheben:
   ```bash
   echo "options zfs zfs_arc_max=4294967296" > /etc/modprobe.d/zfs.conf
   update-initramfs -u -k all
   reboot
   ```

Begründung: Takt ist beim Server egal, mehr RAM hilft bei VMs und ZFS-Cache. Stabilität > Speed.

## Vorfall 13.12.2026: stille Hänger

- `journalctl --list-boots`: Boot vom 12.12. endet **13.12. 01:17:01**, nächster Boot 14:15 → endet **14:26:47**, Reset 14:36.
- Beide Male **kein Shutdown, keine Kernel-Meldung** (kein OOM/Panic/MCE) → harter Systemhänger.
- NIC (`e1000e`, I219-V) unauffällig: kein „Hardware Unit Hang“, kein „Link is Down“.
- Harmlos im Log: `ACPI BIOS Error … _GTF.DSSP` (MSI-BIOS-Bug), `blkmapd`, `regulatory.db`.

Verdacht (Reihenfolge): 1. RAM/Speichercontroller (XMP-Vorgeschichte, Memtest steht aus) · 2. CPU-C-States · 3. Netzteil/Temperatur

Nächste Schritte:
- [ ] `dmidecode -t memory` (tatsächlicher Takt/Spannung), `sensors`
- [x] XMP aus, 2133 MT/s, 4 Riegel verbaut (13.12.)
- [x] memtest86+ mit **4 Riegeln @ 2133**: 0 Fehler (13.12., auch Vortag 0 Fehler) → RAM unwahrscheinlich
- [x] Monitor dran, lokale Konsole: `dmesg -n 7 && dmesg -w`
- [ ] C-States begrenzt: `intel_idle.max_cstate=1` in `/etc/kernel/cmdline` + `proxmox-boot-tool refresh` (13.12.) → beobachten, ob Hänger ausbleiben
  - Prüfen: `cat /sys/module/intel_idle/parameters/max_cstate` → 1
  - Rückgängig: Parameter aus `/etc/kernel/cmdline` entfernen, `proxmox-boot-tool refresh`, reboot

## GPU / Transcoding (Jellyfin)

- iGPU **HD 530** (Quick Sync): H.264 + HEVC 8-Bit gut, HEVC 10-Bit nur teilweise, kein AV1, HDR-Tonemapping schwach.
- **RX 580** liegt im Schrank: kann HEVC 10-Bit + Tonemapping, aber +15–30 W Leerlauf (≈ 40–80 €/Jahr), schwache Encoding-Qualität.
- Entscheidung: erst iGPU; im Jellyfin-Dashboard beobachten, was transkodiert wird. Falls nötig lieber Intel Arc A310 statt RX 580.
