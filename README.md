<div align="center">

# 🗄️ borgmatic Heimserver-Backup

**Verschlüsselte, deduplizierte Backups für Immich, Paperless-ngx und Jellyfin.**
**Ziel ist eine Hetzner Storage Box, Benachrichtigungen kommen über Discord.**

[![borgmatic](https://img.shields.io/badge/borgmatic-2.x-00A0B0?style=flat-square)](https://torsion.org/borgmatic/)
[![BorgBackup](https://img.shields.io/badge/BorgBackup-repokey--blake2-4B8BBE?style=flat-square)](https://www.borgbackup.org/)
[![Hetzner](https://img.shields.io/badge/Ziel-Hetzner_Storage_Box-D50C2D?style=flat-square&logo=hetzner&logoColor=white)](https://www.hetzner.com/storage/storage-box/)
[![Discord](https://img.shields.io/badge/Benachrichtigung-Discord-5865F2?style=flat-square&logo=discord&logoColor=white)](https://github.com/caronc/apprise)

</div>

---

## ✨ Auf einen Blick

```mermaid
flowchart LR
    subgraph Heimserver
        I["📷 Immich"]
        P["📄 Paperless-ngx"]
        J["🎬 Jellyfin"]
    end

    I & P & J --> B{{"borgmatic"}}
    B -- "SSH :23 · verschlüsselt · zstd" --> S[("☁️ Hetzner Storage Box")]
    B -- "Apprise" --> D["💬 Discord"]
```

- 🧩 **Modular:** Eine gemeinsame Basis und pro App eine kleine Datei.
- 🛡️ **Abgesichert:** Ein Hook prüft vor jedem Backup, ob die Daten stimmen.
- 🔔 **Transparent:** Nach jedem Lauf kommt eine Nachricht mit ✅ oder ❌ auf Discord.

## 📦 Was gesichert wird

| | App | Quelle | Vor dem Backup |
| :-: | --- | --- | --- |
| 📷 | **Immich** | `~/immich/library` | Prüft, ob ein DB-Dump (`*.sql.gz`) existiert, der höchstens 2 Tage alt ist. Thumbnails und transkodierte Videos werden ausgelassen. |
| 📄 | **Paperless-ngx** | `~/paperless/export` | Führt `document_exporter` im Container aus und bricht ab, wenn der Export leer ist. |
| 🎬 | **Jellyfin** | `/mnt/samsungssd/Jellyfin` | Nichts. `auto,zstd` überspringt Medien, die schon komprimiert sind. |

Alle Apps teilen sich ein Repository.
Die Archive sind per Präfix getrennt (`immich-*`, `paperless-*`, `jellyfin-*`).
Dadurch laufen Aufbewahrung und Prüfungen für jede App einzeln.

## ⚙️ Gemeinsame Einstellungen

<table>
<tr>
<td valign="top">

**🗓️ Aufbewahrung**

| Zeitraum | Archive |
| --- | :-: |
| Täglich | 5 |
| Wöchentlich | 4 |
| Monatlich | 6 |

</td>
<td valign="top">

**🔍 Prüfungen**

| Check | Intervall |
| --- | :-: |
| Repository | alle 2 Wochen |
| Archive | monatlich |

</td>
<td valign="top">

**🗜️ Speicherung**

| Option | Wert |
| --- | :-: |
| Kompression | `zstd` |
| Checkpoint | alle 30 min |

</td>
</tr>
</table>

## 🗂️ Aufbau

```text
.
├── borgmatic/
│   └── common.yaml      # Basis: Repository, Verschlüsselung, Retention, Checks, Discord
└── borgmatic.d/
    ├── immich.yaml      # Jede App bindet common.yaml per `<<: !include` ein
    ├── jellyfin.yaml
    └── paperless.yaml
```

Jede App-Datei setzt nur, was von der Basis abweicht.
Die Konstante `app` erscheint im Titel der Discord-Nachricht.

## 🚀 Einrichtung

> [!NOTE]
> Die Pfade sind auf meinen Server zugeschnitten.
> Für ein eigenes Setup Repository, Benutzer und Quellpfade anpassen.

**Voraussetzungen:** borgmatic 2.x, BorgBackup, Apprise, Docker (für Paperless) und eine Hetzner Storage Box mit SSH-Zugang.

### 1. Dateien kopieren

```sh
mkdir -p ~/.config/borgmatic ~/.config/borgmatic.d
cp borgmatic/common.yaml ~/.config/borgmatic/
cp borgmatic.d/*.yaml ~/.config/borgmatic.d/
```

### 2. Repository eintragen

In `~/.config/borgmatic/common.yaml` steht der Platzhalter `<STORAGEBOX_USER>`.
Ersetze ihn durch den Benutzer der Storage Box oder des Sub-Accounts, z. B. `u123456-sub1`.

Den Benutzer findest du in der Hetzner Console bei deiner Storage Box.
Den Repository-Namen `homeserver-borg` kannst du auch ändern.

### 3. Secrets anlegen

```sh
# Passphrase des Borg-Repositorys
echo 'meine-passphrase' > ~/.config/borgmatic/passphrase

# Discord-Webhook im Apprise-Format
echo 'discord://webhook_id/webhook_token' > ~/.config/borgmatic/discord_url

chmod 600 ~/.config/borgmatic/passphrase ~/.config/borgmatic/discord_url
```

### 4. SSH-Key hinterlegen

Leg den privaten Key unter `~/.ssh/storagebox` ab.
Den öffentlichen Key trägst du in der Storage Box ein.

### 5. Repository anlegen und prüfen

```sh
borgmatic repo-create --encryption repokey-blake2
borgmatic config validate
```

> [!WARNING]
> Sichere die Passphrase und den Repo-Key (`borg key export`) an einem zweiten Ort.
> Ohne beide sind die Backups nicht lesbar.

## 🛠️ Nutzung

```sh
# Alle Apps sichern, aufräumen und prüfen
borgmatic --verbosity 1 --list --stats

# Nur eine App
borgmatic -c ~/.config/borgmatic.d/immich.yaml --verbosity 1

# Archive anzeigen
borgmatic list
```

Für ein automatisches Backup eignet sich der [systemd-Timer aus der borgmatic-Doku](https://torsion.org/borgmatic/docs/how-to/set-up-backups/#autopilot) oder ein Cronjob.

## ♻️ Wiederherstellung

```sh
borgmatic extract --archive immich-2026-01-01_03-00 --destination /tmp/restore
```

---

<div align="center">
<sub>Gebaut mit <a href="https://torsion.org/borgmatic/">borgmatic</a>, <a href="https://www.borgbackup.org/">BorgBackup</a> und <a href="https://claude.com/claude-code"><img src="https://cdn.simpleicons.org/claude/D97757" alt="" height="12" align="center"> Claude</a></sub>
</div>
