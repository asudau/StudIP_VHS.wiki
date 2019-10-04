## Gesamtaufgaben

| Aufgabenbeschreibung  |Verantwortliche | vsl. erledigt bis | Erledigt | Externe Beauftragung erforderlich |
|---|---|---|---|---|
| Stud.IP Update auf 4.x | ELAN | 02-2020| | NEIN |
|Intranet-Dozenten|ELAN (Umsetzung), kvhs Ammerland (Tests und Anforderungen)|?||NEIN|
|Intranet für alle Standorte| Standorte (Anforderungen), ELAN (Konfiguration)| |NEIN|
|Kuferanbindung|wird individuell geprüft||||
|Anwesenheitstool||||JA|


## Detailaufgaben/Tickets
| Beschreibung |Issue | vsl. erledigt bis | Erledigt | Externe Beauftragung erforderlich |
|---|---|---|---|---|
| Nutzerfilter in Urlaubsansicht | [#46](https://github.com/asudau/StudIP_VHS/issues/46) | 12-2019| | NEIN |
| Personen aus Intranet austragen | [#49](https://github.com/asudau/StudIP_VHS/issues/49) | 12-2019| | NEIN |












## Technische Anmerkungen

Anpassungen die erforderlich sind:  
* app/controllers/questoinnaire.php Zeile 528 auskommentieren  

throw new RuntimeException('widget_action must be relayed');
