# xVAULT Kodi Repository

Repository 1.0.4 wechselt von mojomedia1812.github.io/repo/ zu xvault.repowork.de. Falls Kodi das Update nicht automatisch übernimmt, installiere das aktuelle Repository-ZIP und aktualisiere danach das Video-Add-on. Ältere xVAULT-Versionen können beim Start die alte Repository-Konfiguration wiederherstellen.

[Aktuelles Repository-ZIP](https://xvault.repowork.de/repository.xvault.zip) · [Aktuelles Projekt](https://github.com/mojomedia1812/xVAULT)

## Historischer Stand

Die alte Adresse liefert nur das Repository-Update. Das frühere Buildskript ist nicht für die Veröffentlichung des Migrationspakets vorgesehen.

Dieses Projekt erzeugt ein installierbares Kodi-Repository für xVAULT:

- `repository.xvault-1.0.0.zip`: in Kodi über **Aus ZIP-Datei installieren**
- `kodi-repository/`: kompletter Inhalt für einen HTTP(S)-Webserver
- `kodi-repository/addons.xml` und `addons.xml.md5`: Kodi-Index
- versionierte ZIP-Dateien für `plugin.video.xvault` und das Repository-Addon

## Repository bauen

PowerShell im Projektordner öffnen und die öffentliche URL des Webverzeichnisses
angeben:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\build-repository.ps1 `
    -BaseUrl 'https://mojomedia1812.github.io/repo/'
```

Danach den **Inhalt** von `kodi-repository/` unter genau dieser URL
veröffentlichen. Der Webserver muss die Dateien unverändert per HTTPS ausliefern.

Beispiel für GitHub Pages:

```powershell
.\build-repository.ps1 `
    -BaseUrl 'https://BENUTZERNAME.github.io/REPOSITORYNAME/'
```

In diesem Fall wird der Inhalt von `kodi-repository/` als Inhalt der
GitHub-Pages-Site veröffentlicht.

## In Kodi installieren

1. `repository.xvault-1.0.0.zip` auf das Kodi-Gerät übertragen.
2. In Kodi **Add-ons > Aus ZIP-Datei installieren** öffnen.
3. Die ZIP auswählen und anschließend **Aus Repository installieren** öffnen.
4. **xVAULT Repository > Video-Add-ons > xVAULT** auswählen.

Die konfigurierte Repository-Adresse ist:

`https://mojomedia1812.github.io/repo/`

## Abhängigkeiten

xVAULT benötigt unter anderem `script.module.resolveurl`. Kodi muss diese
Abhängigkeit aus einem bereits eingerichteten Repository beziehen können.
