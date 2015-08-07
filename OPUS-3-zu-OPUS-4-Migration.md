OPUS3.x-Instanz auf dem Server opus3.example.org soll migriert werden in OPUS4-Instanz auf dem Server opus4.example.org. 

**Hinweis:** Falls beide Instanzen auf dem selben Server laufen können die nachfolgenden `scp` Befehle durch einfache `cp` Befehle ersetzt werden; das Packen der Volltexte mittels `tar` kann ebenfalls entfallen.

# Vorbereitungen

## Generieren eines Opus3 XML Datenbank Dumps

Zunächst muss ein XML-Dump der OPUS3 Dokumente (Metadaten) erzeugt und auf den Server kopiert werden, auf dem die OPUS4 Installation liegt (in diesem Beispiel: opus4.example.org):

```
// Einloggen auf opus3.example.org
$ mysqldump --xml -u<user> -p<passwort> <database> > opus3_dump.xml
$ scp opus3_dump.xml <opus4user>@opus4.example.org:$BASEDIR/migration
```

## Volltextdateien packen

Anschließend werden die OPUS 3 Volltextdateien gepackt und ebenfalls auf den OPUS 4 Server kopiert.

```
// in das OPUS3-Instanzverzeichnis wechseln
$ tar cvfz volltexte.tar.gz ./volltexte/
$ scp volltexte.tar.gz <opus4user>@opus4.example.org:$BASEDIR/migration
```

**Hinweis:** Wenn mehrere OPUS 3 Volltextverzeichnisse existieren, so sind alle Verzeichnisse zu kopieren.

## Volltextdateien auspacken

Auf dem Zielsystem mit der OPUS 4 Instanz werden die Volltexte nun wieder entpackt.

```
//Einloggen auf opus4.example.org $ cd $BASEDIR/migration
$ tar xvfz volltexte.tar.gz
```

## Mapping von Sprachen und Dokumenttypen

OPUS4 liefert eine `migration_config.ini.template` mit aus. Sie liegt im Verzeichnis `$BASEDIR/ opus4/application/configs/` und muss nach ihrer Bearbeitung auch wieder dort gespeichert und die Endung 'template' entfernt werden. Diese Datei enthält ein Mapping der Sprachen und Dokumenttypen von OPUS3 nach OPUS4. Wurden in Ihrer OPUS3.x-Instanz Anpassungen bei den Dokumenttypen und/oder den Sprachen vorgenommen, sollten Sie vor der Migration überprüfen, ob das Mapping für Ihre Instanz korrekt ist. Gegebenenfalls müssen Zuordnungen geändert, ergänzt oder gelöscht werden. Ein Eintrag setzt sich wie folgt zusammen:

```
migration.doctype.<OPUS3-ID> = "<Bezeichnung des OPUS4-Dokumenttyps, z.B. report>"
```

Die ID-Nummern der Dokumentarten in Ihrer OPUS3.x-Instanz entnehmen Sie bitte der Datenbanktabelle resource_type_de. Eine Übersicht über die Beziehungen zwischen OPUS3.x und OPUS4-Dokumenttypen befindet sich im Anhang 207.
Nicht gelistete Mappings werden per default nach "other" gemappt. Diese Default-Einstellung ist konfigurierbar über den Schlüssel:

```
migration.doctype.default = other
```

Kann die Dokumentsprache nicht zweifelsfrei bestimmt werden, wird per Default nach "multiple" gemappt. Diese Regelung greift, wenn eine der folgenden Bedingungen zutrifft:

* im Opus3-Datensatz ist keine Dokumentsprache vorhanden
* Dokumentsprache ist uneindeutig (misc.)
* keine geeignete Sprache in Opus4 vorhanden

Diese Default-Einstellung ist konfigurierbar über den Schlüssel:

```
migration.language.default = "mul"
```

## Zugriffbeschränkungen für Volltexte

Die Migration von Zugriffsbeschränkungen für Volltexte aus Opus3 wird ebenfalls in der Datei `$BASEDIR/opus4/application/configs/migration_config.ini` angepasst. Die Einträge der Opus3 Datenbanktabelle bereiche_de werden auf Nutzerrollen abgebildet.

bereich_id=1 (uneingeschränktzer Zugriff) entspricht dabei per default der Nutzerrolle 'guest':

```
migration.role.1.name = "guest" 
migration.role.1.bereich = 1
```

Zugriffsbeschränkte Bereiche werden analog hinzugefügt:

```
migration.role.2.name = "campus" 
migration.role.2.bereich = 2
```

Den Zugriffschutz via IP oder IP-Range wird über weitere Konfigurationsparameter gesteuert. Definition einer IP-Range und einer IP:

```
migration.ip.1.name = "IP-Range Campus I" 
migration.ip.1.ip = 12.34.56.78-12.34.56.90 
migration.ip.2.name = "IP Campus II" 
migration.ip.2.ip = 12.34.56.789
```

Zuordnung von IP-Range und IP zu einer Nutzerrolle:

```
migration.role.2.ip.1 = "IP-Range Campus I" 
migration.role.2.ip.2 = "IP Campus II"
```

## Migration der Lizenzen

Die Modellierung der Lizenzen in Opus3 und OPUS4 weist auf Ebene der Datenbank viele Überschneidungen auf. In OPUS4 gibt es für jede Lizenz sechs Pflichtfelder. Für Lizenzen aus Opus3, bei denen diese Pflichtfelder nicht belegt sind, werden Defaultwerte verwendet. Diese können in der Datei `$BASEDIR/opus4/application/configs/migration_config.ini` angepasst werden.

```
migration.licence.active = 0
migration.licence.language = "deu"
migration.licence.link_licence = "http://creativecommons.org/licenses/"

migration.licence.mime_type = "text/html"

migration.licence.name_long = "Lizenzname"

migration.licence.pod_allowed = 0
```

Nach Abschluss der Migration sollten diese in der Administration angepasst werden. Es kann zu namentlichen Überschneidungen der migrierten Lizenzen aus Opus3 mit den Standardlizenzen in Opus4 kommen.

## Logging

Während der Migration wird eine Logdatei `$BASEDIR/opus4/scripts/migration/log/migration.log` angelegt, in die auftretende Fehler geschrieben werden. (Siehe Kapitel Fehlerbehandlung)

## Externe Bemerkungen

Die Migration der externen Bemerkungen wird ebenfalls in der Datei `$BASEDIR/opus4/application/configs/migration_config.ini` angepasst. Ist der Schlüssel

```
;migration.bem_extern = "enrichment"
```

auskommentiert, werden die Inhalte aus "bem_extern" als öffentlich-sichtbare Bemerkung (Note)
abgespeichert, andernfalls als Enrichment.

## Migration von Schlagwörtern

Die Migration der Schlagwörter (deutsch, englisch, swd) wird ebenfalls in der Datei `$BASEDIR/opus4/application/configs/migration_config.ini` angepasst. Per default ist der Schlüssel

```
;migration.subjects = "enrichment"
```

auskommentiert und alle Schlagwörter werden als einzelne Einträge (Subjects) abgespeichert. Durch Aktivierung des Parameters werden diese zusätzlich als bentzerdefinierte Felder gruppiert abgespeichert (s.a. "Benutzerdefinierte Felder").

**Hinweis:** 

Sämtliche Dateien in den Verzeichnissen

```
$BASEDIR/opus4/workspace/files/ 
$BASEDIR/opus4/workspace/tmp/ 
$BASEDIR/opus4/workspace/cache/
```

sowie die Logdatei 

```
$BASEDIR/opus4/scripts/migration/log/migration.log
```

werden vor der Migration durch das Migrationsskript entfernt. Die Datenbank wird vor der Migration durch das Migrationsskript gelöscht.  