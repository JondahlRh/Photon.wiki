# Style Guide – Projekt Photon

Dieser Leitfaden definiert verbindliche Konventionen für die Zusammenarbeit im Team, den Umgang mit Git und GitHub sowie das Schreiben von sauberem, wartbarem C#-Code.

---

## Sprache

- **Englisch:**
  - Gesamter Quellcode (Klassen-, Variablen- und Methodennamen)
  - Code-Dokumentation (XML-Docs) und Inline-Kommentare
  - Commit-Nachrichten, Branch-Namen und PR-Titel
- **Deutsch:**
  - Kommunikation in GitHub Issues, Pull-Request-Beschreibungen und Review-Kommentaren
  - Projektdokumentation und Meilensteinberichte

---

## GitHub & Versionsverwaltung

### Branches

- **`main`:** Enthält ausschließlich stabile, lauffähige Release-Stände. Aktualisierungen erfolgen gebündelt nach jedem Sprint.
- **`dev`:** Zentraler Integrations-Branch für die laufende Entwicklung.
- **`feature/<beschreibung>`:** Für einzelne Aufgaben oder User Stories (z. B. `feature/obj-parser`, `feature/phong-shading`). Zweigt immer von `dev` ab.

### Commits

- **Sprache & Zeitform:** Englisch, im Präsens (Imperativ), prägnant formuliert.
  - _Beispiele:_ `implement gui layout`, `add ray triangle intersection`, `fix normal vector normalization`
- Commit-Nachrichten sollen beschreiben, **was** geändert wurde und **warum**.

### Merges & Pull Requests (PRs)

- Alle Änderungen fließen ausschließlich über **Pull Requests gegen `dev`** ein.
- **Vier-Augen-Prinzip:** Jeder PR erfordert das Review und die Freigabe (Approval) von mindestens einem weiteren Teammitglied.
- **Merge-Strategie:**
  - **Feature $\rightarrow$ `dev`:** Immer via **Squash and Merge**. Fasst Zwischen-Commits zu einem sauberen Commit zusammen und hält die Historie auf `dev` aufgeräumt.
  - **`dev` $\rightarrow$ `main`:** Regulärer **Merge-Commit** (ohne Squash) zum Sprint-Abschluss. Das Release wird vom gesamten Team gemeinsam durchgeführt.
- **Review-Checkliste (Definition of Done im PR):**
  - Der Code kompiliert lokal fehlerfrei und ohne Warnungen.
  - Automatische Tests laufen erfolgreich durch.
  - CSharpier wurde ausgeführt (einheitliche Formatierung).
  - Relevante Dokumentation und der Datei-Header (Autor/KI) sind gepflegt.
  - Kurze Code-Vorstellung bzw. Walkthrough bei größeren Änderungen.

---

## Code & C#-Richtlinien

Wir orientieren uns grundsätzlich an den offiziellen **Microsoft C# Coding Conventions**.

- **C#-Features:**
  - **`var`:** Bevorzugte Verwendung von `var`, wenn der resultierende Typ offensichtlich ist oder durch die Zuweisung klar hervorgeht (z. B. `var ray = new Ray();`).
    - _Ausnahme bei Fließkommazahlen:_ Den Typ immer durch explizite Typisierung oder Suffixe absichern, um ungewolltes Casting zu `double` zu vermeiden (z. B. `float scale = 1.0f;` oder `var scale = 1.0f;` statt `var scale = 1.0;`).
  - **Nullable Reference Types:** Nullable-Prüfung ist im gesamten Projekt aktiviert (`<Nullable>enable</Nullable>`). Mögliche Null-Werte müssen explizit typisiert (`Type?`) und behandelt werden.
  - **File-scoped Namespaces:** Vermeidung unnötiger Einrückungsebenen durch `namespace Photon.Core;`.
- **Standard-Bibliotheken:**
  - Bevorzugt performante Standard-Typen nutzen (z. B. `System.Numerics.Vector3`, `System.Numerics.Matrix4x4`), statt eigene mathematische Basistypen neu zu erfinden.
- **Numerik & Grafik-Konventionen:**
  - **Koordinatensystem:** Das Gesamtsystem nutzt ein striktes **Rechtssystem** ($+X$ = rechts, $+Y$ = oben, $+Z$ = zum Betrachter).
  - **Fließkomma-Vergleiche:** Keine direkten Gleichheitsprüfungen (`a == b`). Vergleiche immer mit Toleranzwerten (Epsilon) durchführen.
  - **Ray Acne:** Sekundärstrahlen (z. B. Schattenstrahlen) müssen immer mit einem kleinen Epsilon-Versatz entlang der Flächennormale starten, um Selbstverschattung durch Rundungsfehler zu verhindern (`hitPoint + normal * Epsilon`).
- **2-Schichten-Architektur:**
  - `Photon.Core` (Rendering, Geometrie, Parser) darf **keinerlei Abhängigkeiten** zu UI-Bibliotheken besitzen und muss eigenständig kompilierbar sein.

### Formatierung

- **Formatter:** Einheitliche Formatierung über **CSharpier** unter Verwendung der Standardkonfiguration (Default).
- **Zeilenenden:** Um Probleme zwischen Windows, macOS und Linux zu vermeiden, erzwingt eine `.gitattributes`-Datei im Projekt-Root einheitliche LF-Zeilenenden.

### Namenskonventionen

| Element                                  | Konvention                           | Beispiel                          |
| :--------------------------------------- | :----------------------------------- | :-------------------------------- |
| **Klassen, Structs, Enums**              | `PascalCase`                         | `RayTracer`, `MaterialType`       |
| **Methoden**                             | `PascalCase`                         | `IntersectRay()`, `RenderScene()` |
| **Properties & Events**                  | `PascalCase`                         | `Origin`, `MaxReflectionDepth`    |
| **Public Fields & Konstanten (`const`)** | `PascalCase`                         | `Epsilon`, `DefaultColor`         |
| **Interfaces**                           | `IPascalCase` (Präfix `I`)           | `IShape`, `ILightSource`          |
| **Methoden-Parameter**                   | `camelCase`                          | `rayOrigin`, `maxDistance`        |
| **Lokale Variablen**                     | `camelCase`                          | `hitPoint`, `surfaceNormal`       |
| **Private / Protected Instanz-Felder**   | `_camelCase` (führender Unterstrich) | `_sceneObjects`, `_camera`        |

---

## Kommentare & Dokumentation

Grundsätzlich gilt der Grundsatz: **Code soll selbsterklärend sein.** Sprechende Klassen-, Methoden- und Variablennamen machen die meisten Inline-Kommentare überflüssig.

Es gelten folgende Ausnahmen und Vorgaben:

### 1. Datei-Header (Pflicht gem. Prüfungsanforderung)

Jede neu erstellte C#-Datei beginnt mit einem standardisierten Header zur Dokumentation von Autorenschaft und KI-Einsatz:

```csharp
// -----------------------------------------------------------------------------
// Author:        [Name / GitHub-Handle]
// AI Assistance: [None / GitHub Copilot for boilerplate / ChatGPT for math derivation / etc.]
// -----------------------------------------------------------------------------
```

### 2. Public Core-APIs (XML-Dokumentation)

Schichtenübergreifende Schnittstellen, zentrale Interfaces und öffentliche Methoden (z. B. `IRenderer`, `SceneLoader`, `Ray`) werden mit XML-Dokumentationskommentaren versehen:

```csharp
/// <summary>
/// Calculates the intersection between a ray and a 3D triangle using the Möller-Trumbore algorithm.
/// </summary>
/// <param name="ray">The incoming ray in world coordinates.</param>
/// <param name="hitInfo">Contains details about the hit point if an intersection occurs.</param>
/// <returns><c>true</c> if the ray intersects the triangle; otherwise, <c>false</c>.</returns>
```

### 3. Mathematische Formeln & Grafik-Konventionen

Komplexe Algorithmen und mathematische Herleitungen (z. B. Fresnel-Gleichungen, Snellius-Brechung, Phong-Beleuchtung, Schnittberechnungen) dürfen und sollen mit kurzen Inline-Kommentaren (`//`) und ggf. Literatur-/Formelreferenzen versehen werden.

```csharp
// Reflection vector: R = 2 * (N · L) * N - L (Phong Reflection Model)
var reflectDir = (2f * Vector3.Dot(normal, lightDir) * normal) - lightDir;
```

---

## Tests

(?)

## Dateien
