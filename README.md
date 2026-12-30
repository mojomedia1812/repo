# xVAULT Kodi Repository

Repository 1.0.4 wechselt von mojomedia1812.github.io/repo/ zu xvault.repowork.de. Falls Kodi das Update nicht automatisch übernimmt, installiere das aktuelle Repository-ZIP und aktualisiere danach das Video-Add-on. Ältere xVAULT-Versionen können beim Start die alte Repository-Konfiguration wiederherstellen.

[Aktuelles Repository-ZIP](https://xvault.repowork.de/repository.xvault.zip) · [Aktuelles Projekt](https://github.com/mojomedia1812/xVAULT)

## Historischer Stand

Die alte Adresse liefert nur das Repository-Update. Das frühere Buildskript ist nicht für die Veröffentlichung des Migrationspakets vorgesehen.

Dieses Repository enthält das Kodi-Video-Add-on `plugin.video.xvault`, das
Repository-Add-on `repository.xvault` und ein PowerShell-Buildskript.

Die vollständige Build- und Installationsanleitung steht in
[`KODI-REPOSITORY.md`](KODI-REPOSITORY.md).

## Kurzstart

```powershell
.\build-repository.ps1 -BaseUrl 'https://mojomedia1812.github.io/repo/'
```

Anschließend wird der Inhalt von `kodi-repository/` unter dieser URL
veröffentlicht. Die erzeugte `repository.xvault-1.0.0.zip` ist der
Installations-Einstiegspunkt für Kodi.
