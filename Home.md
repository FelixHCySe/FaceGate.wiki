# FaceGate Wiki

**FaceGate** ist eine Gesichtserkennung mit Zugangskontrolle für den Raspberry Pi 5. Das System erkennt registrierte Personen über die Pi Camera Module 3, zeigt **Name, Alter und Berechtigungen** live auf dem Bildschirm an, öffnet bei passender Berechtigung eine Tür über ein Relais und protokolliert jeden Zutritt. Verwaltet wird alles über ein passwortgeschütztes Web-Dashboard.

## Funktionen

- Gesichtserkennung in Echtzeit auf dem Pi 5, ohne Zusatzhardware für KI (ca. 15–25 FPS)
- Overlay im Vollbild: grün = Zutritt, orange = bekannt, aber ohne Türrecht, rot = unbekannt
- Alter wird aus dem gespeicherten Geburtsdatum berechnet, nicht geschätzt
- Frei wählbare Berechtigungen pro Person, z. B. `tuer`, `labor`, `serverraum`
- Türöffner über GPIO-Relais, mit Bestätigung über mehrere Bilder gegen Fehlauslösungen
- Zugangsprotokoll mit CSV-Export und automatischer Löschung nach 30 Tagen
- Web-Dashboard: Live-Bild, Personen anlegen per Foto-Upload oder Kamerabild, Protokoll
- Zum Testen läuft das Programm auch auf einem normalen PC mit Webcam oder Videodatei

## Seiten

| Seite | Inhalt |
|---|---|
| [[Hardware und Verkabelung]] | Einkaufsliste, Kamera, Relais, Türöffner |
| [[Installation]] | Raspberry Pi OS einrichten bis zum ersten Start |
| [[Benutzung]] | Personen anlegen, Dashboard, Kommandozeile |
| [[Architektur]] | So funktioniert die Erkennung technisch |
| [[Konfiguration]] | Alle Einstellungen und wie man den Schwellwert findet |
| [[Sicherheit und Datenschutz]] | Grenzen des Systems, DSGVO |
| [[Fehlerbehebung]] | Typische Probleme und Lösungen |
| [[Roadmap]] | Ideen für Erweiterungen |

## Schnellstart

```bash
sudo apt install -y python3-picamera2 python3-gpiozero python3-venv git
git clone https://github.com/FelixHCySe/FaceGate.git ~/facegate && cd ~/facegate
python3 -m venv --system-site-packages .venv && source .venv/bin/activate
pip install -r requirements.txt && ./download_models.sh
python cli.py set-password
python main.py
```

Dashboard: `http://<IP-des-Pi>:8080`
