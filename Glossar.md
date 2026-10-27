# Glossar: Raytracing
 
> **KI-Hinweis:** Dieses Glossar wurde mit Unterstützung von Claude (Anthropic) erstellt und vom Team geprüft.
 
Fachbegriffe, wie sie in Code, Architecture Notebook und Backlog von Photon verwendet werden. In Klammern steht, wo ein Begriff im Code auftaucht.
 
## Strahlen und Sicht
 
| Begriff | Bedeutung |
|---|---|
| **Raytracing** | Verfahren zur Bildberechnung: Für jedes Pixel wird ein Strahl vom Auge in die Szene verfolgt und aus dem ersten Treffer die Farbe bestimmt. |
| **Strahl** (`Ray`) | Halbgerade aus Ursprung und normierter Richtung; ein Punkt auf dem Strahl ist Ursprung + t · Richtung. |
| **Primärstrahl** | Strahl vom Projektionszentrum durch einen Pixelmittelpunkt in die Szene. |
| **Sekundärstrahl** | Strahl, der von einem Trefferpunkt ausgeht: Schatten-, Reflexions- oder Brechungsstrahl. |
| **Schattenstrahl** | Strahl vom Trefferpunkt zu einer Lichtquelle; trifft er vorher etwas, liegt der Punkt für dieses Licht im Schatten. |
| **Weltkoordinatensystem** | Rechtssystem, in dem die Szene liegt: +X rechts, +Y oben, +Z zum Betrachter. |
| **Sichtkoordinatensystem** (u, v, w) | Koordinatensystem der Bildebene: Ursprung in der Bildmitte, u + 1 = ein Pixel nach rechts, v + 1 = ein Pixel nach oben, w zeigt zum Betrachter. |
| **Projektionszentrum** | Punkt, von dem alle Primärstrahlen ausgehen („Auge“); wird in Sichtkoordinaten angegeben und liegt vor der Bildebene (w > 0). |
| **Bildebene** | Ebene w = 0 im Sichtkoordinatensystem, auf der die Pixel liegen. |
| **Sichtdefinition** (`Camera`) | Lage des Sichtkoordinatensystems in Weltkoordinaten, Bildgröße in Pixeln und Projektionszentrum. |
| **Homogene Koordinaten** | Darstellung mit vierter Komponente w, sodass Verschiebung, Drehung und Skalierung als eine 4×4-Matrix (`Matrix4x4`) ausgedrückt werden können. |
 
## Geometrie und Treffer
 
| Begriff | Bedeutung |
|---|---|
| **Primitive** (`IPrimitive`) | Grundform, die ein Strahl treffen kann; bei Photon zunächst nur Dreiecke. |
| **Mesh** (`Mesh`) | Menge von Dreiecken mit gemeinsamen Eckpunkten und genau einem Material. |
| **Schnittpunkttest** | Berechnung, ob und in welchem Abstand t ein Strahl ein Primitive trifft; nur der nächste Treffer ist sichtbar. |
| **Baryzentrische Koordinaten** | Gewichte (u, v, 1 − u − v), die einen Punkt im Dreieck als Mischung seiner drei Eckpunkte beschreiben; dienen zum Interpolieren von Normalen. |
| **Normale** | Vektor senkrecht zur Oberfläche. Die **geometrische Normale** steht senkrecht auf dem Dreieck, die **interpolierte Normale** wird aus den Eckpunktnormalen gemischt. |
| **Eckpunktnormale** | Normale an einem Eckpunkt, gemittelt aus den angrenzenden Dreiecken; Grundlage für Phong-Shading. |
 
## Licht und Material
 
| Begriff | Bedeutung |
|---|---|
| **Punktlichtquelle** (`PointLight`) | Lichtquelle ohne Ausdehnung mit Position und Intensität; erzeugt harte Schatten. |
| **Hintergrundstrahlung** (ambientes Licht) | Gleichmäßige Grundhelligkeit, damit Bereiche ohne direktes Licht nicht schwarz sind; Koeffizient `Ka`. |
| **Diffuse Reflexion** (Lambert) | Licht wird gleichmäßig in alle Richtungen gestreut; Helligkeit hängt vom Winkel zwischen Normale und Lichtrichtung ab; Koeffizient `Kd`. |
| **Spiegelnde Reflexion** (Phong) | Glanzlicht, das vom Blickwinkel abhängt; Koeffizient `Ks`, Schärfe über den Phong-Exponenten `Ns`. |
| **Phong-Shading** | Interpolation der Normalen über das Dreieck, damit gekrümmte Flächen glatt statt facettiert wirken. Nicht zu verwechseln mit dem Phong-Beleuchtungsmodell. |
| **Rekursives Raytracing** | Reflexions- und Brechungsstrahlen werden wie Primärstrahlen weiterverfolgt, bis eine maximale Tiefe erreicht oder der Beitrag zu klein ist. |
| **Brechung** | Richtungsänderung eines Strahls beim Übergang in ein anderes Material nach dem Snelliusschen Gesetz; Brechungsindex `Ni`. |
| **Totalreflexion** | Ab einem Grenzwinkel wird der Strahl beim Austritt aus einem dichteren Material vollständig reflektiert statt gebrochen. |
| **Transparenz** | Anteil des Lichts, der durch ein Material hindurchgeht; aus der Deckkraft `d` als 1 − d. |
 
## Beschleunigung und Robustheit
 
| Begriff | Bedeutung |
|---|---|
| **Beschleunigungsstruktur** (`IAccelerationStructure`) | Datenstruktur, die die Zahl der Schnittpunkttests pro Strahl stark reduziert. |
| **BVH** (`Bvh`) | Bounding Volume Hierarchy: Baum aus Hüllquadern; trifft ein Strahl einen Quader nicht, werden alle Dreiecke darin übersprungen. |
| **Bounding Box / AABB** (`Aabb`) | Achsenparalleler Quader, der ein Objekt vollständig umschließt; sehr schnell auf Treffer zu testen (Slab-Test). |
| **Epsilon** | Kleine Toleranz für Gleitkommavergleiche (`FloatComparison.Epsilon`), weil Rechenergebnisse nie exakt sind. |
| **Ray Acne** (Schattenakne) | Bildfehler durch Rundung: Ein Sekundärstrahl trifft seine eigene Ausgangsfläche. Wird durch einen kleinen Versatz des Startpunkts vermieden (`Ray.CreateOffset`). |
| **Framebuffer** (`FrameBuffer`) | Bildpuffer mit einem linearen Farbwert pro Pixel, in den der Renderer schreibt. |
 
## Dateiformate
 
| Begriff | Bedeutung |
|---|---|
| **OBJ** | Textformat für 3D-Modelle: Eckpunkte (`v`), Normalen (`vn`), Flächen (`f`) und Materialverweise (`mtllib`, `usemtl`). |
| **MTL** | Begleitformat zu OBJ mit Materialeigenschaften (`Ka`, `Kd`, `Ks`, `Ns`, `d`, `Ni`, `illum`). |
| **Sichtdatei** | Datei im gruppenübergreifend abgestimmten Format, die eine Sichtdefinition speichert. |
 