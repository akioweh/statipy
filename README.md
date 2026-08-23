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

## Schnellstart für Einsteiger (Windows + WSL)

Wenn du noch nie mit Python gearbeitet hast, kannst du es so Schritt für Schritt starten:

1. **WSL installieren (falls noch nicht vorhanden)**  
   Öffne **PowerShell als Administrator** und führe aus:
   ```powershell
   wsl --install
   ```
   Starte den PC neu und öffne danach Ubuntu (WSL).

2. **Python in WSL installieren**  
   In Ubuntu:
   ```bash
   sudo apt update
   sudo apt install -y python3 python3-pip python3-venv
   ```

3. **Projektordner öffnen**  
   Wechsle in den Ordner mit diesem Repo:
   ```bash
   cd /home/<dein-user>/.../statipy
   ```

4. **Virtuelle Python-Umgebung anlegen (empfohlen)**  
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

5. **Benötigte Bibliothek installieren**  
   ```bash
   pip install matplotlib
   ```

6. **Spotify Data Package ZIP in den Projektordner legen**  
   Die ZIP-Datei muss im selben Ordner liegen wie `main.py`.

7. **Programm starten**  
   ```bash
   python3 main.py
   ```

Wenn `python3` nicht gefunden wird, prüfe mit `python3 --version`, ob die Installation geklappt hat.
