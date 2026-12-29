# Windows Update-Richtlinien über Active Directory konfigurieren

`Anleitung verfasst am 25.6.2025, zuletzt bearbeitet am 29.12.2026`

`Windows-Server - Active Directory`


------------------------------------------------------------------------------------------------


# ADMX-Vorlagen von Microsoft installieren
- Nach der neusten ADMX-Vorlage suchen und von der offiziellen Microsoft Seite herunterladen.
- Diese ist meist in einem .msi Paket
- Dieses auf dem Windows-Server installieren.
- Nach der Installation sind die Dateien hier: `C:\Program Files (x86)\Microsoft Group Policy\Windows-Version\PolicyDefinitions`
- Nun alle `.admx-Vorlagen` in die folgenden Pfad kopieren:`\\DomainController\SYSVOL\Domain\Policies\PolicyDefinitions\`
- Alle `.adml-Dateien` in kopieren: `\\DomainController\SYSVOL\Domain\Policies\PolicyDefinitions\de-DE\`


# Gruppenrichtlinienverwaltung öffnen
- `gpmc.msc`
- Neues Gruppenrichtlinienobjekt anlegen
	- Rechtsklick auf `Gruppenrichtlinienobjekt`
	- `neu`
	- Namen vergeben
	- Rechtsklick auf das erstellte Objekt
	- `Bearbeiten`
	- Es sollte sich der Gruppenrichtlinienverwaltungs-Editor öffnen.
- Im Gruppenrichtlinienverwaltungs-Editor
	- `Computerkonfiguration` → `Richtlinien` → `Administrative Vorlagen` → `Windows-Komponenten`
	- Hier sind nun alle Vorlagen.
- zurück zur `Gruppenrichtlinienverwaltung`
	- Unter `Domain.local` -> `Domäne` auswählen, `Rechtsklick` und `vorhandenes Gruppenrichtlinienobjekt verknüpfen`
	- Zum Verknüpfen das gewünschte Objekt auswählen


------------------------------------------------------------------------------------------------


# Windows Updates


### Automatische Updates (Endbenutzeroberfläche)
- GPO: `Computerkonfiguration > Administrative Vorlagen > Windows-Komponenten > Windows Update > Endbenutzeroberfläche verwalten`
- Richtlinien:
	- `Automatische Updates konfigurieren` -> Aktiviert
	- Wert: `4-Autom. Herunterladen und laut Zeitplan installieren`
	- Wert: `0-Täglich`
	- Wert: z.B. `07:00`
	- Wert: `Jede Woche`
	- zusätzlich empfohlener Wert: `Updates für andere Microsoft-Produkte installieren` (z.B. Updates für Office, VS-Code, AQL-Servermanager, ...)


### Automatische Neustarts außerhalb der Nutzungzeiten (Endbenutzeroberfläche)
- GPO: `Computerkonfiguration > Administrative Vorlagen > Windows-Komponenten > Windows Update > Endbenutzeroberfläche verwalten`
- Richtlinien:
	- `Automatischen Neustart nach Updates während der Nutzungszeit deaktivieren` -> Aktiviert
	- Wert: z.B. `07:00`
	- Wert: z.B. `19:00`


### Zugriff auf Feature "Updates aussetzen" entfernen (Endbenutzeroberfläche)
- GPO: `Computerkonfiguration > Administrative Vorlagen > Windows-Komponenten > Windows Update > Endbenutzeroberfläche verwalten`
- Richtlinien:
	- `Zugriff auf Feature "Updates aussetzen" entfernen` -> Aktiviert
- Verhindert, dass Nutzer Updates verschieben können.


### Automatische Updates sofort installieren (Legacy Richtlinien)
- GPO: `Computerkonfiguration > Administrative Vorlagen > Windows-Komponenten > Windows Update > Legacy Richtlinien`
- Richtlinien:
	- `Automatische Updates sofort installieren` -> Aktiviert


### Keinen auto Neustart für geplante Installationen von auto Updates, wenn Benutzer angemeldet sind (Legacy Richtlinien)
- GPO: `Computerkonfiguration > Administrative Vorlagen > Windows-Komponenten > Windows Update > Legacy Richtlinien`
- Richtlinien:
	- `Keinen automatischen Neustart für geplante Installationen automatischer Updates durchführen, wenn Benutzer angemeldet sind` -> Aktiviert


### OPTIONAL: "Empfohlene Updates" über auto-Updates aktivieren (Legacy Richtlinien)
- GPO: `Computerkonfiguration > Administrative Vorlagen > Windows-Komponenten > Windows Update > Legacy Richtlinien`
- Richtlinien:
	- `Empfohlene Updates über automatische Updates aktivieren` -> Aktiviert


------------------------------------------------------------------------------------------------


# Übermittlungsoptimierung
- Die Übermittlungsoptimierung ist ein Peer-to-Peer-Mechanismus, der zur Verteilung von Updates und anderen Microsoft Diensten/Inhalten (Store-Apps etc.) zwischen Windows PCs verwendet wird.
- Somit können Windows PCs anderen PCs Windows-Updates im lokalen Netzerwerk anbieten, was die Belastung der Internetleitung reduzieren soll.
- Das Feature lohnt sich also besonders, wenn eine langsame Internetleitung vorhanden ist, oder sehr viele Windows PCs sich in einem lokalen Netzerk befinden.
- Da sich die Funktionen unter Windows-Server anders verhalten, empfiehlt es sich den Standard von `Nur HTTP (0)` für Server und Domain-Controller beizubehalten.
- Option 2 ist besonders interessant, wenn Clients im Domänennetzwerk als Cache fungieren können, aber nicht in öffentlichen/privaten Netzwerken.


### Übermittlungsoptimierung einstellen
- GPO: `Computerkonfiguration > Richtlinien > Administrative Vorlagen > Windows-Komponenten > Übermittlungsoptimierung`
- Richtlinien:
	- `Downloadmodus` -> Aktiviert
	- Wert z.B. `LAN (1)`: Nur PCs im lokalen (NAT)-Netzwerk können als Cache fungieren
	- oder z.B. `Gruppe (2)`: Nur PCs die der gleichen Domäne angehören, können als Cache fungieren
    - `Nur HTTP (0)`: Win-Updates etc. nur von Microsoft Servern herunterladen (empfohlen für Win-Server)


------------------------------------------------------------------------------------------------


### OPTIONAL: Versionsnummer festlegen (z.B. 26H2) - erfordert regelmäßige Überprüfung & Aktualisierung auf neuerer Versionen
- GPO: `Computerkonfiguration > Administrative Vorlagen > Windows-Komponenten > Windows Update > vom Windows Update angebotene Updates verwalten`
- Richtlinien:
	- `Zielversion des Funktionsupdates auswählen` -> Aktiviert
	- Wert z.B. `Windows 11`
	- Zielversion für Funktionsupdates: `26H2` (Versionsnummer, KEINE Buildnummer)

- [learn.microsoft.com - Windows versions](https://learn.microsoft.com/en-us/windows/release-health/supported-versions-windows-client)


### Versionsnummer/Buildnummer überprüfen
- Lokal auf einem Client
    - Suche öffnen `Winver` eingeben und mit Enter öffnen.
    - Hier kann dann die Versionsnummer/Buildnummer überprüft werden.

- Active Directory
    - Auf dem Domain Controller im “ActiveDirectory Benutzer- und Computer” zu den Computerverknüpfungen navigieren.
    - Unter Eigenschaften der einzelnen Computerverknüpfungen kann man unter "Betriebssystem" die Buildnummer einsehen.


------------------------------------------------------------------------------------------------
