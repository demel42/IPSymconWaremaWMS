[![IPS-Version](https://img.shields.io/badge/Symcon_Version-8.2+-red.svg)](https://www.symcon.de/service/dokumentation/entwicklerbereich/sdk-tools/sdk-php/)
![Code](https://img.shields.io/badge/Code-PHP-blue.svg)
[![License](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-green.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## Dokumentation

**Inhaltsverzeichnis**

1. [Funktionsumfang](#1-funktionsumfang)
2. [Voraussetzungen](#2-voraussetzungen)
3. [Installation](#3-installation)
4. [Funktionsreferenz](#4-funktionsreferenz)
5. [Konfiguration](#5-konfiguration)
6. [Anhang](#6-anhang)
7. [Versions-Historie](#7-versions-historie)

## 1. Funktionsumfang

Steuerung der Warema WMS-Komponenten, unterstützt wird zur Zeit:<br>
- Markise, Markise mit Windsensor

Weitere WMS-Komponenten sind grundsätzlich auch ansteuerbar, mangels Verfügbarkeit jedoch noch nicht ausprogrammiert. Bei Bedarf bitte an den Autor wenden.

## 2. Voraussetzungen

- Symcon ab Version 8.2
- Warema WebControl oder Warema WebControl Pro 
eingelernt im WMS

Hinweis: Die Statusvariablen werden ausschließlich vom Modul beschrieben; ein `SetValue()` aus eigenen Skripten auf diese Variablen ist nicht möglich (ab Version 3.0).

## 3. Installation

### a. Installation des Moduls

Im [Module Store](https://www.symcon.de/service/dokumentation/komponenten/verwaltungskonsole/module-store/) ist das Modul unter dem Suchbegriff *Warema WMS* zu finden.<br>
Alternativ kann das Modul über [Module Control](https://www.symcon.de/service/dokumentation/modulreferenz/module-control/) unter Angabe der URL `https://github.com/demel42/IPSymconWaremaWMS.git` installiert werden.

### b. Einrichtung in IPS

#### Warema WMS IO
In IP-Symcon nun unterhalb von _I/O Instanzen_ die Funktion _Instanz hinzufügen_ auswählen und als Hersteller _Warema_ angeben.
In der IO-Instanz muss nur der Hostname/die IP-Adresse des WebControl angegeben werden.
Mittels _Zugriff prüfen_ kann getestet werden (Hinweis: dauert ein paar Sekunden)

#### Warema WMS Config
In IP-Symcon nun unterhalb von _Konfigurator Instanzen_ die Funktion _Instanz hinzufügen_ auswählen und als Hersteller _Warema_ angeben.
In dem Konfigurator werden nun alle eingerichteten Räume/Kanäle aufgelistet; eine Anlage der Geräte-Instanz kann entsprechend erfolgen

#### Warema WMS Device
Die Geräte-Instanz wird über dem Konfigurator angelegt. In der _Basis-Konfiguration_ ist Raum/Kanal sowie der Produkt-Typ eingetragen. Achtung: die Warema-Komponenten werden via Raum+Kanal angesprochen, bei Änderung der Zuordnung muss das ggfs. nachgeführt werden.

## 4. Funktionsreferenz

Alle Funktionen sind auch über _RequestAction_ der jeweiligen Variablen ansteuerbar.

### WaremaWMSDevice

Die Send-Funktionen liefern `true`, wenn der Befehl angenommen wurde, sonst `false`; das Ergebnis steht zusätzlich in der Variable _Status_. Nach einer Aktion wird der Status nach 0,5 s und, solange sich der Antrieb bewegt, alle 0,25 s abgefragt.

`WMS_SendStop(int $InstanzID)`<br>
Bewegung anhalten.

`WMS_SendUp(int $InstanzID)`<br>
`WMS_SendDown(int $InstanzID)`<br>
Einfahren/Auf/Öffnen bzw. Ausfahren/Ab/Schließen (bei WebControl Pro: Fahrt auf die minimale bzw. maximale Position).

`WMS_SendPosition(int $InstanzID, int $position)`<br>
Position in Prozent anfahren (bei WebControl Pro auf den vom Gerät gemeldeten Bereich begrenzt).

`WMS_SendRotation(int $InstanzID, int $rotation)`<br>
Lamellenwinkel in Grad setzen (nur WebControl Pro).

`WMS_SendSwitch(int $InstanzID, bool $state)`<br>
Schalter ein-/ausschalten (nur WebControl Pro).

`WMS_SendDim(int $InstanzID, int $level)`<br>
Helligkeit bzw. Leistung in Prozent setzen (nur WebControl Pro).

`WMS_QueryDeviceStatus(int $InstanzID)`<br>
Status des Gerätes abfragen; liefert ein Array mit `State` (siehe Profil _WaremaWMS.State_), bei Erfolg `Data`, sonst `Error`.

## 5. Konfiguration

### Warema WMS IO

#### Properties

| Eigenschaft               | Typ      | Standardwert | Beschreibung |
| :------------------------ | :------  | :----------- | :----------- |
| Instanz deaktivieren      | boolean  | false        | Instanz temporär deaktivieren |
|                           |          |              | |
| WMS-Schnittstelle         | integer  | 0            | 0=WebControl, 1=WebControl Pro |
| Hostname des WebControl   | string   |              | Hostname / IP-Adresse des WebControl |


#### Aktionen

| Bezeichnung                | Beschreibung |
| :------------------------- | :----------- |
| Zugriff prüfen             | Auflistung der Konfiguration |
| Experten-Bereich           | (WebControl) Element „protocol“ einer URL dekodieren |
| Modul-Informationen, Ressourcenverbrauch | Panel _Protokollierung und Debug_ |

### WaremaWMSConfig

#### Properties

| Eigenschaft               | Typ     | Standardwert | Beschreibung |
| :------------------------ | :------ | :----------- | :----------- |
| Kategorie                 | integer | 0            | Kategorie zu Anlage von Instanzen _[1]_ |

_[1]_: nur bis IPS-Version 7 vorhanden, danach ist eine Einstellmöglichkeit Bestandteil des Standard-Konfigurators

#### Aktionen

| Bezeichnung                | Beschreibung |
| :------------------------- | :----------- |
| Modul-Informationen, Ressourcenverbrauch | Panel _Protokollierung und Debug_ |

### WaremaWMSDevice

#### Properties

| Eigenschaft               | Typ     | Standardwert | Beschreibung |
| :------------------------ | :------ | :----------- | :----------- |
| Instanz deaktivieren      | boolean | false        | Instanz temporär deaktivieren |
|                           |         |              | |
| Raum-ID                   | integer |              | Raum-Index |
| Kanal-ID                  | integer |              | Kanal-Index |
| Produkt                   | integer |              | Produkt-Typ |
|                           |         |              | |
| Aktualisierungsintervall  | integer | 15           | Intervall in Sekunden (0=keine zyklische Abfrage) |
| Darstellungen statt Variablenprofilen verwenden | boolean | _[1]_ | ab Symcon 9.0 _[1]_ |
| Meldung erzeugen wenn der Gateway inaktiv ist | boolean | true | Meldung im Log, wenn der I/O nicht aktiv ist (Panel _Protokollierung und Debug_) |

_[1]_: Darstellungen statt Variablenprofilen<br>
Variablen erhalten statt der Variablenprofile eine Darstellung: Steuerung als bedienbare _Aufzählung_, Soll-Position, Soll-Wendung, Helligkeit und Leistung als _Schieberegler_, sonst _Wertanzeige_; ebenso die Variablen mit Standardprofilen (`~Switch` als _Schalter_, `~UnixTimestamp` als _Datum/Uhrzeit_).
Bei Darstellungen legt das Modul keine Variablenprofile an; vorhandene bleiben erhalten und lassen sich im Experten-Bereich mit „Nicht mehr benutzte Variablenprofile löschen“ entfernen (nur Profile, die keine Variable mehr verwendet; Verwendung z. B. in Skripten wird nicht geprüft).
Voreinstellung: bei einer neu angelegten Instanz Darstellungen, bei bestehenden Instanzen weiterhin Variablenprofile. Eine eigene Darstellung bzw. ein eigenes Profil an einer Variable hat Vorrang.

#### Aktionen

| Bezeichnung                | Beschreibung |
| :------------------------- | :----------- |
| Status aktualisieren       | Abfragen des Status (z.B. Position, Aktivität) |
| Konfiguration anzeigen     | Experten-Bereich: Produkt, Kanal und (bei WebControl Pro) die vom Gerät gemeldeten Aktionen |
| Experten-Bereich           | außerdem Variablenprofile erneut einrichten bzw. nicht mehr benutzte löschen |
| Modul-Informationen, Ressourcenverbrauch | Panel _Protokollierung und Debug_ |

### Variablenprofile

Es werden folgende Variablenprofile angelegt (nur ohne Darstellungen, s. _[1]_ bei WaremaWMSDevice):
* Integer<br>
WaremaWMS.Activity,
WaremaWMS.ControlExtendRetract,
WaremaWMS.ControlOpenClose,
WaremaWMS.ControlUpDown,
WaremaWMS.Percentage,
WaremaWMS.Position,
WaremaWMS.Rotation,
WaremaWMS.State

## 6. Anhang

GUIDs
- Modul: `{275F8086-2BAE-0114-374B-B871E0564EAB}`
- Instanzen:
  - WaremaWMSIO: `{6A9BBD57-8473-682D-4ABF-009AE8584B2B}`
  - WaremaWMSConfig: `{657F43A7-9122-0568-5E0C-3301A6DFFAF5}`
  - WaremaWMSDevice: `{6A9BBD57-8473-682D-4ABF-009AE8584B2B}`
- Nachrichten:
  - `{A8C43E67-9C5C-8A22-1F46-69EC56138C81}`: an WaremaWMSIO
  - `{B78E405B-23E3-10A5-4B26-F24277883F96}`: an WaremaWMSConfig, WaremaWMSDevice

## 7. Versions-Historie

Siehe [CHANGELOG.md](CHANGELOG.md).
