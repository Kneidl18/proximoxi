# Hardware & BIOS

← [README](README.md)

## Komponenten

| Teil | Details |
|---|---|
| Mainboard | MSI Z170A GAMING PRO (MS-7984), Z170, ATX, 4× DDR4 (max. 64 GB), 6× SATA, 1× M.2 |
| CPU | Intel Core i5-6600K (Skylake), 4C/4T, 3,5/3,9 GHz, 91 W, iGPU HD 530 (Quick Sync), VT-x/VT-d, kein ECC |
| RAM | 2× 8 GB (3733er-Riegel), gedrosselt; Upgrade geplant (siehe unten) |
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
