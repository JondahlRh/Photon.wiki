# Produktvision – Photon

**Photon** ist ein modularer, leistungsfähiger und plattformübergreifender Raytracer für Windows, Linux und macOS.

Unser Ziel ist es, eine Raytracing-Anwendung zu entwickeln, die eine **hohe Bildqualität, gute Performance und einfache Bedienbarkeit** miteinander verbindet. Anwender sollen bestehende 3D-Modelle im OBJ-/MTL-Format importieren, ihre Szene konfigurieren und anschließend realistische Bilder durch Raytracing erzeugen können.

Eine integrierte **3D-Preview** ermöglicht es, Kamera, Lichtquellen und Szene bereits vor dem eigentlichen Rendering interaktiv einzustellen. Dadurch soll Photon trotz der komplexen Berechnungen eines Raytracers übersichtlich und intuitiv bedienbar bleiben.

Die Software wird von Beginn an **modular und erweiterbar** aufgebaut. Rendering-Core, Benutzeroberfläche, Import, Export und weitere Komponenten werden klar voneinander getrennt. Dadurch können zukünftig neue Materialien, Rendering-Verfahren und Optimierungen ergänzt werden, ohne die gesamte Anwendung neu strukturieren zu müssen.

Die erste Version von Photon setzt auf eine **plattformunabhängige CPU-basierte Berechnung in C#**. Durch Multithreading und Beschleunigungsstrukturen wie Bounding Volume Hierarchies (BVH) soll eine gute Rendering-Performance erreicht werden. Typische Demonstrationsszenen sollen dabei möglichst innerhalb von etwa **einer Minute** berechnet werden können. Eine spätere GPU-Beschleunigung ist als mögliche Erweiterung vorgesehen.

## Technische Leitlinien

- **Plattformübergreifend:** Windows, Linux und macOS
- **Programmiersprache:** C#
- **Modulare Architektur:** Trennung von Rendering-Core, UI, Import, Export und weiteren Komponenten
- **3D-Preview:** Konfiguration von Kamera, Licht und Szene vor dem Rendering
- **Import:** Unterstützung von OBJ- und MTL-Dateien
- **Export:** Speicherung der Ergebnisse in gängigen Bildformaten
- **Performance:** Multithreading und Beschleunigungsstrukturen wie BVH
- **Performance-Ziel:** typische Demonstrationsszenen möglichst in etwa einer Minute
- **Logging:** nachvollziehbare Informationen über Rendering-Vorgänge, Fehler und Performance
- **Benutzerfreundlichkeit:** einfache Bedienung trotz komplexer interner Berechnungen
- **Erweiterbarkeit:** neue Materialien, Rendering-Verfahren und Optimierungen sollen einfach ergänzt werden können
- **GPU-Beschleunigung:** zunächst CPU-basiert und plattformunabhängig, später optional erweiterbar

## Zusammenarbeit und Dokumentation

Die Entwicklung erfolgt gemeinsam über **GitHub**. Versionsverwaltung und Code-Reviews unterstützen eine strukturierte Zusammenarbeit im Team. Die technische Dokumentation wird zentral im **GitHub Wiki** gepflegt, während **GitHub Boards** zur Planung und Nachverfolgung der Aufgaben eingesetzt werden.

## Zielbild

Am Ende des Projekts soll mit Photon eine **stabile, performant arbeitende und technisch sauber strukturierte Raytracing-Anwendung** entstehen. Photon soll nicht lediglich Bilder erzeugen, sondern gleichzeitig zeigen, wie sich komplexe Rendering-Verfahren durch eine modulare Architektur, gezielte Optimierungen und eine benutzerfreundliche Oberfläche zu einer erweiterbaren Anwendung verbinden lassen.
