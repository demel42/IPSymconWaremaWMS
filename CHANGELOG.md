# Versions-Historie

- 3.0.1 @ 26.12.2026 16:28
  - Änderung: Konfigurator: Schaltflächen _Modul-Informationen_ und _Ressourcenverbrauch_ im neuen Panel „Protokollierung und Debug“ statt im Experten-Bereich; Liste 5 bis 20 Zeilen hoch
  - Änderung: IO, Gerät: Schaltflächen _Modul-Informationen_ und _Ressourcenverbrauch_ im Panel „Protokollierung und Debug“ (beim IO neu) statt im Experten-Bereich
  - Fix: Abbruch im IO („Return value must be of type string“), wenn eine Abfrage der Cloud scheiterte
  - Fix: Übersetzungen: Aktionstyp „Schaltung“ mit eigenem Begriff (vorher doppelt mit dem Produkt „Schalter“), „Identifizieren“ einheitlich
  - interne Änderungen
    - `curl_close()` entfernt (ohne Wirkung seit PHP 8.0)
    - Übersetzungsdateien: eindeutige Gliederungs-Marker (gültiges JSON)
  - update submodule CommonStubs
    - Panel „Protokollierung und Debug“ mit Modul-Informationen/Ressourcenverbrauch, verdeckte Felder mit _einblenden_, Zuordnung des WebHooks prüfbar, Listen im Formular (Referenzen, Ressourcenverbrauch) 5 bis 20 Zeilen hoch

- 3.0 @ 20.12.2026 13:16
  - Änderung: Umstellung auf die Basisklasse `IPSModuleStrict`
    - die Statusvariablen sind schreibgeschützt, `SetValue()` aus eigenen Skripten ist nicht mehr möglich
    - die übergeordnete Instanz wird beim Anlegen über die Konsole vorgeschlagen
  - Änderung: Mindestversion Symcon 8.2
  - interne Änderungen
  - update submodule CommonStubs
    - Unterstützung von `IPSModuleStrict`
    - Hilfsfunktionen für den Datenfluss (HEX-Kodierung bei `IPSModuleStrict`)
    - Fix: Datenfluss mit sehr großen Datenpaketen; Abbruch beim Empfang ungültiger Daten

- 2.6 @ 18.12.2026 15:01
  - Neu: optional Darstellungen statt Variablenprofilen (ab Symcon 9.0; Voreinstellung bei neuen Instanzen); bei Darstellungen werden keine Variablenprofile mehr angelegt, nicht mehr benutzte lassen sich im Experten-Bereich löschen
  - Änderung: Konfigurationsformular: Panel „Protokollierung und Debug“ (Meldung bei inaktivem Gateway), Modul-Informationen und Ressourcenverbrauch im Experten-Bereich, Version in der Kopfzeile
  - Änderung: Variablenprofile werden nur noch von der Geräte-Instanz und erst beim Übernehmen der Konfiguration angelegt
  - Änderung: Mindestversion Symcon 8.0
  - Fix: fehlende Übersetzung bei „Zugriff prüfen“ (WebControl Pro), Schreibfehler „letze Aktualisierung“ (gilt nur für neu angelegte Variablen)
  - Änderung: Voreinstellung „Darstellungen statt Variablenprofilen“ jetzt über `Migrate()`: bestehende Instanzen behalten beim Update verlässlich die Variablenprofile, neue Instanzen erhalten Darstellungen
  - update submodule CommonStubs
    - Darstellungen statt Variablenprofilen
    - Formular: Panel „Protokollierung und Debug“, Modul-Informationen als Dialog und auch im Debug
    - Darstellungen: bei abgeschalteter Aktion Wertanzeige statt Aufzählung (AdjustAction)
    - Darstellungen: negative Werte in roter Schrift, Wertanzeige mit Abstufung bzw. als Dauer
    - Prüfung von Werten gegen die Profil-Definition auch ohne angelegtes Variablenprofil
    - ApiCallCollect(): wechselnde Zahlen im Fehlertext von curl vereinheitlicht
    - Darstellungen: bei Einheit dBm keine rote Schrift für negative Werte
    - Darstellungen: Hilfsfunktion für eine Datenrate mit Abstufung der Einheit
    - bestehende Instanzen behalten beim Update die Variablenprofile (über `Migrate()`)

- 2.5 @ 07.12.2026 12:54
  - Fix: Aktualisierung kurz nach einer Aktion (0,5 s) führte zu einem Fehler (Typ des Intervalls)
  - Fix: antwortete der I/O nicht (z. B. inaktiv), gab es Fehler im Gerät; jetzt Status „Gateway nicht erreichbar“
  - Fix (WebControl Pro): Kommunikationsfehler wurden bei Aktionen, „Zugriff prüfen“ und im Konfigurator als Erfolg gewertet
  - Fix (WebControl Pro): Fehler bei einer Status-Meldung des WebControl ungleich 0 in „Zugriff prüfen“
  - Fix (WebControl Pro): der I/O wurde nach einem Zugriff auch bei deaktivierter Instanz auf „aktiv“ gesetzt
  - Fix: „Konfiguration anzeigen“ zeigt nun auch bei WebControl etwas an
  - Fix: fehlende Übersetzung von „Gateway nicht erreichbar“
  - Fix: bei IPS-Neustart wird der Aktualisierungs-Timer für deaktivierte Instanzen nicht mehr gesetzt
  - Änderung: Versions-Historie aus dem README in CHANGELOG.md verschoben
  - Fix: Mindestversion im README auf 6.2 korrigiert (wie in library.json)
  - Fix: Schreibfehler in der Dokumentation
  - interne Änderungen
    - GitHub-Action (Style-Check) entfernt
    - curl_close() nur noch vor IPS 8.5
    - Code-Bereinigung
  - update submodule CommonStubs
    - Neu: MaskSecrets() zum Ausblenden von Geheimnissen im Debug
    - Neu: GetOAuthState(), CheckOAuthState(), ClearOAuthState()
    - Fix: GetArrayElem(); UnregisterHook(); Tippfehler im Funktionsnamen UnregisterOAuth()
    - GitHub-Action und Submodul .style entfernt

- 2.4 @ 09.05.2026 11:36
  - Fix: Änderung von deprecated php code
  - update submodule CommonStubs

- 2.3 @ 22.04.2026 13:48
  - Änderung: Anpassung an IPS 9
  - Fix: es wurde in UpdateStatus() nur das erste Produkt-Attribut ausgewertet
  - update submodule CommonStubs

- 2.2 @ 03.09.2025 10:20
  - Fix: Behandlung von Dimmer
  - Neu: Funktion zur Anzeige der Konfiguration eines Gerätes

- 2.1 @ 02.01.2025 14:28
  - Fix: Link zur Dokumentation korrigiert
  - interne Änderung
  - update submodule CommonStubs

- 2.0 @ 21.10.2024 19:51
  - Verbesserung: Integration des WebControl Pro
  - update submodule CommonStubs

- 1.9 @ 07.02.2024 17:43
  - Fix: Absicherung von Zugriffen auf andere Instanzen in Konfiguratoren
  - Verbesserung: Angleichung interner Bibliotheken anlässlich IPS 7
  - update submodule CommonStubs

- 1.8 @ 10.12.2023 15:20
  - Neu: ab IPS-Version 7 ist im Konfigurator die Angabe einer Import-Kategorie integriert, daher entfällt die bisher vorhandene separate Einstellmöglichkeit

- 1.7 @ 03.11.2023 11:06
  - Neu: Ermittlung von Speicherbedarf und Laufzeit (aktuell und für 31 Tage) und Anzeige im Panel "Information"
  - update submodule CommonStubs

- 1.6 @ 05.07.2023 11:56
  - Neu: Trennung von Soll- und zurück gemeldeter Position
  - Neu: Schalter, um die Meldung eines inaktiven Gateway zu steuern
  - Vorbereitung auf IPS 7 / PHP 8.2
  - update submodule CommonStubs
    - Absicherung bei Zugriff auf Objekte und Inhalte

- 1.5.4 @ 12.10.2022 14:44
  - Konfigurator betrachtet nun nur noch Geräte, die entweder noch nicht angelegt wurden oder mit dem gleichen I/O verbunden sind
  - update submodule CommonStubs

- 1.5.3 @ 07.10.2022 13:59
  - update submodule CommonStubs
    Fix: Update-Prüfung wieder funktionsfähig

- 1.5.2 @ 16.08.2022 10:10
  - update submodule CommonStubs
    Fix: in den Konfiguratoren war es nicht möglich, eine Instanz direkt unter dem Wurzelverzeichnis "IP-Symcon" zu erzeugen

- 1.5.1 @ 26.07.2022 10:28
  - update submodule CommonStubs
    Fix: CheckModuleUpdate() nicht mehr aufrufen, wenn das erstmalig installiert wird

- 1.5 @ 05.07.2022 16:53
  - Verbesserung: IPS-Status wird nur noch gesetzt, wenn er sich ändert

- 1.4 @ 22.06.2022 10:14
  - Fix: der Update-Timer wurde initial nicht mehr gesetzt
  - Fix: Angabe der Kompatibilität auf 6.2 korrigiert

- 1.3 @ 29.05.2022 15:51
  - update submodule CommonStubs
    Fix: Ausgabe des nächsten Timer-Zeitpunkts
  - einige Funktionen (GetFormElements, GetFormActions) waren fehlerhafterweise "protected" und nicht "private"
  - interne Funktionen sind nun entweder private oder nur noch via IPS_RequestAction() erreichbar

- 1.2.5 @ 22.05.2022 15:48
  - Fix: Schreibfehler bei Konstanten (WIND_ALARM, RAIN_ALARM)

- 1.2.4 @ 17.05.2022 15:38
  - update submodule CommonStubs
    Fix: Absicherung gegen fehlende Objekte

- 1.2.3 @ 10.05.2022 15:06
  - update submodule CommonStubs
  - SetLocation() -> GetConfiguratorLocation()
  - weitere Absicherung ungültiger ID's

- 1.2.2 @ 29.04.2022 14:20
  - Schreibfehler im Variableprofil 'WaremaWMS.State'

- 1.2.1 @ 27.04.2022 17:10
  - Korrektur: self::$IS_DEACTIVATED wieder IS_INACTIVE
  - interne Änderungen (Translate überlagert, locale.json in mehrere translate.json gesplittet)

- 1.2 @ 24.04.2022 15:34
  - Übersetzung vervollständigt
  - Implememtierung einer Update-Logik
  - diverse interne Änderungen

- 1.1.2 @ 16.04.2022 12:02
  - potentieller Namenskonflikt behoben (trait CommonStubs)
  - Aktualisierung von submodule CommonStubs

- 1.1.1 @ 08.04.2022 16:04
  - Konfigurator zeigt nun auch Instanzen an, die nicht mehr zu den vorhandenen Geräten passen

- 1.1 @ 08.04.2022 10:12
  - Korrektur bei der Berechnung der Postion(en)

- 1.0 @ 26.03.2022 17:14
  - Initiale Version
