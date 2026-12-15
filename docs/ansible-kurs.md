# Ansible-Kurs am Projekt proximoxi

← [README](README.md)

Lernpfad: erst Mechanik verstehen, dann den echten Server (Brownfield) in Ansible abbilden.

| # | Thema | Status |
|---|---|---|
| 1 | Mechanik + Inventory | ✅ |
| 2 | Variablen & Precedence | ✅ |
| 3 | Playbooks, Module, Idempotenz, Handler (Docker-Lab) | ✅ (Frage 3 offen) |
| 4 | Templates (Jinja2), `loop` | ✅ |
| 5 | Rollen, `argument_specs` | ✅ |
| 6 | Vault, `no_log`, `register`/`changed_when`/`failed_when` | 🔄 |
| b | Erster read-only Kontakt mit `pve` über VPN | |
| c–g | Rollen `pve_base`, `pve_storage`, `vpn_gw`, `pve_guests`, `adguard`, `samba` … | |

---

## Lektion 1 – Mechanik & Inventory

Ablauf von `ansible-playbook`:
1. `ansible.cfg` lesen (Inventory, Rollenpfad, Vault …)
2. Inventory laden (Hosts, Gruppen)
3. **Pro Host** ein Variablen-Dict mergen
4. Plays der Reihe nach; pro Task: Args mit Host-Vars rendern → Modul (Python) per SSH auf Ziel kopieren & ausführen → JSON zurück (`ok`/`changed`/`failed`)
5. Handler am Play-Ende, nur wenn notified

**Idempotenz**: Zielzustand beschreiben, nicht Befehle. 2. Lauf ⇒ `changed=0`.

Inventory (YAML): nur Dicts, keine Listen. Feste Keys: `children` (Gruppen), `hosts` (Hosts), `vars`.
Automatische Gruppen: `all` (jeder Host), `ungrouped` (Hosts ohne eigene Gruppe).

Offline testen: `ansible-inventory --graph | --list | --host <h>`

## Lektion 2 – Variablen

Precedence (schwach → stark, vereinfacht):
role defaults < `group_vars/all` < `group_vars/<gruppe>` < Host-Vars im Inventory-File < `host_vars/<host>` < Play-`vars` < `set_fact`/`register` < `-e`

- `group_vars/`, `host_vars/` liegen neben dem Inventory, Dateiname = Gruppen-/Hostname
- Dicts werden **ersetzt**, nicht gemergt → flache Variablen (`ct_memory` statt `ct.memory`)
- Templates werden lazy gerendert: `ansible-inventory --host` zeigt roh, `-m debug` gerendert
- Connection-Vars: `ansible_host`, `ansible_user`, `ansible_connection`, …
- Magic Vars: `inventory_hostname`, `group_names`, `groups`, `hostvars['x']`
- `-e key=value` liefert **Strings** → Flags immer mit `| bool` lesen; typisiert: `-e '{"away": false}'` oder `-e @file.yml`
- Seit ansible-core 2.19: `when:` mit String-Ergebnis ist ein Fehler (strikte Conditionals)

Projekt: `ansible_host: "{{ net_home if not away | bool else net_away }}.{{ host_octet }}"` (`group_vars/all.yml`)

## Lektion 3 – Playbooks, Module, Idempotenz, Handler

Lab: Docker-Container `lab1` (Debian trixie) via `community.docker.docker`-Connection.

```bash
colima start
docker run -d --name lab1 debian:trixie sleep infinity
docker exec lab1 bash -c "apt-get update && apt-get install -y python3"
pixi run deps            # ansible-galaxy collection install -r requirements.yml
```

Task-Anatomie:
```yaml
- name: …                       # Task-Ebene: name, Modul, notify, when, register, loop, become …
  ansible.builtin.lineinfile:   # Modul (FQCN)
    path: …                     # Modul-Ebene: nur Modul-Argumente
  notify: Restart ssh           # Task-Ebene!
```

- Module prüfen selbst, ob Zustand schon stimmt → `ok` vs. `changed`
- `command`/`shell` sind nie idempotent (immer `changed`) → nur wenn kein Modul existiert, dann mit `creates:`/`changed_when:`
- `--check` = Dry-Run, `--diff` = Datei-Diffs
- Handler: nur bei `changed`, am Play-Ende, einmal, Zuordnung über exakten Namen (oder `listen`); `meta: flush_handlers`, `--force-handlers`
- `ansible.builtin.service` abstrahiert den Service-Manager (systemd / init.d). Debian-Dienst heißt `ssh`, Prozess `sshd`.
- Regex in YAML in **einfache** Quotes (`'^#?\s*PermitRootLogin\s'`)
- `validate: /usr/sbin/sshd -t -f %s` prüft die Datei, bevor sie ersetzt wird

### Aufgaben
- [x] Lab, Fixes, Handler, Läufe, `--check --diff`
- [ ] `command`-Experiment (Frage 3)

Stolpersteine aus der Praxis:
- `ansible_host: inventory_hostname` ist ein String → `"{{ inventory_hostname }}"`
- `notify` auf Modul-Ebene → „Unsupported parameters“ / Linter-Fehler
- „Failed to create temporary directory“ beim Docker-Plugin = meist Container gestoppt (`docker start lab1`); bei UNREACHABLE immer `-vvv`

Fragen:
1. PLAY RECAP beim 2. Lauf – warum Qualitätsmerkmal?
2. `--check --diff` nach motd-Änderung – wurde die Datei geändert?
3. `command: apt-get install -y curl` statt `apt` – 2. Lauf? Wie reparieren?

Antworten: 1. `changed=0` beweist Zustandsbeschreibung → beliebig oft gefahrlos ausführbar. 2. `--check` ändert nichts, Module melden nur, was sie täten.

## Lektion 4 – Templates

- `ansible.builtin.template`: `.j2` wird **auf dem Controller** mit Host-Vars gerendert, dann kopiert; `changed` nur bei Unterschied
- Statements `{% for %}`, `{% if %}`; Ansible rendert mit `trim_blocks`; `{%- -%}` trimmt Whitespace
- Filter: `default`, `join`, `mandatory`, `bool`
- `{{ ansible_managed }}` als Kopfkommentar
- Templates neben dem Playbook in `templates/` (in Rollen: `roles/x/templates/`)
- `loop:` + `item`, `loop_control.label` für lesbare Ausgabe
- `validate:` auch bei `template` (z. B. `testparm -s %s`)

### Aufgabe: `smb.conf` als Template (Lab)
- [ ] Vars in `group_vars/lab.yml`: `samba_hosts_allow` (Liste), `samba_shares` (Liste von Dicts: `name`, `path`, `valid_users`, optional `read_only`)
- [ ] `playbooks/templates/smb.conf.j2` mit `[global]` (siehe samba.md) + Share-Abschnitte per Loop
- [ ] Tasks: `samba` installieren, Verzeichnisse per `loop`, `template` mit `validate: testparm -s %s`, Handler `Restart smbd`
- [ ] Läufe: `--check --diff` → Lauf → Lauf (changed=0) → `docker exec lab1 testparm -s`

Fragen:
1. Dritter Share + `--diff`: welche Tasks `changed`, warum?
2. Absichtlicher Fehler im Template: Was macht `validate`, wie sieht die Datei danach aus?
3. Share ohne `valid_users`: Template robust machen – wann `mandatory` statt `default`?

### Erkenntnisse Lektion 4
- `{{ ansible_managed | comment }}` – ohne Kommentarzeichen versteht die Zieldatei die Zeile nicht
- In `smb.conf` keine Anführungszeichen um Werte (landen wörtlich im Wert)
- `validate` braucht `%s` (= neue Datei) und prüft **nur den Exit-Code**. `testparm` warnt oft mit Exit 0 → Wrapper:
  `sh -c 'testparm -s %s 2>&1 >/dev/null | grep -qiE "error|unknown parameter|badly formed|invalid" && exit 1 || exit 0'`
- Parametrische Optionen (`fruit:…`) prüft `testparm` gar nicht – erst `smbd` beim Laden des VFS-Moduls
- `default()` verschluckt Tippfehler (`shares.read_only | default(false)` → immer false!) → `default` nur für wirklich optionale, ungefährliche Werte; sonst `mandatory`. Datenfehler (`readonly`) fängt erst eine Eingabe-Validierung (Lektion 5)
- Antwort F3: `name`, `path`, `valid_users` → mandatory; `read_only` → default(false)

## Lektion 5 – Rollen

```
roles/<rolle>/
├── defaults/main.yml        # Defaults (schwächste Precedence)
├── tasks/main.yml           # Liste von Tasks (ohne Play-Rahmen)
├── handlers/main.yml
├── templates/  files/
├── vars/main.yml            # interne Konstanten (hohe Precedence, selten)
└── meta/argument_specs.yml  # Schema der Eingaben, automatisch geprüft
```
- Variablen mit Rollenpräfix (`samba_*`)
- Benutzung: `roles: [base, samba]` im Play; `roles_path = roles` in `ansible.cfg`
- **Refactoring-Test**: nach Umbau muss der Lauf `changed=0` zeigen → gleiche Technik wie später die Brownfield-Übernahme

### Aufgabe
- [ ] Rolle `base` (Pakete, User, motd-Template, sshd + Handler; Defaults `base_packages`, `base_user`)
- [ ] Rolle `samba` (Paket, Verzeichnisse, Template, Handler; Defaults `samba_hosts_allow`, `samba_shares: []`)
- [ ] `roles/samba/meta/argument_specs.yml` (name/path/valid_users required, read_only bool default false)
- [ ] `playbooks/lab.yml` → nur `roles: [base, samba]`
- [ ] `--check --diff`, Lauf

Fragen:
1. Erster Lauf nach Umbau – was erwartest du, warum ist das die Brownfield-Technik?
2. Echte `samba_shares`: Rollen-Defaults oder `group_vars`? Warum?
3. `readonly: true` statt `read_only` – was passiert jetzt?

### Erkenntnisse Lektion 5
- Ordnernamen sind fest: `handlers/` (nicht `handler/`)
- `argument_specs` fängt Datenfehler (`readonly` statt `read_only`) vor dem ersten Task ab
- Refactoring-Beweis: `--check` ohne Änderungen = Code beschreibt denselben Zustand
- `defaults/` = für jeden Nutzer der Rolle sinnvoll (z. B. `samba_shares: []`); eigene Werte ins Inventory
- Keine Defaults für Werte, die still falsch/gefährlich wären (Username) → `required: true`
- `base_user: kneidl` in `group_vars/all`, Shares verweisen mit `"{{ base_user }}"`
- GECOS-Feld (`user.comment`) darf keinen `:` enthalten (Trennzeichen in `/etc/passwd`)
- `user`-Modul kann nicht umbenennen → alten User `state: absent` oder Host neu bauen

## Lektion 6 – Vault

- `ansible-vault create|edit|view|encrypt|encrypt_string`
- Passwortdatei `.vault-password` (nicht in Git, im Passwortmanager sichern), `vault_password_file` in `ansible.cfg`
- Muster: `group_vars/all/vars.yml` (Klartext, `x: "{{ vault_x }}"`) + `group_vars/all/vault.yml` (verschlüsselt, `vault_x`)
- `no_log: true` an Tasks mit Secrets; in `argument_specs` Option mit `no_log: true`

### Aufgabe
- [ ] `.vault-password` erzeugen, `.gitignore`, `ansible.cfg`
- [ ] `group_vars/all.yml` → `group_vars/all/vars.yml` + `vault.yml` (`vault_samba_password`)
- [ ] Rolle samba: Task A `pdbedit -L -u` (register, nie changed, nie failed), Task B `smbpasswd -s -a` mit `stdin`, nur wenn A „fehlt“, `no_log`
- [ ] `argument_specs`: `samba_password` str, required, no_log
- [ ] Läufe + `pdbedit -L` + `cat vault.yml`

Fragen:
1. Warum Indirektion `samba_password: "{{ vault_samba_password }}"`?
2. Ohne `no_log` mit `-v`: wo taucht das Passwort auf?
3. Passwort im Vault ändern – wird Samba aktualisiert? Warum nicht, welche Optionen (Trade-offs)?
