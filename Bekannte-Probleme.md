**HOME ASSISTANT 17TRACK DEUTSCH**

### Probleme melden

Probleme mit diesem Projekt können im Bereich „Issues“ auf GitHub gemeldet werden.  
Hier lassen sich ggf. Lösungen zu bekannten Problemen finden.

### Probleme bei der Übersetzung

#### Fehlende Übersetzung

Eigene Übersetzungen können in den Dateien in folgender Zeile ergänzt werden:  
``{% elif info_text == "Original" %} Übersetzung``

_Beispiel:_  
``{% elif info_text == "Shipment delivered" %} Sendung zugestellt``

#### Bestimmte „Originale“ werden nicht erkannt

Diese Beginnen laut HA mit ">-[br]Text" im Atribut
* Wenn dieser Fehler auftritt, wird die Original-Sprache angezeigt, obwohl eine Übersetzung vorliegt.
