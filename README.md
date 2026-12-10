# Text-RPG

Deutschsprachiges postapokalyptisches Textabenteuer mit Python und PyQt6. Entscheidungen führen zu unterschiedlichen Szenen. Die Desktop-Oberfläche zeigt den Text schrittweise an und bietet einen Neustart sowie Einstellungen für Musiklautstärke und Textgeschwindigkeit.

## Lokal starten

Die folgenden Befehle im Repository-Ordner mit Python 3 und einer virtuellen Umgebung ausführen.

```bash
python -m pip install PyQt6
python rpg.py
```

[`rpg.py`](rpg.py) lädt die Szenen und Entscheidungen aus [`story.txt`](story.txt). Die Szene `Start` ist der Einstieg. Zeilen mit `->` verknüpfen einen Entscheidungstext mit einer Zielszene.

### Musik, Klicksound und Hintergrund

Hintergrundmusik, Klicksound und Papierhintergrund liegen in [`assets/`](assets/) und werden beim Start automatisch geladen.

## Prüfen

Zum Ausprobieren die Startszene öffnen, eine Entscheidung wählen und über **Neu starten** zum Einstieg zurückkehren. Das Repository enthält keine automatisierte Testsuite.

[Lizenzdatei (CC0 1.0)](LICENSE)
