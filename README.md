# Statipy
### Intended purpose/function
#### Parses Spotify Data Packages locally (offline) using just the code in this repo.
The Data Package is obtained by requesting it from the bottom of your [Spotify Account Privacy page](https://www.spotify.com/us/account/privacy/).
You will receive a zip by email.  
Place the zip in the same directory as `main.py` for it to be read from.  

**There seems to exist many similar tools tho... so why?**  
Most of these tools are online with feature restrictions; 
you cannot see certain statistics unless you pay.
That's lame, and you could be skeptical about what they do with your data.
Offline analysis with open source programs like this provides the maximum privacy :)  
  
**Ok, but i think there are other projects with the exact same purpose...**  
yeah well ok allow it, im just bored  
go use theirs its prolly better

### desc
name is a mashup of "Statistics for Spotify in Python"  

I will gradually add features... whenever I feel like it... could take years... or centuries...  

for now, run `main.py` to well... run it!  

## Schnellstart für Einsteiger (Windows)

WSL ist dafür **nicht nötig**. Der einfachste Weg ist direkt unter Windows:

1. **Python installieren**  
   Lade Python von [python.org](https://www.python.org/downloads/windows/) herunter und installiere es.  
   Wichtig: Beim Installer **"Add python.exe to PATH"** anhaken.

2. **Projektordner in der Konsole öffnen**  
   Öffne PowerShell oder CMD und wechsle in den Ordner mit diesem Repo:
   ```powershell
   cd C:\Pfad\zu\statipy
   ```

3. **Virtuelle Python-Umgebung anlegen (empfohlen)**  
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\activate
   ```

4. **Benötigte Bibliothek installieren**  
   ```powershell
   pip install matplotlib
   ```

5. **Spotify Data Package ZIP in den Projektordner legen**  
   Die ZIP-Datei muss im selben Ordner liegen wie `main.py`.

6. **Programm starten**  
   ```powershell
   python main.py
   ```

Wenn `python` nicht gefunden wird, prüfe mit `python --version`, ob die Installation geklappt hat.

## Schnellstart für Einsteiger (macOS)

1. **Python installieren (falls nötig)**  
   Prüfe zuerst:
   ```bash
   python3 --version
   ```
   Falls nicht vorhanden, installiere Python z. B. über [python.org](https://www.python.org/downloads/macos/).

2. **Projektordner im Terminal öffnen**  
   ```bash
   cd /Pfad/zu/statipy
   ```

3. **Virtuelle Python-Umgebung anlegen (empfohlen)**  
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

4. **Benötigte Bibliothek installieren**  
   ```bash
   pip install matplotlib
   ```

5. **Spotify Data Package ZIP in den Projektordner legen**  
   Die ZIP-Datei muss im selben Ordner liegen wie `main.py`.

6. **Programm starten**  
   ```bash
   python3 main.py
   ```

### Optional: WSL statt Windows-Konsole

Wenn du lieber in Linux arbeitest, kannst du alternativ WSL verwenden.  
Dafür gilt dann dieselbe Reihenfolge mit `python3`, z. B.:
`python3 -m venv .venv`, `pip install matplotlib`, `python3 main.py`.
