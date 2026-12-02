# Workshop: Die Linux-Kommandozeile für den Arbeitsalltag

**Dozent:** Christian Imhorst | **Ort   :** Kloster Drübeck | **Datum :** 03.12.2026

### Vorbereitungen

Für den Workshop wird Ubuntu 26.04 als Server-Variante, inklusive OpenSSH-Server, in einer virtuellen Maschine (VM) installiert. Für die VM reichen **4096 MB (4 GB) Arbeitsspeicher (RAM)** mit **2 Prozessor-Kernen** und **25 GB Festplatte**.

Nach dem Neustart der virtuellen Maschine werden alle Updates installiert und für den SSH-Zugriff der entsprechende Dienst aktiviert:

```bash
# Alle Updates machen
sudo apt update && sudo apt full-upgrade -y
# SSH aktivieren und gleich starten
sudo systemctl enable ssh --now
# Prüfen ob der Dienst läuft
sudo systemctl status ssh
# Anschließend die VM herunterfahren
sudo shutdown -h now
```

### Konfiguration der Portweiterleitung in VirtualBox
Damit im Terminal über SSH auf die VM zugegriffen werden kann, muss in VirtualBox der SSH-Port (22) auf einen freien Port des Host-Computers weitergeleitet werden. Wenn die VM ausgeschaltet ist, wird dafür unter  **Einstellungen > Netzwerk > Adapter 1** (muss auf NAT stehen) **Portweiterleitung** geöffnet und eine neue Regel mit folgenden Werten hinzugefügt:

| Name | Protokoll | Host-IP | Host-Port | Gast-IP | Gast-Port |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SSH | TCP | 127.0.0.1 | 2222 | (leer) | 22 |

**Hinweis:** Die Host-IP kann leer bleiben oder auf 127.0.0.1 gesetzt werden, um den Zugriff auf den lokalen Host zu beschränken. Der Host-Port (hier 2222) muss ein freier Port auf dem Computer sein.

Nachdem die VM wieder gestartet wurde, kann man sich im Terminal unter Windows oder Linux mit SSH zum Ubuntu-Gast verbinden:

```bash
ssh -p 2222 christian@localhost
```

Der Parameter `-p 2222` ist nur nötig, weil VirtualBox standardmäßig ein eigenes, vom Host-PC abgeschottetes Netzwerk benutzt. Wenn Gast und Host im selben Netzwerk sind oder **Virt-Manager** für die VM genutzt wird, benötigt man keine Port-Weiterleitung. Dann benutzt man einfach die IP-Adresse der Gast-VM, beispielsweise: `ssh christian@192.168.200.10` 

### Schlüssel erstellen für sicheren Zugriff
Da Passwörter erraten werden können, nutzt man sichere private Schlüssel, um sich mit dem Server zu verbinden. Für die Erstellung des Schlüssels wird der Befehl `ssh-keygen` benutzt. Die Option `-t` bestimmt den Verschlüsselungsalgorithmus, `-C` ist ein Kommentar und `-f` der Speicherort:

```bash
ssh-keygen -t ed25519 -C "christian@ubuntu01" -f ~/.ssh/id_ubuntu01
```

Das Passwort, das erstellt werden kann, ist optional. Lässt man es leer, kann man sich einfach ohne Passwort anmelden. Das ist in einer Testumgebung gut, in einer Produktivumgebung ist es aber besser und sicherer, den privaten Schlüssel mit einem Passwort zu entsperren. Dabei entstehen im eigenen Verzeichnis `~/.ssh` zwei neue Dateien:

* `id_ubuntu01` -- privater Schlüssel (bleibt lokal)
* `id_ubuntu01.pub` -- öffentlicher Schlüssel (wird übertragen)

Der öffentliche Schlüssel wird dann auf den Server übertragen:

```bash
ssh-copy-id -p 2222 -i ~/.ssh/id_ubuntu01.pub christian@localhost
```

Windows hat kein `ssh-copy-id`. Ist man aber mit dem Passwort auf dem Server angemeldet, kann der Inhalt der Datei `id_ubuntu01.pub` vom Host in die Datei `~/.ssh/authorized_keys` auf dem Gast **ubuntu01** mit einem Texteditor wie `nano` eingetragen werden.

Anschließend meldet man sich mit seinem privaten Schlüssel auf dem Ubuntu-Server an:

```bash
ssh -p 2222 -i ~/.ssh/id_ubuntu01 christian@localhost
```

Damit ist die Lernumgebung eingerichtet.

<div style="page-break-after: always;"></div>   

> **Keine VM? Kein Problem!** 
>
> Linux kostet keine Lizenzgebühren und hat keine hohen Hardware-Anforderungen. Es lässt sich textbasiert steuern und beliebig oft automatisiert klonen. Genau diese Vielfalt ist unser größter Vorteil: 
>
> 1. Verschiedene Linux-Versionen (Distributionen) kann man kostenfrei und ohne Account bei [Distrosea](https://distrosea.com/de/) testen. Für diesen Kurs (L|X|K)Ubuntu starten, das Terminal öffnen und da das Tastatur-Layout mit dem Befehl `setxkbmap de` auf deutsch umstellen.
>
> 2. Die [Google Cloud Shell](https://shell.cloud.google.com/) ist eine kostenlose, browserbasierte Linux-Shell-Umgebung (Ubuntu/Debian-basiert), die eine Kommandozeile auf der Google Cloud Platform ermöglicht. Voraussetzung ist ein Google-Account.
>
> 3. Eine weitere Möglichkeit sind GitHub Codespaces, eine cloudbasierte Entwicklungsumgebung, die von GitHub bereitgestellt wird. Für persönliche GitHub-Konten gibt es ein monatliches Gratis-Kontingent.
 

## 1. Navigation und Arbeiten im Dateisystem

```bash
 _______________________________________
/ The Linux philosophy is 'Laugh in     \
| the face of danger'. Oops. Wrong one. |
| 'Do it yourself'. Yes, that is it!    |
 \     --Linus Torvalds                 /
 ---------------------------------------
   \
    \
        .--.
       |o_o |
       |:_/ |
      //   \ \
     (|     | )
    /'\_   _/`\
    \___)=(___/

```

Auf einem Linux-Server ohne grafische Benutzeroberfläche (GUI) wird im **Terminal**, in der **Kommandozeile** (Command Line Interface, CLI) mit der **Shell** gearbeitet. In der Regel heißt die Shell **Bash** unter Linux, es gibt aber noch andere Shells, wie Zsh oder Fish und andere. Mit einem **Prompt** wie `christian@ubuntu01:~$` wartet die Kommandozeile auf eine Eingabe, also einen Befehl wie `pwd`, `whoami` oder `hostnamectl`:

```bash
christian@ubuntu01:~$ pwd         # Wo bin ich?
 /home/christian
christian@ubuntu01:~$ whoami      # Wer bin ich?
 christian
christian@ubuntu01:~$ hostnamectl # Was bin ich? (gekürzt)
 Static hostname: ubuntu01
       Icon name: computer-vm
         Chassis: vm 🖴
Operating System: Ubuntu 26.04.1 LTS              
          Kernel: Linux 7.0.0-44-generic
    Architecture: x86-64
```
Im weiteren Verlauf wird der Prompt nicht mehr gezeigt, sondern nur noch der jeweilige Befehl und eventuell noch, was er ausgibt.

### Kleine "Überlebensregeln" für die Kommandozeile

| Taste | Wirkung |
|---|---|
| **Tab** | automatisch vervollständigen |
| **↑ / ↓** | Frühere Befehle aus `history` |
| **Strg+A / Strg+E** | Cursor an Zeilenanfang / Zeilenende |
| **Strg+C** | Laufenden Befehl/Eingabe abbrechen |
| **Strg+D** | Löscht das Zeichen am Cursor |
| **Strg+K** | Löscht alles bis Zeilenende |
| **Strg+L** (oder `clear`) | Bildschirm leeren |
| **Strg+R apropos** | Sucht nach früherem Kommando |
| **Strg+U** | Zeile leeren |
| **Strg+Y** | fügt zuletzt gelöschten Text wieder ein |
| **Strg+Shift+C** | Text kopieren |
| **Strg+Shift+V** | wieder einfügen |
| **Alt+Backspace** | löscht ein Wort rückwärts |
| **Esc+.** | Das letzte Argument wieder einfügen |

Besonders praktisch ist **Tab**, weil es einem viel Tipparbeit erspart. Drückt man **Tab** zweimal, wird eine Liste mit allen möglichen Vervollständigungen angezeigt.

### Eine Tour durch Linux - Die Dateisystemstruktur
Im Gegensatz zu Windows besitzt Linux kein physisches Laufwerk wie `C:` als Basis für das Dateisystem. Stattdessen verwendet es ein logisches Dateisystem. An der Spitze der Dateisystemstruktur befindet sich `/`, das oft als **root** oder Wurzel bezeichnet wird. Wie bei einem Baum verzweigen sich die anderen Verzeichnisse von dieser Wurzel. Der Befehl, um diese Baumstruktur anzuzeigen heißt `tree`:

<div style="page-break-after: always;"></div>   

```bash
tree / -L1
/
├── bin -> usr/bin      # Verweis nach /usr/bin (Symlink)
├── boot                # Bootdateien und Kernel-Images
├── cdrom               # Möglicher Einhängepunkt für CD/DVD
├── dev                 # Gerätedateien
├── etc                 # Konfigurationsdateien des Systems
├── home                # Benutzerverzeichnisse 
├── lib -> usr/lib      # Bibliotheken (Symlink)
├── lib64 -> usr/lib64  # Bibliotheken (Symlink)
├── lost+found          # Dateisystem-Verzeichnis
├── media               # Wechselmedien wie USB-Sticks
├── mnt                 # manueller Einhängepunkt
├── opt                 # optionale Programme
├── proc                # Pseudo-Dateisystem Prozess-/Kernelinfos
├── root                # Home-Verzeichnis von root
├── run                 # enthält flüchtige Laufzeitdaten
├── sbin -> usr/sbin    # Verweis nach /usr/sbin usw. (Symlink)
├── snap                # Ubuntu-spezifisch für Snap-Anwendungen 
├── srv                 # Daten von Systemdiensten
├── sys                 # Pseudo-Dateisystem Prozess-/Kernelinfos
├── tmp                 # temporäre Dateien
├── usr                 # installierte Programme und Bibliotheken
└── var                 # veränderliche Daten, z.B. Logdateien
```

Um von der Kommandozeile aus durch das Dateisystem navigieren zu können, ist es wichtig, diese Verzeichnisse zu verstehen.

### Anatomie eines Befehls

Für die Navigation durch das Dateisystem, benötigen wir oft Befehle wie `cd` oder `ls`. Schauen wir uns das bei `ls` näher an:

```text
ls  -l   -a   /etc
│    │    │     └─ Argument (worauf?)
│    └────┴─────── Optionen (wie?) → kurz: -l, lang: --all
└───────────────── Befehl (was?)
```

Kurze Optionen lassen sich kombinieren: `ls -l -a` = `ls -la`. Lange Optionen beginnen mit zwei Strichen (`--all`).

<div style="page-break-after: always;"></div>   

### Basisbefehle

Weitere Befehle, die uns bei der Navigation durch das Dateisystem behilflich sind:

| Befehl | Bedeutung | Praxis-Beispiel |
| :--- | :--- | :--- |
| `pwd` | Zeigt das aktuelle Arbeitsverzeichnis an | `pwd` |
| `ls` | Listet alle Dateien (außer den versteckten) auf | `ls` |
| `ls -lah` | Listet alle Dateien inkl. versteckten (`.`) detailliert und in lesbarer Größe (`-h`) auf | `ls -lah ~` |
| `ll` | Ist ein Alias von `ls -alF` | `ll ~` |
| `cd <pfad>` | Wechselt das Verzeichnis (*change directory*) `cd -` springt zum letzten Verzeichnis zurück | `cd /var/log` |
| `df -h` | Zeigt freien Speicherplatz auf allen eingehängten Festplatten/Partitionen | `df -h` |
| `du -sh *` | Zeigt die Gesamtgröße aller Unterordner im aktuellen Verzeichnis | `du -sh /usr/bin/*` |
| `find <pfad> -name "<muster>"` | Sucht gezielt nach Dateien | `find . -name "*passwd*" 2> /dev/null` |
| `whereis` | Sucht nach Binärdateien | `whereis tar` |
| `which` | Liefert nur Binärdateien, die in der `PATH`-Variablen stehen | `which tar` |

<div style="page-break-after: always;"></div>   

### Verzeichnisse und Dateien anlegen und wieder löschen

Wenn wir schonmal da sind, wollen wir mit den Dateien und Verzeichnissen auch etwas machen:

| Befehl | Bedeutung | Praxis-Beispiel |
| :--- | :--- | :--- |
| `mkdir` | Legt ein Verzeichnis an (*make directory*)| `mkdir ~/daten` |
| `mkdir -p` | Legt ein Eltern-Verzeichnis an, falls sie fehlen | `mkdir -p daten/weitere/dateien` |
| `touch` | Eine leere Datei anlegen | `touch daten/datei.txt` |
| `echo` | Text auf der Kommandozeile ausgeben und mit `>` in eine Datei umleiten | `echo "Hallo" > daten/hallo.txt` |
| `cat` | Inhalt der Textdatei auslesen, mit `lolcat` bunt | `cat hallo.txt` |
| `cat` | Inhalt mit dem Umleitungs-Operator `>` in eine Textdatei schreiben, mit `>>` anhängen | `cat > hallo.txt` |
| `cp` | Eine Datei kopieren (*copy*) | `cp daten/datei.txt daten/weitere/kopie.txt` |
| `mv` | Eine Datei verschieben oder umbenennen (*move*) | `mv daten/datei.txt daten/meine_datei.txt` |
| `rmdir` | Verzeichnisse löschen, wenn sie leer sind (*remove directory*) | `rmdir daten/weitere/dateien` |
| `rm` | Datei löschen, `-i` fragt nach, `-r` löscht Dateien rekursiv inkl. Verzeichnis, `-f` löscht ohne Gnade | `rm -rf ~/daten` | 

Der Befehl `rm` kann sehr gefährlich sein, besonders als `rm -rf`, weil er ohne nachzufragen alles löscht. Es gibt keinen Papierkorb und Fehler sind teuer. Kein `rm -rf` ohne gründliche Prüfung! Besser ist es, interaktiv zu löschen, und mit `rm -i` nachfragen lassen, ob gelöscht werden soll. Ein falsch gesetztes Leerzeichen wie in `rm -rf /home/christian/ daten/meine_datei.txt`, würde das ganze Home-Verzeichnis unwiederbringlich löschen.

**Tipp:** Vor dem `rm` immer mit `ls` und demselben Muster an Argumenten und Optionen prüfen: Mit `ls -rf /home/christian/ daten/meine_datei.txt` werden alle Verzeichnisse und Dateien angezeigt, die ein `rm -rf` löschen würde:

```bash
ls -rf /home/christian/ daten/meine_datei.txt
 daten/meine_datei.txt

/home/christian/:
 daten  .bash_logout  .bashrc  .ssh  .cache  .bash_history  .profile
```

### Hilfe bekommen

Nahezu alle Befehle, Anwendungen und Dienstprogramme unter Linux haben eigene Hilfedateien.

| Befehl | Bedeutung | Beispiel |
| :--- | :--- | :--- |
| `befehl --help` | Kurzübersicht der Optionen | `ls --help` |
| `less` | Seitenweisen Anzeigen von Textdateien bzw. Hilfedateien | `ls --help \| less` |
| `man befehl` | Ausführliche Handbuchseite (Beenden mit **q**, Durchsuchen mit **/**) | `man grep` |
| `type befehl` | Ist es ein Programm, Alias oder Shell-Builtin? | `type cd` |
| `which befehl` | Wo liegt das Programm? | `which ls` |
| `apropos stichwort` | Handbuchseiten nach Stichwort suchen | `apropos copy` |

Die Doppelstriche `--` stehen vor Optionen, die aus einem ganzen Wort bestehen `--help` und ein einfacher Strich, wenn die Option nur aus dem ersten Buchstaben besteht `-h`.

Ruft man die Handbuchseiten mit `man` auf, kann man sie mit `/Suchbegriff` durchsuchen. Mit `n` sucht man weiter und mit `N` rückwärts. Mit `q` schließt man die Manpage.

### Filtern mit `grep`

Auf der Kommandozeile sucht man oft nach Schlüsselwörtern, dabei hilft der Befehl `grep`. Der Befehl wird auch häufig eingesetzt, wenn die Ausgabe des einen Befehls über die Pipeline `|` mit `grep` nach bestimmten Begriffen durchsucht werden soll.

| Bedeutung | Beispiel |
| :--- | :--- |
| Einen gesuchten Befehl aus `history` mit `grep` filtern | `history` &#124; `grep cd` |
| Groß-/Kleinschreibung ignorieren | `history` &#124; `grep -i hallo` |
| Mehrere Muster mit erweitertem Regex (`-E`) | `history` &#124; `grep -E -i 'find`&#124;`which`&#124;`whereis'` |
| Anzahl der Treffer zählen | `history` &#124; `grep cat` &#124; `wc -l` |
| Nur die ersten 3 Treffer anzeigen | `history` &#124; `grep "git"` &#124; `head -3` |
| Suchen in einer Datei. **Useless use of cat**, weil `grep` die Datei selbst öffnen kann | `cat /var/log/syslog ` &#124; `grep -i "error"` |
| **Besser**: Datei direkt als Argument für die Suche mitgeben | `grep -i "error" /var/log/syslog` |
| Rekursive Suche in einem Verzeichnisbaum | `grep -r "Spock" trekki/` *) |

*) Um nach Zitaten von Mr. Spock zu suchen, werden ein paar Dateien mit Zitaten aus Star Trek benötigt. Das ist mit wenigen Zeilen schnell erledigt:

```bash
sudo apt install -y fortunes
mkdir trekki
for i in {1..10}; do fortune startrek > trekki/dateiname$i.txt; done
```

## 2. Benutzer und Rechteverwaltung

```bash
 ________________________________________
/ Linux is user friendly. It is just     \
| very picky about who its friends are.  |
\    -- Anonymous, Usenet                /
 ----------------------------------------
     \
      \
          oO)-.                       .-(Oo
         /__  _\                     /_  __\
         \  \(  |     ()~()         |  )/  /
          \__|\ |    (-___-)        | /|__/
          '  '--'    ==`-'==        '--'  '

```
Um unter Linux Dateien und Verzeichnisse vor unbefugtem Zugriff oder Verfälschung zu schützen, werden nur ausgewählten Benutzerinnen und Benutzern die Rechte zum Lesen, Schreiben (d.h. Verändern) oder Ausführen von Dateien gewährt. Man kann
für jede Datei und jedes Verzeichnis den Berechtigungsstatus für die Eigentümerin der Datei, für bestimmte Benutzergruppen und für alle anderen festlegen. Für ein Mehrbenutzer-Betriebssystem, das unternehmensweit arbeitet, eine unbedingte Notwendigkeit.

### Verschiedene Arten von Benutzern
Der Benutzer *root* ist in Linux allmächtig und darf im System im Prinzip alles machen. Andere dagegen sind in ihrer
"Bewegungsfreiheit" eingeschränkt. Diese anderen Benutzer werden normalerweise in Gruppen zusammengefasst, in
denen alle im Allgemeinen eine ähnliche Funktion haben:

| Befehl | Bedeutung | Beispiel |
| :--- | :--- | :--- |
| `id` | Informationen über Benutzer und Gruppen | `id root` |
| `groups` | Gruppenmitgliedschaft eines Benutzers | `groups root` |

<div style="page-break-after: always;"></div>   

Unter Linux gehört jeder Prozess und jede Datei einem Benutzer und einer Gruppe. Der Kernel entscheidet bei jedem Zugriff anhand von Zahlen (UID/GID), nicht anhand von Namen.

| Kontotyp | UID-Bereich (Ubuntu) | Beispiele | Anmeldung |
|---|---|---|---|
| **root** | 0 | `root` | Kann deaktiviert sein: `sudo` |
| **Systembenutzer** | 1–999 | `daemon`, `syslog`, `www-data` | Dienstkonten ohne Anmeldung. Shell ist `/usr/sbin/nologin` |
| **Normale Benutzer** | ab 1000 | `christian` | Ja |
| **nobody** | 65534 | `nobody` | Platzhalter ohne Rechte |

<div style="page-break-after: always;"></div>   

Der Benutzer `christian` ist in den folgenden Gruppen:

| Gruppe | Zweck |
|--------|-------|
| `christian` | Persönliche Hauptgruppe (wird beim Anlegen des Benutzers automatisch erstellt) |
| `adm` | Lesezugriff auf System-Logs in `/var/log` |
| `cdrom` | Zugriff auf CD/DVD-Laufwerke |
| `sudo` | **Wichtigste Gruppe** – erlaubt die Ausführung von Befehlen mit `sudo` (root-Rechte) |
| `dip` | „Dial-up IP" – historisch für Modem-Verbindungen, heute weitgehend überflüssig |
| `plugdev` | Zugriff auf USB-Sticks, externe Festplatten und andere Wechseldatenträger |
| `users` | Allgemeine Gruppe für reguläre Benutzer (GID 100), wenig praktische Bedeutung |
| `lxd` | Zugriff auf **LXD-Container** (Linux-Container, ähnlich Docker) – wird bei der Installation von LXD automatisch hinzugefügt |

<div style="page-break-after: always;"></div>   

### Wichtige Dateien

Die Informationen über Benutzer-IDs befinden sich in diesen Dateien:

| Datei | Inhalt | Lesbar für | Hinweis |
|---|---|---|---|
| `/etc/passwd` | Benutzerkonten (Name, UID, GID, Home, Shell) | alle | Stehen **keine** Passwörter mehr drin |
| `/etc/shadow` | Passwort-Hashes, Ablaufdaten | nur root (und Gruppe `shadow`) | Nie aus- oder weitergeben. |
| `/etc/group` | Gruppen und ihre Mitglieder | alle | |
| `/etc/sudoers`, `/etc/sudoers.d/` | Wer darf was als wer ausführen | nur root | **Nie mit einem normalen Editor ändern**, immer `visudo` (prüft die Syntax) |

In der Datei `/etc/sudoers` kann man mit `visudo` bestimmte Benutzer oder auch Gruppen (`%admin` statt `christian`) für bestimmte Befehle berechtigen, entspricht aber nicht *Best-Practice*:

```bash
# Allow user christian to update
christian ALL=(root) NOPASSWD: /usr/bin/apt update, /usr/bin/apt upgrade
```

### Berechtigungen setzen

Jeder Datei muss eine bestimmte Berechtigungsstufe zugewiesen werden. Die drei Berechtigungsstufen sind:

| Symbol | Wert | Bei **Dateien** | Bei **Verzeichnissen** |
|---|---|---|---|
| `r` | 4 | Lesen | Inhalte auflisten |
| `w` | 2 | Schreiben | Anlegen, Umbenennen, Löschen (mit `x`) |
| `x` | 1 | Ausführen | Betreten und Zugreifen |

Berechtigt werden Benutzer und Gruppen auf Dateien und Verzeichnisse. Schauen wir uns das mit `ls` einmal näher an:

```bash
ls -ld ~
drwxr-x--- 6 christian christian 4096 Nov 28 22:00 /home/christian 
| |  |  |  
│ │  │  └─────── Andere   (others, "o"): alle übrigen Benutzer
│ │  └────────── Gruppe   (group,  "g")
│ └───────────── Besitzer (user, "u")
└─────────────── Typ: - Datei, d Verzeichnis, l Link
```

1. **Löschen einer Datei hängt am Verzeichnis, nicht an der Datei.** Wer in einem Verzeichnis schreiben darf (`w` + `x`), kann dort Dateien löschen, auch fremde.
2. **Ohne `x` auf einem Verzeichnis kommt man nicht hinein**, auch wenn die Datei selbst `rw-` hat. Jedes Verzeichnis **auf dem Weg** (der *Zugriffsweg*) braucht `x`.
3. **Skripte brauchen `x`**, um direkt gestartet zu werden. Ohne `x` hilft `bash skript.sh` (dafür genügt `r`).

**Numerische Darstellung:** Pro Gruppe addiert man r=4, w=2, x=1 und wenn er es nicht darf 0.

| Beispiel | Rechnung | Zahl | Symbolisch |
|---|---|---|---|
| Lesen + Schreiben | 4+2 | 6 | `rw-` |
| Lesen + Ausführen | 4+1 | 5 | `r-x` |
| Alles | 4+2+1 | 7 | `rwx` |
| Nichts | 0 | 0 | `---` |

| Modus | Symbolisch | Typischer Einsatz |
|---|---|---|
| `644` | `rw-r--r--` | Normale Datei (Standard bei `umask 022`) |
| `600` | `rw-------` | Privat: Schlüssel, Zugangsdaten |
| `755` | `rwxr-xr-x` | Skripte/Programme, Verzeichnisse (offen) |
| `750` | `rwxr-x---` | Skripte/Verzeichnisse nur für Besitzer und Gruppe |
| `700` | `rwx------` | Privates Verzeichnis (`~/.ssh`) |
| `777` | `rwxrwxrwx` | **Nicht verwenden.** Jeder darf alles ändern |

Linux selbst weist Dateien (666) und Verzeichnissen (777) automatisch Basisberechtigungen zu. Da man das aus Sicherheitsgründen nicht möchte, werden sie mit `umask` (Maske für die Erzeugung von Benutzerdateien) geändert:

| Neue Dateien | Neue Verzeichnisse | Berechtigungen |
|---|---|---|
| `666` | `777` | Linux Basisberechtigungen |
| <span style="margin-left:-0.6em">`-022`</span> | <span style="margin-left:-0.6em">`-022`</span>  | `umask` |
| `644` | `755` | Aktuelle Berechtigung |

Der `umask`-Wert ist nicht universell für alle Benutzer auf einem System und kann in der Datei  `.profile` für die eigenen
Dateien und Verzeichnisse festlegt werden. Um den aktuellen Wert zu sehen, gibt man einfach den Befehl `umask` ein.

Um eine neue Berechtigung zu setzen benutzt man den Befehl `chmod`, also *change mode*:

```bash
touch meins.txt
ls -l meins.txt
 -rw-rw-r-- 1 christian christian 0 Nov 29 12:33 meins.txt
chmod -v 600 meins.txt 
 mode of 'meins.txt' changed from 0664 (rw-rw-r--) to 0600 (rw-------)
ls -l meins.txt 
 -rw------- 1 christian christian 0 Nov 29 12:33 meins.txt
```

### Berechtigungen mit UGO ändern

Die numerische Methode ist die üblichste zum Ändern der Berechtigungen, manche finden die symbolische Methode mit UGO intuitiver. 

| Symbol | Bedeutung |
|--------|-----------|
| `u` | User (Eigentümer) |
| `g` | Group |
| `o` | Others |
| `a` | **all** – gleichbedeutend mit `ugo` |

Beide Vorgehensweisen funktionieren gleichermaßen gut. Wobei die symbolische etwas mehr kann.

Die UGO-Syntax ist ziemlich einfach. Nach `chmod` folgt ein `u` für den Eigentümer, `g` für die Gruppe, `o` für die anderen Benutzer oder `a` für alles, je nachdem, wen man wie berechtigen will, gefolgt von einem der drei Operatoren:

| Symbol | Bedeutung |
|--------|-----------|
| - | Entfernt eine Berechtigung |
| + | Fügt eine Berechtigung hinzu |
| = | Setzt eine Berechtigung |

Nach dem Operator folgt die Berechtigung (rwx) und schließlich der Name der Datei oder des Verzeichnisses:

```bash
umask 007
mkdir -p workshop/{dir1,dir2}
touch  workshop/{dir1,dir2}/datei
ls -lR workshop/
# Jetzt zur Besonderheit der UGO-Syntax
chmod -vR a+X workshop/
```
Das `a` steht für alles, das große `X` ist bedingt: "Gib Execute-Berechtigung, außer es ist eine normale Datei, die noch nicht ausführbar ist."

Ein kleines `x` dagegen wäre hier bedingungslos: "Gib Execute-Berechtigung, egal was die `umask` sagt." Z. B. wie hier mit den Schreibrechten (`w`):

```bash
chmod -vR a+w workshop/
 mode of 'workshop/' changed from 0771 (rwxrwx--x) to 0773 (rwxrwx-wx)
 mode of 'workshop/dir2' changed from 0771 (rwxrwx--x) to 0773 (rwxrwx-wx)
 mode of 'workshop/dir2/datei' changed from 0660 (rw-rw----) to 0662 (rw-rw--w-)
 mode of 'workshop/dir1' changed from 0771 (rwxrwx--x) to 0773 (rwxrwx-wx)
 mode of 'workshop/dir1/datei' changed from 0660 (rw-rw----) to 0662 (rw-rw--w-)
```

Die Besitzer und Gruppen von Dateien werden mit `chgrp`, *change group*, bzw. `chown`, *change owner* geändert, wobei `chown` auch beides gleichzeitig kann.

```bash
sudo chown -v root:adm workshop/dir1/datei 
 changed ownership of 'workshop/dir1/datei' from christian:christian to root:adm
```

<div style="page-break-after: always;"></div>   

### Spezielle Berechtigungen

Zusätzlich zu den drei allgemeinen Berechtigungen rwx besitzt Linux drei spezielle Berechtigungen, die etwas komplizierter sind. Diese besonderen Berechtigungen sind das Setzen der Benutzer-ID (oder SUID), das Setzen der Gruppen-ID (SGID) und das Sticky Bit. Das SUID-Bit sagt bspw., dass jeder Benutzer die Datei mit den Berechtigungen des Eigentümers ausführen darf, diese Rechte aber nicht über die Benutzung dieser Datei hinausgehen. Um das SUID-Bit zu setzen, gibt man eine 4 vor den normalen Berechtigungen an: `chmod 4644 datei`. Für Gruppenberechtigungen eine 2 für das SGID-Bit: `chmod 2644 dateiname`.

```bash
ls -l /usr/bin/sudo
 -rwsr-xr-x 1 root root 1090848 Aug 27 08:15 /usr/bin/sudo
```

In der ersten Gruppe der Berechtigungen (der für den Eigentümer) sieht man ein `s` anstelle eines `x`. Das ist die Art und Weise, wie Linux das gesetzte SUID-Bit repräsentiert. Jeder, der `sudo` benutzen darf, hat während er `sudo` benutzt, root-Rechte.

Der Sticky Bit ist ein Spezial-Erlaubnis-Bit, das nur auf Verzeichnissen sinnvoll ist. Es schränkt ein, wer Dateien darin löschen oder umbenennen darf:

```bash
ls -ld /tmp/
drwxrwxrwt 13 root root 260 Nov 29 13:21 /tmp/
```
Wegen `rwxrwxrwx` darf jeder Benutzer Dateien anlegen, aber wegen des Sticky Bits `t` darf jeder nur seine eigenen Dateien löschen.

## 3. Prozess und Systemverwaltung

```bash
 ____________________________________
/ Never trust a computer you cannot  \
| throw out a window.                |
\     -- Steve Wozniak               /
 -----------------------------------
   \
    \        .
     .---.  //
    Y|o o|Y// 
   /_(i=i)K/ 
   ~()~*~()~  
    (_)-(_)  
```

### Prozessverwaltung

Auf einem Linux-System laufen zu jedem Zeitpunkt Hunderte oder sogar Tausende Prozesse gleichzeitig. Ein Prozess
ist im Prinzip einfach ein Programm, das ausgeführt wird und Ressourcen benutzt.

| Begriff | Bedeutung |
|---|---|
| **PID** | Prozess-ID. Eindeutige Nummer eines laufenden Prozesses |
| **PPID** | PID des **Elternprozesses** (Parent). Jeder Prozess wird von einem anderen gestartet. Die Shell ist z.B. der Elternprozess der Befehle |
| **Besitzer (User)** | Benutzer, unter dessen Rechten der Prozess läuft (Ein Prozess darf nur, was sein Benutzer darf) |
| **Vordergrund** | Der Prozess belegt das Terminal. Die Shell wartet, bis er fertig ist |
| **Hintergrund** | Der Prozess läuft, die Shell gibt sofort den Prompt zurück (`befehl &`) |
| **Job** | Bezeichnung der Shell für einen von ihr gestarteten Prozess (`[1]`, `[2]`, ...), nur innerhalb dieser Shell gültig |
| **Daemon / Dienst** | Hintergrundprozess ohne Terminal, z. B. `sshd` |

Der Befehl `ps` zeigt die aktiven Prozesse:

```bash
ps
   PID  TTY      TIME     CMD
   1401 pts/0    00:00:00 bash
   1575 pts/0    00:00:00 ps
```

Der Linux-Kernel weist allen Prozessen nacheinander bei ihrer Entstehung eine eindeutige PID zu. Arbeitet man mit Prozessen in Linux, muss man oft deren Prozess-ID angeben, weshalb es wichtiger ist, auf die Prozess-ID als auf den Namen des Prozesses zu achten. Für sich allein liefert der Befehl ps gar nicht so viele Informationen, man sieht gerade mal, dass die Bash geöffnet ist und die PID in diesem Fall 1401 ist. Um mehr zu sehen, benötigt man zusätzliche Optionen. 

```bash
man ps
 ...
 Diese Version von ps akzeptiert verschiedene Arten von Optionen:

      1   UNIX-Optionen, die gruppiert sein können und denen ein Bindestrich vorangestellt werden darf.
      2   BSD-Optionen, die gruppiert sein können und denen kein Bindestrich vorangestellt werden muss.
      3   Lange GNU-Optionen, denen zwei Bindestriche vorangestellt werden müssen.
```

Für die meisten Linux-Admins sind die BSD-Optionen ohne Bindestrich wie `ps aux` der erste Griff, die UNIX-Optionen `ps -ef` mit Bindestrich der zweite. Der zeigt dafür aber die Prozesshierarchien (PPID) an.

Der erste Prozess ist Systemd mit PID 1, der Elternprozess aller anderen:

```bash
ps -ef | head -n 2
 UID          PID    PPID  C STIME TTY          TIME CMD
 root           1       0  0 16:47 ?        00:00:03 /usr/lib/systemd/systemd --switched-root --system --deserialize=56
```

Einige PIDs weiter folgt der Prozess `sshd` mit der SSH-Verbindung zum Server:

```bash
 christi+    1400    1278  0 16:47 ?        00:00:01 sshd-session: christian@pts/0
 christi+    1401    1400  0 16:47 pts/0    00:00:00 -bash
 christi+    5868    1401  0 17:32 pts/0    00:00:00 sleep 600
 christi+    5872    1401  0 17:32 pts/0    00:00:00 ps -ef
```

Darunter weitere Prozesse, wobei die Bash vom SSH-Prozess erbt und Prozesse in der Bash wiederum von der Bash selbst.

Da `ps aux` und `ps -ef` sehr viele Prozesse anzeigen, meistens aber nur ein bestimmter Prozess gesucht wird, kann man die Ausgabe des Befehls nach  `grep` weiterleiten:

```bash
ps aux | grep sleep
 christi+    5868  0.0  0.2  17652  8128 pts/0    S    20:19   0:00 sleep 600
 christi+    8201  0.0  0.0   6716  2696 pts/0    S+   20:28   0:00 grep --color=auto sleep
```

Dabei taucht `grep` selbst auch in der Suche auf. Eine weitere Möglichkeit, Prozesse zu filtern, ist z.B. nach Prozessen eines bestimmten Benutzers zu suchen:

```bash
ps -U christian
    PID TTY          TIME CMD
   1283 ?        00:00:00 systemd
   1285 ?        00:00:00 (sd-pam)
   1400 ?        00:00:08 sshd-session
   1401 pts/0    00:00:00 bash
  19629 pts/0    00:00:00 sleep
  19689 pts/0    00:00:00 ps
```
Oder sortiert nach den drei größten Speicherfressern des Benutzers:

```bash
ps -U christian --format %cpu,%mem,cmd --sort -%mem | head -n 4
 %CPU %MEM CMD
  0.0  0.3 /usr/lib/systemd/systemd --user
  0.0  0.2 sleep 600
  0.1  0.2 sshd-session: christian@pts/0
```

### Mit top die ressourcenhungrigsten Prozesse finden

Eine andere Möglichkeit, Prozesse nach ihrem Ressourcenverbrauch zu sortieren, bietet `top`. Nach dem Start sortiert `top` die Prozesse mit der höchsten CPU-Last absteigend. Mit der Tastenkombination **Shift+M** wird der Prozess mit dem höchsten Arbeitsspeicherverbrauch angezeigt. Mit **Shift+P** wechselt man wieder zurück zur höchsten Prozessorlast.

Mit `htop` gibt es eine interaktive, moderne Weiterentwicklung von `top`, die wesentlich übersichtlicher ist. Dagegen ist `btop` die nächste Stufe: kein reiner Prozessviewer wie `htop`, sondern ein Ressourcen-Dashboard, das CPU, RAM, Disks, Netzwerk und Prozesse auf einem Bildschirm zeigt. 

<div style="page-break-after: always;"></div>   

### Prozesse im Hintergrund ausführen

Um Prozesse im Hintergrund auszuführen, hängt man am Ende des Befehls einfach ein `&` an. Das Ausführen eines Prozesses im Hintergrund bedeutet ganz einfach, dass er weiterläuft, aber dafür das Terminal nicht braucht. Das Terminal ist auf diese Weise frei für andere Aufgaben:

```bash
sleep 600 &
 [1] 19629
```

### Prozesse beenden

Problematische Prozesse, die als *Zombie-Prozess* eingefroren sind oder zu viele Ressourcen belegen, können mit `kill` beendet werden, nachdem man sie identifiziert hat. Prozesse werden mit **Signalen** gesteuert, weshalb der Name `kill` eher irreführend ist. Es **sendet ein Signal**, standardmäßig SIGTERM, um den Prozess normal zu beenden. Gebräuchliche Kill-Signale sind:

| Nr. | Name | Beschreibung |
|---|---|---|
| 1 | `SIGHUP` | Konfiguration neu laden, Dienste neu starten |
| 2 | `SIGINT` | Schwaches Kill-Signal, ohne Garantie |
| 15 | `SIGTERM` | Standard Kill-Signal, Prozess normal beenden |
| 9 | `SIGKILL` | Absolutes Kill-Signal. Zwingt den Prozess zu stoppen |

Erstellen wir einen Prozess und killen ihn anschließend:

```bash
while true; do logger -t heartbeat "tick $(date +%T)"; sleep 5; done &   
tail -f /var/log/syslog # Beenden mit Strg+c
# PID des Hintergrund-Prozesses herausfinden
jobs -l
fg %1 # Holt den 1. Job in den Vordergrund, bg zum Hintergrund
kill <PID>
```
<div style="page-break-after: always;"></div>   

**Wichtig bei SSH:** Hintergrundjobs gehören zur Shell-Sitzung. Bricht die SSH-Verbindung ab, erhält die Shell **SIGHUP** und beendet ihre Jobs, d.h. intensive Rechenoperationen werden abgebrochen. Abhilfe für lange Läufe:

```bash
nohup sleep 600 > /dev/null 2>&1 &
```

Der Befehl `nohup` ("no hangup") macht den Prozess gegenüber **SIGHUP** unempfindlich. Ohne Umleitung schreibt es die Ausgabe in `nohup.out`. Für ernsthaftes Arbeiten werden aber eher Terminal-Multiplexer wie `tmux` verwendet, bei dem die Sitzung nach einem Verbindungsabbruch weiterläuft:

```bash
tmux new -s heartbeat
# In tmux dann der Befehl, der länger läuft:
while true; do echo "tick $(date +%T)"; sleep 5; done
# Ctrl+B, loslassen, dann die Taste D drücken, um tmux wieder zu verlassen
exit
# Wieder mit SSH verbinden
tmux ls # zeigt bestehende tmux Sessions an
 heartbeat: 1 windows (created Sun Nov 29 22:21:45 2026)
# Mit attach die Verbindung wieder aufnehmen, der Prozess lief zwischenzeitlich weiter
tmux attach -t heartbeat
```

## Dienste starten und stoppen

Unter Linux ist ein Dienst eine Anwendung, die im Hintergrund läuft und darauf wartet, dass wir sie benutzen. Es gibt Dutzende Dienste, die bereits installiert sind. Andere werden zusammen mit Programmen installiert oder von Administratoren selbst geschrieben. Zuerst schauen wir uns an, wie wir Dienste unter Linux starten, stoppen und neu starten können.

### Grundbegriffe

| Begriff | Bedeutung |
|---|---|
| **systemd** | Init-System, Prozess mit PID 1. Startet und überwacht Dienste |
| **Unit** | Beschreibungsdatei für etwas, das systemd verwaltet. Typ steht in der Endung |
| **Service** (`.service`) | Ein Dienst/Programm (z. B. `sudo systemctl cat ssh.service`) |
| **Timer** (`.timer`) | Löst eine andere Unit (meist `.service`) zeitgesteuert aus. Ersatz für `cron` |
| **Target** (`.target`) | Gruppe von Units/Zielzustand (z. B. `multi-user.target`, `timers.target`) |
| **Socket**, **Mount**, **Path** | Weitere Unit-Typen |
| **journal** | Zentrales Log von systemd, Abfrage mit `journalctl` |

<div style="page-break-after: always;"></div>   

### Dienste verwalten mit `systemctl`

Befehle, die etwas **ändern**, brauchen Administratorrechte (`sudo`). Lesende Befehle (`status`, `is-active`, `list-units`) gehen ohne.

| Aufgabe | Befehl |
|---|---|
| Starten | `sudo systemctl start chrony` |
| Stoppen | `sudo systemctl stop chrony` |
| Neu starten (stoppen + starten) | `sudo systemctl restart chrony` |
| Alle Unit-Dateien neu einzulesen | `sudo systemctl daemon-reload` |
| Beim Boot aktivieren | `sudo systemctl enable chrony` |
| Aktivieren **und** sofort starten | `sudo systemctl enable --now chrony` |
| Deaktivieren **und** sofort stoppen | `sudo systemctl disable --now chrony` |
| Komplett sperren (auch manueller Start verhindert) | `sudo systemctl mask NAME` / `unmask NAME` |

Wobei man die Endung `.service` weglassen kann, dann ist `chrony` = `chrony.service`.

### Status lesen

Den Status eines Dienstes erfährt man mit `systemctl status <Dienst>`:

```text
systemctl status sshd
 ● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabled; preset: enabled)
     Active: active (running) since Sun 2026-11-29 09:12:03 CET; 13h ago
   Main PID: 842 (sshd)
      Tasks: 1 (limit: 9498)
     Memory: 5.1M
        CPU: 312ms
     CGroup: /system.slice/ssh.service
             └─842 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"

 Nov 29 09:12:03 ws-vm01 systemd[1]: Started ssh.service - OpenBSD Secure Shell server.
```

<div style="page-break-after: always;"></div>   

Schauen wir uns die einzelnen Zeilen der Ausgabe genauer an:

| Zeile | Bedeutung |
|---|---|
| `●` (Punkt) | grün = aktiv, rot = fehlgeschlagen, weiß/grau = inaktiv |
| `Loaded:` | Pfad der Unit-Datei, `enabled`/`disabled` = Start beim Boot |
| `Active:` | `active (running)`, `inactive (dead)`, `failed`, `activating`; dazu Zeitpunkt |
| `Main PID` | PID des Hauptprozesses (mit `ps -p PID` weiter untersuchbar) |
| `CGroup` | Alle Prozesse des Dienstes |
| Logzeilen darunter | Die letzten Zeilen aus dem Journal |

### Einen eigenen Dienst erstellen

Wie Dienste mit Systemd funktionieren, erklärt sich oft am besten, wenn man schonmal einen eigenen Dienst geschrieben hat. Um aus dem Heartbeat-Prozess einen eigenen Dienst zu erstellen, öffnen wir eine leere Unit-Datei mit einem Editor:

```bash
nano /etc/systemd/system/heartbeat.service
```

In dieser Datei beschreiben wir, was unseren Dienst ausmacht:

```ini
[Unit]
Description=Heartbeat tick every 5 seconds
After=network.target

[Service]
Type=simple
ExecStart=/bin/bash -c 'while true; do echo "tick $(/usr/bin/date +%%T)"; sleep 5; done'
Restart=on-failure

[Install]
WantedBy=multi-user.target   
```

Für eine Systemd-Unit muss das Prozentzeichen der Option bei `date` verdoppelt werden, andernfalls ersetzt `systemd` Zeichenfolgen, die mit `%` beginnen, beim Laden der Unit mit Werten, wie z.B. `%T` durch `/tmp`.

<div style="page-break-after: always;"></div>   

Service-Units wie unsere sind wie folgt aufgebaut:

| Abschnitt | Zweck |
|---|---|
| `[Unit]` | Beschreibung, Abhängigkeiten und Reihenfolge |
| `[Service]` | Wie der Prozess gestartet und überwacht wird |
| `[Install]` | Wann soll der Dienst beim Boot starten (`enable`) |

<br><br>

| Optionen in `[Unit]` | Bedeutung |
|---|---|
| `Description=` | Text für `status` und Listen |
| `After=` / `Before=` | **Reihenfolge** (erst nach XYZ starten). Erzwingt **nicht**, dass XYZ läuft |
| `Wants=` / `Requires=` | **Abhängigkeit** (`Wants`: weich, `Requires`: hart). Meist zusammen mit `After=` |
| `OnFailure=` | Unit, die bei Fehlschlag gestartet wird (z. B. Benachrichtigung) |

<br><br>

| Optionen in `[Service]` | Bedeutung |
|---|---|
| `Type=` | `simple`, gestartete Prozess *ist* der Dienst oder `oneshot` |
| `ExecStart=` | Befehl, den der Dienst startet |
| `Restart=` | `no` (Standard), `on-failure`, `always`  |

<br><br>

| Option in `[Install]` | Bedeutung |
|---|---|
| `WantedBy=` | `multi-user.target`, normaler Boot ohne GUI auf dem Server. Für Desktop wäre es `graphical.target` |

<div style="page-break-after: always;"></div>   

Prüfen wir, ob unsere Service-Datei in Ordnung ist, oder Fehler enthält:

```bash
sudo systemd-analyze verify --recursive-errors=no heartbeat.service
```

Ist alles in Ordnung, aktivieren wir den Service und starten ihn gleich. Anschließend wird die Unit-Dateien (nach jeder Änderung) neu eingelesen:

```bash
sudo systemctl enable heartbeat.service --now
 Created symlink '/etc/systemd/system/multi-user.target.wants/heartbeat.service' → '/etc/systemd/system/heartbeat.service'.
sudo systemctl daemon-reload
```

Diesen Dienst können wir jetzt mit `restart` neu starten, mit `stop` stoppen oder mit `disable` vollständig ausschalten. Davor schauen wir aber in die Log-Dateien:

### Logs lesen mit `journalctl`

| Aufgabe | Befehl |
|---|---|
| Log eines Dienstes | `journalctl -u NAME` |
| Nur die letzten 50 Zeilen | `journalctl -u NAME -n 50` |
| Live mitlesen (wie `tail -f`) | `journalctl -u NAME -f` |
| Seit dem letzten Boot | `journalctl -u NAME -b` |
| Zeitraum | `journalctl -u NAME --since "1 hour ago"` oder `--since today` |
| Nur Fehler und schlimmer | `journalctl -u NAME -p err` |
| Ohne Pager | `journalctl -u NAME --no-pager` |
| Eigene Benutzer-Dienste | `journalctl --user -u NAME` |

Das Journal darf man als normaler Benutzer nur lesen, wenn man in der Gruppe `adm` oder `systemd-journal` ist (sonst fehlen Einträge, mit Hinweis) oder `sudo` verwendet.

### User-Dienste (ohne root)

Jeder Benutzer hat eine eigene systemd-Instanz und kann eigene Dienste ganz ohne Administrator-Rechte im eigenen Home-Verzeichnis erstellen.

```bash
mkdir -p ~/.config/systemd/user
nano ~/.config/systemd/user/userbeat.service
```
Die wichtigste Änderung ist `WantedBy=default.target` im Abschnitt `[Install]`:

```ini
[Unit]
Description=Userbeat tack every 6 seconds

[Service]
Type=simple
ExecStart=/bin/bash -c 'while true; do echo "tack $(/usr/bin/date +%%T)"; sleep 6; done'
Restart=on-failure

[Install]
WantedBy=default.target
```
Dann ohne `sudo` den Dienst installieren:

```bash
systemctl --user enable userbeat --now
systemctl --user daemon-reload
journalctl --user -u userbeat
```
User-Dienste laufen nur **solange man angemeldet ist**. Sie starten bei Anmeldung und enden mit Abmeldung. Sollen die User-Dienste Dauerhaft ohne Anmeldung ausgeführt werden: `sudo loginctl enable-linger BENUTZER`. Dann starten sie beim Boot und laufen weiter.

| Hinweis | Erklärung |
|---|---|
| Alle Befehle mit `--user`, **ohne** `sudo` | Sonst verwaltet man die System-Instanz |
| `%h` in Unit-Dateien Pfad des Home-Verzeichnisses | z. B. `ExecStart=%h/bin/diagnose.sh` |
| Benutzer-Dienste laufen nur **solange man angemeldet ist** | Sie starten bei der ersten Anmeldung und enden mit der letzten Abmeldung |
| Dauerhaft ohne Anmeldung | `sudo loginctl enable-linger BENUTZER`. Dann starten sie beim Boot und laufen weiter |

### systemd-Timer -- ein Ersatz für `cron`

Cron ist ein Unix-Dienst, der Programme nach einem festgelegten Zeitplan automatisch startet. Zeitpläne stehen in sogenannten Crontab-Dateien und verwenden meist fünf Felder für Minute, Stunde, Tag des Monats, Monat und Wochentag.

Ein systemd-Timer löst eine **Service-Unit gleichen Namens** aus (`backup.timer` startet `backup.service`). Man schreibt also **zwei Dateien**: Service (was) und Timer (wann).

Für unseren Heartbeat-Dienst erstellen wir eine Timer-Unit unter `/etc/systemd/system/heartbeat.timer`:

```ini
[Unit]
Description=Systemdiagnose täglich um 07:00

[Timer]
OnCalendar=*-*-* 07:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

Das `[Install]` steht nur in der **Timer**-Datei. Die Service-Datei wird nicht aktiviert, der Timer startet sie.

**Kalender-Zeitpunkte (`OnCalendar=`)**, Format: `Wochentag Jahr-Monat-Tag Stunde:Minute:Sekunde`

| Ausdruck | Bedeutung |
|---|---|
| `daily`, `hourly`, `weekly`, `monthly` | Kurzformen (täglich 00:00, stündlich zur vollen Stunde, ...) |
| `*-*-* 07:00:00` | Täglich 07:00 |
| `Mon..Fri 07:00` | Montag bis Freitag um 07:00 |
| `Mon *-*-* 06:30` | Jeden Montag 06:30 |
| `*:0/15` | Alle 15 Minuten |
| `*-*-01 03:00` | Am Ersten jedes Monats um 03:00 |

Bevor man den Timer aktiviert, kann man die Zeitangabe überprüfen, ob alles richtig ist:

```bash
systemd-analyze calendar '*-*-* 07:00:00'
systemd-analyze calendar 'Mon..Fri 07:00' --iterations=3
```
Es können auch relative Zeitpunkte gewählt werden:

| Option | Bedeutung |
|---|---|
| `OnBootSec=5min` | 5 Minuten nach dem Systemstart |
| `OnStartupSec=` | Nach Start des systemd-Managers (bei Benutzer-Timern: nach Anmeldung) |
| `OnUnitActiveSec=1h` | 1 Stunde nach dem **letzten Start** des Service (wiederkehrend) |
| `OnUnitInactiveSec=` | Nach dem **Ende** des Service |
| `Persistent=true` | War der Rechner zur Zeit aus, wird der Lauf **nachgeholt**, sobald er wieder läuft (nur bei `OnCalendar=`). Das kann `cron` nicht |

Beispiel "5 Minuten nach dem Boot, danach stündlich": `OnBootSec=5min` plus `OnUnitActiveSec=1h`.

Anstatt der Service-Unit wird der Timer aktiviert, der dann den Service startet:

```bash
sudo systemctl enable --now heartbeat.timer
sudo systemctl daemon-reload
systemctl list-timers --all
```

Für eigene Timer muss man kein root sein. Wie bei den Service-Units kann man auch eigene Timer-Dateien unter `~/.config/systemd/user/` erstellen.

### Einen Dienst sperren

Mit `systemctl mask` wird ein Dienst dauerhaft deaktiviert, indem seine Konfigurationsdatei mit einer symbolischen Verknüpfung auf `/dev/null` verknüpft wird. 

```bash
sudo systemctl mask --now avahi-daemon.service avahi-daemon.socket
systemctl is-enabled avahi-daemon
sudo systemctl start avahi-daemon
```

Dies verhindert, dass der Dienst manuell, automatisch beim Booten oder durch Abhängigkeiten anderer Dienste gestartet werden kann. Im Gegensatz zu `disable` wird jeder Startversuch des Dienstes blockiert. Um den Dienst wieder nutzbar zu machen, muss die Sperre mit `systemctl unmask` explizit aufgehoben werden. 

## 4. Einführung in einfache Shell-Skripte zur Automatisierung

```bash
 _____________________________________
/ Do one thing and do it well.         \
\ -- KISS (Keep It Simple and Stupid)  /
 --------------------------------------
   \        
    \        \
     \       _\^
      \    _- oo\
           \---- \______
                 \       )\
                ||-----||  \
                ||     ||

```

Als Linux-Admin muss man häufig Aufgaben automatisieren, manchmal sogar mit mehreren Tools. Das lässt sich am effizientesten mit kurzen Programmen erledigen, die man selbst schreibt. Für den Einstieg in das Skripting schreiben wir ein einfaches bash-Shell-Skript, das wir nach und nach erweitern werden.

Die Shell ist eine Schnittstelle zwischen Benutzer und Betriebssystem, die es erlaubt, Dateien zu bearbeiten, Befehle, Dienst- und andere Programme auszuführen und vieles mehr. Der Vorteil der Shell: Aufgaben können unmittelbar erledigt werden und nicht über eine Abstraktionsschicht wie die grafische Benutzeroberfläche (GUI).

### Das Werkzeug

Um ein Skript zu schreiben, benötigt man einen Editor. Eine Linux-Distribution bringt schon unzählige Editoren für die Kommandozeile mit, bzw. lassen sie sich einfach nachinstallieren, wie `nano`, `emacs` oder `vim`.

Viele schätzen mittlerweile *VS Code* als Editor inklusive Entwicklungsumgebung (IDE) mit integriertem Terminal, in dem sich Skripte gleich testen lassen. Mit der praktischen Erweiterung *Remote SSH* von Microsoft selbst kann man Dateien auf dem entfernten Server auflisten, bearbeiten, verändern und speichern, ganz so, als würde man lokal arbeiten. Die Nachteile sind Sicherheitsbedenken: Wer weiß schon, ob nicht irgendeine der häufig installierten VS Code-Extensions bösartigen Code enthält. Der *VSCode*-Server installiert sich in `~/.vscode-server/` und kann dort mehrere GB belegen (Überprüfen mit `du -sh ~/.vscode-server`). Sollte die Festplatte zu voll werden, kann man das Verzeichnis `~/.vscode-server/` einfach löschen. Der VS Code-Server installiert sich dann einfach wieder neu.

> **Telemetry ausschalten!**
>
> In den Einstellungen (Strg+,) nach "telemetry" suchen und "Telemetry: Telemetry Level" auf "off" setzen bzw. das Häkchen entfernen.
> Oder direkt in der `settings.json`: Mit **STRG+Shift+P** nach "Preferences: Open User Settings (JSON)" suchen und `"telemetry.telemetryLevel": "off"` eintragen. 
>
> Alternativ kann man auch VSCodium ganz ohne Telemetry mit *Open Remote-SSH* als Open Source Software nutzen.

Nach der Installation der *Remote SSH*-Erweiterung öffnet man mit der Tastenkombination **STRG+Shift+P** eine Suche und fügt mit "Remote-SSH: Add New SSH Host" einen neuen Eintrag in der `config`-Datei im `.ssh`-Verzeichnis ein, bzw. öffnet sie mit "Remote-SSH: Open SSH Configuration File", um sie zu bearbeiten:

```text
Host ubuntu_host
  HostName localhost
  Port 2222
  User christian
  IdentityFile ~/.ssh/id_ubuntu01
```

Der **Port** kann normalerweise weggelassen werden, das der SSH-Port standardmäßig 22 ist. Wichtig ist **IdentityFile** für den privaten Schlüssel. Bei **HostName** steht normalerweise der Hostname des Servers anstelle von localhost. Wenn der Eintrag vollständig und die Config-Datei gespeichert wurde, drückt man wieder **STRG+Shift+P** und wählt "Remote-SSH: Connect to Host...", um sich mit dem Server via SSH zu verbinden.


### Das erste Skript

Um persönliche Skripte an einem Ort zu haben, ist es gute Praxis ein eigenes `bin`-Verzeichnis anzulegen und die Skripte dort abzuspeichern;

```bash
mkdir ~/bin
cd ~/bin
code hallo.sh
```
Die Endung `.sh` ist zwar üblich, aber nicht notwendig. In der ersten Zeile des Skripts wird dem Betriebssystem mitgeteilt, welchen Interpreter das Skript benutzen soll. Dazu schreibt man eine *She*- bzw. *Hash-Bang*-Zeile, eine Kombination aus einem Hash- und einem Ausrufezeichen mit der Shell, die ausgeführt werden soll. Danach folgen die Befehle:

```bash
#!/bin/bash
echo "Hallo Welt!"
exit $?
```

Unter Linux ist das Programm `bash` meist unter `/bin` installiert. Damit das Skript den Interpreter unabhängig vom Installationsort findet, kann man auch `/usr/bin/env bash` benutzen. Dabei durchsucht `env` alle PATH-Verzeichnisse nach der `bash` und führt es dann aus. Mit `exit $?` teilt das Skript am Ende der Shell mit, ob es ohne Fehler und erfolgreich beendet wurde (0), oder ob es einen Fehler gab (alles andere).

Aber noch können wir das Skript nicht ausführen, weil es standardmäßig kein Execute-Bit (`x`) hat. Damit das Skript ausführbar wird, setzen wir es einmalig im Terminal:


```bash
ls -lh hallo.sh | awk '{print $1, $9}'
 -rw-rw-r-- hallo.sh
chmod -v u+x hallo.sh
 mode of 'hallo.sh' changed from 0664 (rw-rw-r--) to 0764 (rwxrw-r--)
```

Awk zerlegt die eingehenden Daten in einzelne Felder, die mit $1, $2, etc. angesprochen werden können. Der Feldtrenner ist standardmäßig ein Leerzeichen, kann aber über die Option `-F` (z. B. `-F:`) individuell angepasst werden. In der Kommandozeile wird das Programm, das Awk ausführen soll, in einfachen Hochkommata geschrieben oder über die Option `-f` aus einer Datei geladen. Mit dem `u+x` in den Berechtigungen wird die Datei für ihren Besitzer ausführbar:

```bash
./hallo.sh 
 Hallo Welt! 
```

Die Zeichenkombination `./` vor dem Dateinamen teilt dem System mit, dass das Skript in der Datei `hallo.sh` aus dem aktuellen Verzeichnis ausgeführt werden soll. Ansonsten würde es in den Verzeichnissen in der PATH-Variable nachschauen, ob sich `hallo.sh` dort irgendwo versteckt. In diesem Fall würde es sogar klappen, weil `/home/christian/bin` tatsächlich in `$PATH` steht:

```bash
echo $PATH
 .../home/christian/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin... 
```

Ohne Hashbang-Zeile oder der Berechtigung zum Ausführen kann man Skripte auch direkt vom Interpreter mit `bash hallo.sh` ausführen lassen.

### Mehr Funktionen mit Variablen und Benutzereingaben

Für etwas mehr Interaktion müssen wir dem Skript Variablen hinzufügen. In Variablen können Buchstaben, Wörter (Strings) oder auch Zahlen gespeichert werden. Lassen wir das Skript nach unserem Namen fragen:

```bash
#!/bin/bash
echo "Wie ist dein Name?"
read name
echo "Hallo ${name}!"
exit $?
```

Zuerst ein Skript aufzurufen, um dann erst die Daten einzugeben, kann bei Automatisierung störend bis hinderlich sein. Am besten übergibt man dem Skript die Daten gleich als Parameter:

```bash
#!/bin/bash
echo "Hallo ${1}!"
exit $?
```

Wenn ich keinen Parameter übergebe, ist die Variable leer. Das kann ich mit einem Vorgabewert wie `${1:-Welt}` abfangen, oder mit einem Fehlertext und Abbruch: `${1:?Fehlertext}`

### Entscheidungen treffen

Automatisierung braucht Prüfungen: Existiert das Zielverzeichnis? Ist die Datei leer?

```bash
#!/bin/bash

ziel="${1:-./backup}"

if [ ! -d "$ziel" ]; then
  echo "Lege Verzeichnis $ziel an..."
  mkdir -p "$ziel"
fi

echo "Zielverzeichnis bereit: $ziel"
```

| Test | Prüft auf | Typisches Beispiel |
| :--- | :--- | :--- |
| `-e` | Pfad existiert (Datei, Ordner, Link etc.) | `[ -e "$pfad" ]` |
| `-f` | Existiert und ist eine reguläre Datei | `[ -f "$datei" ]` |
| `-d` | Existiert und ist ein Verzeichnis | `[ -d "$ordner" ]` |
| `-z` | String ist leer (Länge 0) | `[ -z "$name" ]` |

Erstellen wir ein Skript, das Log-Dateien sichert. Zum Testen legen wir Log-Dateien zum Testen an:

```bash
mkdir ~/logs
touch ~/logs/{server.log,user.log,network.log}
```

Das folgende Skript `savelogs.sh` sucht dann in einem Verzeichnis nach allen Log-Dateien (`*.log`) und erstellt ein Backup: 

```bash
#!/bin/bash

if [ -z "${1:-}" ]; then
  echo "Usage: $(basename "$0") <verzeichnis>" >&2
  exit 1
fi

for datei in "$1"/*.txt; do
  [ -f "$datei" ] || continue
  echo "Gefunden: $datei"
done
```

Die Bedingung `[ -z "${1:-}" ]` prüft sicher, ob der erste Parameter fehlt oder leer ist. Die Variable `$(basename "$0")` gibt den Namen des aufgerufenen Skripts aus, und `>&2` mit anschließendem `exit 1` schickt den Usage-Hinweis nach `stderr` und beendet das Skript mit einem Fehlercode.

### Fehler nicht ignorieren

Tippt man Befehle interaktiv ein, fällt ein Fehler sofort auf und der nächste Befehl startet gar nicht erst. In einem automatisierten Skript sieht das anders aus: Ohne Schutzmaßnahmen meldet ein Befehl vielleicht einen Fehler, und das Skript arbeitet munter mit falschen oder leeren Werten weiter. Das kann im harmlosen Fall zu komischen Ausgaben führen, im ungünstigen Fall zu falschen Backups oder gelöschten Dateien.

Mit `set` lässt sich das Verhalten der Shell steuern. 

| Befehl | Bedeutung |
|---|---|
| `set -e` (errexit) | Beendet das Skript sofort, sobald ein Kommando mit einem Fehler (Exit-Code ungleich 0) scheitert. |
| `set -u` (nounset) | Meldet einen Fehler und bricht ab, wenn auf eine nicht gesetzte Variable zugegriffen wird. |
| `set -o pipefail`  | Verhindert, dass bei einer Pipe (`befehl1 | befehl2`) nur der Exit-Code des letzten Befehls zählt. |


<div style="page-break-after: always;"></div>   

Zusammen schreibt man das oft als erste Arbeitszeile nach der Shebang:

```bash
#!/bin/bash
set -euo pipefail
```

### Die `.bashrc`: Eigene Einstellungen und Aliase dauerhaft speichern

Jedes Mal, wenn eine neue interaktive Bash-Shell geöffnet wird (z. B. ein neues Terminalfenster), liest Bash automatisch die versteckte Konfigurationsdatei `~/.bashrc` im Home-Verzeichnis ein. Alles, was dort steht, wird beim Start einmal ausgeführt.

Dort kann man eigene Aliase definieren und häufig genutzte Befehle oder Skriptaufrufe abkürzen, z. B. `alias ll='ls -lah'` oder `alias backup='~/bin/backup.sh'`. Außerdem können Umgebungsvariablen mit `export BACKUP_DIR="$HOME/backups"` angelegt oder Hilfsfunktionen bereitgestellt werden. Das sind kurze Bash-Funktionen für wiederkehrende Handgriffe, die direkt im Terminal verfügbar sein sollen. Diese Funktion legt ein Verzeichnis an und wechselt sofort hinein, mit `mkdir` und `cd` in einem Schritt:

```bash
mkcd() {
  if [ -z "${1:-}" ]; then
    echo "Usage: mkcd <verzeichnis>" >&2
    return 1
  fi

  mkdir -p -- "$1" && cd -- "$1"
}
```

Änderungen greifen standardmäßig erst in neu geöffneten Terminals. Damit die Funktion in der laufenden Sitzung sofort aktiv wird, lädt man die Datei neu:

```bash
source ~/.bashrc

```

## Anhang 1: Netzwerk Troubleshooting

Ein Netzwerkproblem hat fast immer **eine** Ursache auf **einer** Ebene. Man prüft von unten nach oben und hört beim ersten Fehler auf, weil alles darüber davon abhängt.

| # | Ebene | Frage | Werkzeug |
|---|---|---|---|
| 1 | Schnittstelle | Netzwerkkarte **aktiv**? | `ip -br link`, `ip -br addr` |
| 2 | IP-Adresse | Habe ich eine **Adresse**? | `ip -br addr` |
| 3 | Routing | **Gateway** (Standardroute)? | `ip route` |
| 4 | Gateway |Gateway **erreichbar**? | `ping GATEWAY` |
| 5 | Internet | **Per IP-Adresse** nach draußen? | `ping 1.1.1.1`, `tracepath` |
| 6 | Namen (DNS) | **Namen auflösen**? | `getent hosts NAME`, `dig NAME` |
| 7 | Port/Dienst | Lauscht der Zielrechner am **Port**? | `nc -zv HOST PORT`, `ss -tln` |
| 8 | Anwendung | Funktioniert das **Programm** (HTTP, SSH)? | `curl -v`, `ssh -v` |

**Der wichtigste Trick:** *Per IP geht es, per Name nicht?* → DNS (Ebene 6). *Ping geht, aber `curl` nicht?* → Port, Firewall oder Anwendung (Ebene 7/8). *Ping geht nicht, aber alles andere?* → ICMP wird nur gefiltert, **kein** Fehler (viele Netze sperren Ping).

**Die erste Frage vor jedem Debuggen:** *Hat es schon einmal funktioniert? Was hat sich geändert?* (Neues Netz, VPN, Umzug der VM, Update, Firewall, Zugangsdaten.)

## Anhang 2: ASCII-Art

Die ASCII-Art zu Beginn der Abschnitte wurden mit `cowsay` erstellt. Normalerweise wird als ASCII-Art-Grafik eine sprechende Kuh generiert, die einen vom Benutzer eingegebenen Text in einer Sprechblase ausgibt. Man kann aber weitere Figuren wählen. Eine Übersicht erhält man mit `cowsay-l`.
