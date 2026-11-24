# Schichtenarchitektur – Zusammenspiel der Schichten

Photon ist in drei Schichten aufgeteilt. Abhängigkeiten zeigen **nur nach unten**:

| Schicht | Projekt | Aufgabe | darf abhängen von |
|---|---|---|---|
| 1 · Präsentation & Plattform | `Photon.App` | Fenster, Eingaben, OpenGL-Vorschau, PNG-Datei, Logging, Programmstart | `Photon.Application`, `Photon.Core`, UI-/Grafikbibliotheken |
| 2 · Präsentationslogik | `Photon.Application` | ViewModels: UI-Zustand, Befehle, Ablaufsteuerung | `Photon.Core` |
| 3 · Kern / Domäne | `Photon.Core` | Geometrie, OBJ/MTL-Import, Raytracing, Bildpuffer | nichts aus Photon |

Die Regeln für Schicht 2 und 3 prüft `scripts/check-architecture.sh` in der CI.

**Inhalt**
1. [Schichten- und Abhängigkeitsdiagramm](#1-schichten--und-abhängigkeitsdiagramm)
2. [Kommunikation zur Laufzeit](#2-kommunikation-zur-laufzeit)
3. [Sequenzdiagramm: Gesamtablauf über alle Schichten](#3-sequenzdiagramm-gesamtablauf-über-alle-schichten)

## 1. Schichten- und Abhängigkeitsdiagramm

Statische Sicht (Projekt-Referenzen beim Kompilieren). Rot gestrichelt sind die **verbotenen** Richtungen.

Ein Sonderfall ist der PNG-Export, ein Beispiel für **Dependency Inversion**: Das Interface `IImageExporter` liegt in `Photon.Core`, die Implementierung `SkiaImageExporter` in `Photon.App`. Das ViewModel kennt nur das Interface und bekommt die Implementierung im Konstruktor übergeben. So kann `Photon.Application` Bilder speichern lassen, ohne SkiaSharp zu kennen.

Jede Schicht hat ihr eigenes Testprojekt (`Photon.Core.Tests`, `Photon.Application.Tests`, `Photon.App.Tests`).

```mermaid
flowchart TB
  subgraph L1["Schicht 1 · Präsentation & Plattform"]
    APP["<b>Photon.App</b><br/>Views · Imaging · Logging<br/>Platform.OpenGL · Platform.Skia"]
    APPLIB(["Avalonia · OpenTK · SkiaSharp<br/>MS.Extensions.Logging (+Console)"])
    APP --- APPLIB
  end
  subgraph L2["Schicht 2 · Präsentationslogik (MVVM)"]
    APPL["<b>Photon.Application</b><br/>ViewModels: MainWindowViewModel · LightViewModel"]
    APPLLIB(["CommunityToolkit.Mvvm<br/>MS.Extensions.Logging.Abstractions"])
    APPL --- APPLLIB
  end
  subgraph L3["Schicht 3 · Kern / Domäne (UI-unabhängig)"]
    CORE["<b>Photon.Core</b><br/>Geometry · Imaging · InputOutput<br/>Mathematics · Rendering · Scenes"]
    CORELIB(["MS.Extensions.Logging.Abstractions"])
    CORE --- CORELIB
  end

  APP ==>|"ProjectReference"| APPL
  APP ==>|"ProjectReference"| CORE
  APPL ==>|"ProjectReference"| CORE

  APP -. "implementiert IImageExporter<br/>(SkiaImageExporter)" .-> CORE

  APPL -. "✗ verboten: Avalonia, OpenTK,<br/>SkiaSharp, Photon.App" .-x APP
  CORE -. "✗ verboten: UI-Bibliotheken,<br/>Photon.Application, Photon.App" .-x APPL


  linkStyle 7,8 stroke:#d62728,color:#d62728,stroke-dasharray:5 5
```

## 2. Kommunikation zur Laufzeit

Wie die Teile zur Laufzeit Daten und Aufrufe austauschen:

| Nr. | Mechanismus | Richtung | Beispiele |
|---|---|---|---|
| ① | **Data Binding** (XAML) | View ⇄ ViewModel | `RenderWidth`, `StatusText`, `Light.PositionX` |
| ② | **Commands** (`[RelayCommand]`) | View → ViewModel | `StartRenderCommand`, `AddLightCommand` |
| ③ | **`INotifyPropertyChanged`** im Code-Behind | ViewModel → View | `CameraOrientation`, `PreviewLight`, `RenderResult` |
| ④ | **Direkter Methodenaufruf** | View → ViewModel | `LoadModelAsync`, `SavePngAsync`, `RotateCamera` |
| ⑤ | **Interface / Dependency Injection** | ViewModel → (Core-Interface) → App | `IImageExporter.ExportPngAsync` |

Das ViewModel ruft die View nie direkt auf. Es meldet nur Änderungen (③). Mit `Photon.Core` spricht es über normale Methodenaufrufe. Aufwendige Arbeit (Import, Raytracing, PNG-Kodierung) läuft per `Task.Run` im Thread-Pool, Ergebnisse werden nach dem `await` auf dem UI-Thread veröffentlicht.

```mermaid
flowchart TB
  subgraph APP["Photon.App"]
    direction LR
    XAML["MainWindow.axaml<br/><i>Bindings & Commands</i>"]
    MWCS["MainWindow.axaml.cs<br/><i>Code-Behind</i>"]
    MPC["ModelPreviewControl<br/><i>OpenGL-Vorschau</i>"]
    FBB["FrameBufferBitmap"]
    SIE["SkiaImageExporter"]
  end
  subgraph APPL["Photon.Application"]
    direction LR
    VM["MainWindowViewModel"]
    LVM["LightViewModel"]
  end
  subgraph CORE["Photon.Core"]
    direction LR
    IMP["ObjMtlImporter"]
    RT["RayTracer"]
    SC["Scene · Camera · Lighting"]
    FB["FrameBuffer"]
    PL["PointLight"]
    IEX{{"«interface»<br/>IImageExporter"}}
    SRGB["SrgbConverter"]
  end

  XAML <==>|"① Data Binding<br/>(TwoWay: RenderWidth, Light.PositionX, …)"| VM
  XAML ==>|"② Commands<br/>StartRender, AddLight, ResetCamera, …"| VM
  XAML <==>|"Data Binding"| LVM
  VM -.->|"③ INotifyPropertyChanged<br/>CameraOrientation, CameraZoom,<br/>PreviewLight, RenderResult"| MWCS
  MWCS -->|"④ Direkter Aufruf<br/>LoadModelAsync, SavePngAsync,<br/>RotateCamera, CameraZoom ="| VM
  MWCS -->|"Geometry, UpdateCamera,<br/>UpdateLight"| MPC
  MWCS -->|"Create(RenderResult)"| FBB

  VM -->|"Task.Run → Load()"| IMP
  VM -->|"«create»"| SC
  VM -->|"Task.Run → Render()"| RT
  RT -->|"SetPixel, MarkRowCompleted"| FB
  LVM -->|"ToPointLight()"| PL
  VM -->|"⑤ ExportPngAsync()"| IEX
  SIE -. "implementiert" .-> IEX
  FBB --> SRGB
  SIE --> SRGB
```

## 3. Sequenzdiagramm: Gesamtablauf über alle Schichten

Der typische Weg eines Benutzers vom OBJ-Modell zum gespeicherten PNG, mit allen beteiligten Klassen, gruppiert nach Schicht. Die Detailabläufe stehen in den Diagrammen der einzelnen Schichten.

```mermaid
sequenceDiagram
  autonumber
  actor U as Benutzer
  box rgba(200,120,255,0.10) Photon.App
    participant MW as MainWindow
    participant MPC as ModelPreviewControl
    participant FBB as FrameBufferBitmap
    participant SIE as SkiaImageExporter
  end
  box rgba(80,200,160,0.12) Photon.Application
    participant VM as MainWindowViewModel
  end
  box rgba(80,140,255,0.10) Photon.Core
    participant IMP as ObjMtlImporter
    participant RT as RayTracer
    participant FB as FrameBuffer
    participant SRGB as SrgbConverter
  end

  rect rgba(127,127,127,0.08)
    note over U,SRGB: 1 · Modell importieren
    U->>MW: Klick „Import“ → OBJ-Datei wählen
    MW->>+VM: LoadModelAsync(path)
    VM->>+IMP: Task.Run → Load(path)
    IMP-->>-VM: ImportResult(Model, Warnings)
    VM-->>MW: StatusText (Binding)
    VM-->>-MW: Model
    MW->>MPC: Geometry = model
    MPC->>MPC: OnOpenGlRender → UploadModel(), Render()
  end

  rect rgba(127,127,127,0.08)
    note over U,SRGB: 2 · Szene einstellen (Kamera, Licht)
    U->>MW: Rechtsklick + Ziehen / Mausrad / Licht-Felder
    MW->>VM: RotateCamera(), CameraZoom =, Light.* (Binding)
    VM-->>MW: PropertyChanged(CameraOrientation / PreviewLight)
    MW->>MPC: UpdateCamera() / UpdateLight()
  end

  rect rgba(127,127,127,0.08)
    note over U,SRGB: 3 · Raytracing
    U->>MW: Klick „Render“
    MW->>+VM: StartRenderCommand (Binding)
    VM->>VM: CreateRenderScene() → Scene(Model, Lighting, Camera)
    VM->>FB: new FrameBuffer(w, h)
    VM->>+RT: Task.Run → Render(scene, settings, target)
    RT->>FB: SetPixel / MarkRowCompleted (je Zeile)
    RT-->>-VM: fertig
    VM->>VM: RenderResult = target, IsResultVisible = true
    VM-->>-MW: PropertyChanged(RenderResult)
    MW->>+FBB: Create(RenderResult)
    FBB->>SRGB: ToByte(linear) je Kanal
    FBB-->>-MW: WriteableBitmap → Image.Source
  end

  rect rgba(127,127,127,0.08)
    note over U,SRGB: 4 · PNG exportieren
    U->>MW: Klick „Save PNG“ → Speicherort wählen
    MW->>+VM: SavePngAsync(path)
    VM->>+SIE: ExportPngAsync(RenderResult, path) über IImageExporter
    SIE->>SRGB: ToByte(linear) je Kanal (Task.Run)
    SIE->>SIE: SKBitmap → PNG kodieren → Datei schreiben
    SIE-->>-VM: Task abgeschlossen
    VM-->>-MW: StatusText = "Saved render.png."
  end
```
