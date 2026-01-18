### Projekt Car4You ‐ UX UI Design

Willkommen im offiziellen Projekt-Wiki von **Car4You**.
Dieses Repository dokumentiert die Entwicklung eines benutzerfreundlichen Online-Mietformulars für Fahrzeuge, das wir im Rahmen des **Moduls 322** an der Berufsbildungsschule Winterthur (BBW) realisiert haben.

---

## 📋 Projekt-Steckbrief

| **Projektname** | Car4You - Fahrzeug-Mietformular |
| **Modul** | 322 - UI-UX (Projekt) |
| **Schule** | Berufsbildungsschule Winterthur (BBW) |
| **Lehrperson** | Henry Jörg |
| **Team** | Partnerarbeit (Erë-Blin + Matteo) |
| **Datum** | 2025/2026 |

---

## 🎯 Die Aufgabenstellung
Die Aufgabe bestand darin, ein **digitales Formular zur Fahrzeugmiete** zu entwickeln. Im Gegensatz zu reinen Programmier-Projekten lag der Fokus hierbei explizit auf der **User Experience (UX)** und der Auswahl geeigneter **UI-Komponenten**.

**Das Kernziel:**
> "Das Formular soll eine einfache, effiziente und benutzerfreundliche Erfassung der Daten ermöglichen. Ziel ist es, durch den bewussten Einsatz geeigneter UI-Komponenten (z. B. Dropdowns, Radiobuttons, Slider) eine positive Nutzererfahrung zu schaffen."

### Anforderungen an das Formular
Das Endprodukt muss folgende Kriterien erfüllen:
1.  **Effizienz:** Der Nutzer soll schnell zum Ziel kommen (wenig Klicks).
2.  **Fehlertoleranz:** Eingabefehler sollen vermieden oder klar kommuniziert werden.
3.  **Vollständigkeit:** Das Formular muss eine komplette Reservation ermöglichen (inkl. Personendaten, Fahrzeugwahl, Extras).

---

## 🛠️ Technologie & Rahmenbedingungen
Gemäss den Vorgaben haben wir folgende Technologien eingesetzt:

* **Frontend:** React (Vite)
* **Routing:** React Router DOM (Single Page Application)
* **Styling:** CSS (Custom Styling)
* **Prototyping:** Excalidraw [Link zu Excalidraw](https://excalidraw.com/#room=12c03715119ae5bdd58b,-kX9gjDEm0QXa0rm8uHQWg)

---

## 📚 Wiki-Inhalt (Navigation)
Hier findest du die Dokumentation zu den einzelnen Projektschritten:

### [1. Analyse & Benchmarking](https://github.com/Matteo-Italiano/Car4You/wiki/1.-Analyse)
Wir haben bestehende Lösungen (Sixt, Hertz) analysiert, um Best Practices für unser Design zu finden.

### [2. Design & Personas](https://github.com/Matteo-Italiano/Car4You/wiki/2.-Design-&-Personas)
Hier stellen wir unsere Zielgruppen ("Markus" und "Lena") vor und zeigen die Wireframes (Skizzen) unserer Anwendung.

### [3. Technische Umsetzung](https://github.com/Matteo-Italiano/Car4You/wiki/3.-Technische-Umsetzung)
Detaillierte Beschreibung unseres React-Codes, der Komponenten-Struktur und wie wir Herausforderungen (z. B. den Budget-Slider) gelöst haben.

### [4. Variantenvergleich](https://github.com/Matteo-Italiano/Car4You/wiki/4.-Variantenvergleich)
Ein Vergleich zweier UI-Komponenten, um die beste UX-Lösung zu ermitteln.

### [5. Usability-Test](https://github.com/Matteo-Italiano/Car4You/wiki/5.-Usability-Test)
Ergebnisse aus dem Testing mit einer anderen Gruppe und daraus abgeleitete Verbesserungen.

---

## 💡 Spezielle Features unserer Lösung
Um die Anforderungen optimal zu erfüllen, haben wir folgende UX-Elemente implementiert:
* **Budget-Slider:** Um schnell Fahrzeuge in einer Preisklasse zu filtern.
* **Smart Search:** Dropdown-Vorschläge für Abholorte.
* **Sticky Summary:** Eine Zusammenfassung, die beim Scrollen immer sichtbar bleibt.
* **Prioritäten-Check:** Eine spezielle Abfrage der Kundenwünsche (Preis vs. Komfort).