**HOME ASSISTANT 17TRACK DEUTSCH**

### Probleme melden

Probleme mit diesem Projekt können im Bereich [„Issues“ auf GitHub](https://github.com/KLiNG0NE/Home_Assistant_17TRACK_deutsch/issues) gemeldet werden.  
Hier lassen sich ggf. Lösungen zu bekannten Problemen finden.

### Probleme bei der Übersetzung

#### 1. Fehlende Übersetzung

Eigene Übersetzungen können in den Dateien in folgender Zeile ergänzt werden:  
``{% elif info_text == "Original" %} Übersetzung``

_Beispiel:_  
``{% elif info_text == "Shipment delivered" %} Sendung zugestellt``

#### 2. Bestimmte „Original“-Audrücke werden nicht erkannt

Dieser Fehler tritt auf, wenn der Ausdruck innerhalb des Attributs der Integration besonders formatiert ist:  
``>-``  
``Infotext``

* Wenn dieser Fehler auftritt, wird die Original-Sprache angezeigt, obwohl eine Übersetzung vorliegt.

---

<sub>Created with&nbsp;❤️ and&nbsp;⚓ by [KLiNG0NE](https://github.com/KLiNG0NE/) in&nbsp;2024</sub>
