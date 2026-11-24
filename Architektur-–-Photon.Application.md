# Photon.Application

`Photon.Application` enthält die **ViewModels**. Sie halten den Zustand der Oberfläche, nehmen Befehle der View entgegen und rufen dafür `Photon.Core` auf. Die Schicht kennt **keine UI-Bibliothek** (Avalonia, OpenTK, SkiaSharp) und **nicht** `Photon.App`.

Externe Abhängigkeiten: `CommunityToolkit.Mvvm` (Source-Generatoren `[ObservableProperty]`, `[RelayCommand]`) und `Microsoft.Extensions.Logging.Abstractions`.

**Inhalt**
1. [Klassendiagramm](#1-klassendiagramm)
2. [Zustandsdiagramm: Arbeitsablauf des MainWindowViewModel](#2-zustandsdiagramm-arbeitsablauf-des-mainwindowviewmodel)
3. [Zustandsdiagramm: Punktlicht](#3-zustandsdiagramm-punktlicht)
4. [Sequenzdiagramm: Modell importieren](#4-sequenzdiagramm-modell-importieren)
5. [Sequenzdiagramm: Rendern](#5-sequenzdiagramm-rendern)
6. [Sequenzdiagramm: PNG speichern](#6-sequenzdiagramm-png-speichern)
7. [Sequenzdiagramm: Punktlicht bearbeiten](#7-sequenzdiagramm-punktlicht-bearbeiten)

## 1. Klassendiagramm

Beide ViewModels erben von `ObservableObject`. Properties mit `[ObservableProperty]` lösen `PropertyChanged` aus, Methoden mit `[RelayCommand]` werden zu `…Command`-Properties, an die die View bindet.

- `MainWindowViewModel` **besitzt** den `RayTracer` (Komposition) und **nutzt** den `IImageExporter` nur über das Interface. Die konkrete Implementierung kommt per Konstruktor aus `Photon.App` (Dependency Injection, siehe Schichtendiagramm).
- `Scene`, `Camera` und `Lighting` werden bei jedem Rendern neu erzeugt (`CreateRenderScene()`), es gibt keine dauerhafte Referenz darauf.
- Klassen mit dem Stereotyp `«Photon.Core»` sind nur so weit gezeigt, wie das ViewModel sie benutzt.

> ¹ Diese Properties sind im UI gebunden, fließen aber (Stand `dev`) **nicht** ins Raytracing ein: `CreateRenderScene()` nutzt nur `CameraOrientation`, `CameraZoom`, `RenderWidth`/`RenderHeight` und `PreviewLight`, und `RayTracer.Render` bekommt immer `RenderSettings.Default`. `SamplesPerPixel` und `MaxRecursionDepth` werden nur geloggt, `PreviewTriangle` wird nirgends verwendet.

```mermaid
classDiagram
  direction LR

  class ObservableObject {
    <<CommunityToolkit.Mvvm>>
    +PropertyChanged event
    #SetProperty()
  }

  class MainWindowViewModel {
    <<sealed partial>>
    -ILogger~MainWindowViewModel~ _logger
    -IImageExporter? _imageExporter
    -RayTracer _renderer
    -Model? _loadedModel
    +LightViewModel? Light
    +bool HasLight
    +PointLight? PreviewLight
    +FrameBuffer? RenderResult
    +Quaternion CameraOrientation
    +double CameraZoom
    +int RenderWidth
    +int RenderHeight
    +string ModelPath
    +string StatusText
    +double ProgressPercent
    +bool IsResultVisible
    +bool HasRenderResult
    +float CameraPos XYZ ¹
    +float TargetPos XYZ ¹
    +float UpPos XYZ ¹
    +double CameraYaw, CameraPitch ¹
    +float FieldOfView ¹
    +int SamplesPerPixel ¹
    +int MaxRecursionDepth ¹
    +Triangle PreviewTriangle ¹
    +IAsyncRelayCommand StartRenderCommand
    +IRelayCommand EditSceneCommand
    +IRelayCommand ShowResultCommand
    +IRelayCommand ResetCameraCommand
    +IRelayCommand AddLightCommand
    +IRelayCommand RemoveLightCommand
    +MainWindowViewModel()
    +MainWindowViewModel(ILogger? logger, IImageExporter? imageExporter)
    +LoadModelAsync(string path) Task~Model~
    +RotateCamera(float horizontal, float vertical, float roll) void
    +SavePngAsync(string path) Task
    -CreateRenderScene() Scene
    -StartRenderAsync() Task
    -AddLight() void
    -RemoveLight() void
    -OnLightChanged(LightViewModel? oldValue, LightViewModel? newValue) void
    -UpdatePreviewLight() void
  }

  class LightViewModel {
    <<sealed partial>>
    +float PositionX
    +float PositionY
    +float PositionZ
    +float Intensity
    +ToPointLight() PointLight
  }

  class IImageExporter {
    <<interface · Photon.Core>>
    +ExportPngAsync(FrameBuffer buffer, string path) Task
  }
  class ObjMtlImporter {
    <<static · Photon.Core>>
    +Load(string path)$ ImportResult
  }
  class RayTracer {
    <<Photon.Core>>
    +Render(Scene, RenderSettings, FrameBuffer, CancellationToken) void
  }
  class Model {
    <<Photon.Core>>
    +Aabb Bounds
    +int TriangleCount
  }
  class Scene {
    <<Photon.Core>>
  }
  class Camera {
    <<Photon.Core>>
    +FrameBounds(Aabb, int, int, Quaternion, float)$ Camera
  }
  class Lighting {
    <<Photon.Core>>
  }
  class PointLight {
    <<Photon.Core>>
  }
  class FrameBuffer {
    <<Photon.Core>>
  }
  class ILogger~T~ {
    <<interface · MS.Extensions.Logging>>
  }

  ObservableObject <|-- MainWindowViewModel
  ObservableObject <|-- LightViewModel
  MainWindowViewModel "1" o-- "0..1" LightViewModel : Light
  MainWindowViewModel "1" --> "0..1" IImageExporter : exportiert über
  MainWindowViewModel *-- "1" RayTracer : rendert mit
  MainWindowViewModel --> "0..1" Model : _loadedModel
  MainWindowViewModel --> "0..1" FrameBuffer : RenderResult
  MainWindowViewModel --> "0..1" PointLight : PreviewLight
  MainWindowViewModel --> "1" ILogger~T~ : protokolliert
  MainWindowViewModel ..> ObjMtlImporter : «use» Load()
  MainWindowViewModel ..> Scene : «create»
  MainWindowViewModel ..> Camera : «create» FrameBounds()
  MainWindowViewModel ..> Lighting : «create»
  LightViewModel ..> PointLight : «create» ToPointLight()
```

## 2. Zustandsdiagramm: Arbeitsablauf des MainWindowViewModel

Das ViewModel hat keine explizite Zustandsvariable. Der Zustand ergibt sich aus `_loadedModel`, `HasRenderResult` und `IsResultVisible`, und die View blendet über `IsVisible`-Bindings die passenden Bereiche ein. Während des Renderns ist `StartRenderCommand` automatisch gesperrt, weil ein asynchroner `RelayCommand` standardmäßig keine parallelen Ausführungen erlaubt.

`SavePngAsync` ändert den Zustand nicht. Es ist möglich, sobald ein Render-Ergebnis existiert.

```mermaid
stateDiagram-v2
  direction TB
  [*] --> KeinModell

  KeinModell: Kein Modell
  KeinModell: StatusText = "Ready"

  Importieren: Modell wird importiert
  Importieren: Task.Run → ObjMtlImporter.Load()

  SzeneBearbeiten: Szene bearbeiten
  SzeneBearbeiten: IsResultVisible = false

  Rendern: Rendering läuft
  Rendern: StartRenderCommand gesperrt

  ErgebnisAnzeigen: Ergebnis sichtbar
  ErgebnisAnzeigen: IsResultVisible = true

  KeinModell --> KeinModell: StartRender / "Import a model before rendering."
  KeinModell --> Importieren: LoadModelAsync(path)
  Importieren --> SzeneBearbeiten: Erfolg / _loadedModel gesetzt
  Importieren --> KeinModell: Fehler [kein Modell vorher]
  Importieren --> SzeneBearbeiten: Fehler [Modell vorher geladen]
  SzeneBearbeiten --> Importieren: LoadModelAsync(path)
  SzeneBearbeiten --> Rendern: StartRenderCommand
  Rendern --> ErgebnisAnzeigen: Erfolg / RenderResult, HasRenderResult = true
  Rendern --> SzeneBearbeiten: Fehler / "Render failed: …"
  ErgebnisAnzeigen --> SzeneBearbeiten: EditSceneCommand
  SzeneBearbeiten --> ErgebnisAnzeigen: ShowResultCommand [HasRenderResult]
  ErgebnisAnzeigen --> ErgebnisAnzeigen: SavePngAsync(path)
  SzeneBearbeiten --> SzeneBearbeiten: SavePngAsync(path) [HasRenderResult]
```

## 3. Zustandsdiagramm: Punktlicht

Es gibt höchstens **ein** Punktlicht. `MainWindowViewModel` abonniert `PropertyChanged` des aktuellen `LightViewModel` (in `OnLightChanged`) und baut bei jeder Änderung über `ToPointLight()` ein neues, unveränderliches `PointLight` für Vorschau und Rendering. Ungültige Werte (z. B. negative Intensität) lösen im `PointLight`-Konstruktor eine `ArgumentException` aus. Dann bleibt das letzte gültige `PreviewLight` erhalten.

```mermaid
stateDiagram-v2
  direction TB
  [*] --> KeinLicht
  KeinLicht: Kein Punktlicht
  KeinLicht: Light = null, PreviewLight = null

  state LichtVorhanden {
    direction LR
    [*] --> Gueltig
    Gueltig: Gültig
    Gueltig: PreviewLight = Light.ToPointLight()
    Ungueltig: Ungültig
    Ungueltig: PreviewLight unverändert
    Ungueltig: StatusText = "Invalid light: …"
    Gueltig --> Ungueltig: Property geändert / ArgumentException
    Ungueltig --> Gueltig: Property geändert / gültige Werte
    Gueltig --> Gueltig: Property geändert / "light updated."
  }
  LichtVorhanden: Punktlicht vorhanden (HasLight)

  KeinLicht --> KeinLicht: AddLightCommand [kein Modell] / Hinweis
  KeinLicht --> LichtVorhanden: AddLightCommand [Modell geladen] / Position = Bounds.Center + Offset
  LichtVorhanden --> KeinLicht: RemoveLightCommand
```

## 4. Sequenzdiagramm: Modell importieren

Der Import läuft über `Task.Run` im Thread-Pool, damit die Oberfläche nicht blockiert. Nach dem `await` geht es auf dem UI-Thread weiter, deshalb dürfen dort Properties gesetzt werden. Fehler werden protokolliert, in `StatusText` angezeigt **und erneut geworfen**, damit die View (`MainWindow.ImportModelClicked`) sie ebenfalls behandeln kann.

```mermaid
sequenceDiagram
  autonumber
  participant V as View (Photon.App)
  participant VM as MainWindowViewModel
  participant TP as Thread-Pool
  participant IMP as ObjMtlImporter (Core)
  participant LOG as ILogger

  V->>+VM: LoadModelAsync(path)
  VM->>LOG: LogLoadingModelPath(path)
  VM->>VM: ThrowIfNullOrWhiteSpace(path)
  VM->>VM: StatusText = "Importing model..."
  VM->>+TP: Task.Run(...)
  TP->>+IMP: Load(path)
  IMP-->>-TP: ImportResult(Model, Warnings)
  TP-->>-VM: ImportResult
  alt Import erfolgreich
    VM->>VM: _loadedModel = model, ModelPath = path
    VM->>VM: StatusText = "Loaded …: n triangles."
    loop für jede Warnung
      VM->>LOG: LogLoadedModelWarning(warning)
    end
    VM->>LOG: LogLoadedModel(path, count)
    VM-->>V: Model
  else Exception
    VM->>VM: StatusText = "Import failed: …"
    VM->>LOG: LogLoadingModelException(message)
    VM-->>-V: throw (erneut geworfen)
  end
```

## 5. Sequenzdiagramm: Rendern

Der `RayTracer` schreibt direkt in den `FrameBuffer` und markiert fertige Zeilen. Erst wenn das Bild vollständig ist, wird es als `RenderResult` veröffentlicht. Die View reagiert auf das `PropertyChanged` und zeigt es an (siehe Photon.App). `ProgressPercent` springt derzeit nur von 0 auf 100, ein Zwischenfortschritt wird nicht gemeldet.

```mermaid
sequenceDiagram
  autonumber
  participant V as View (Binding)
  participant VM as MainWindowViewModel
  participant CAM as Camera (Core)
  participant L as Lighting / Scene (Core)
  participant FB as FrameBuffer (Core)
  participant RT as RayTracer (Core)

  V->>+VM: StartRenderCommand.ExecuteAsync()
  alt _loadedModel == null
    VM->>VM: StatusText = "Import a model before rendering."
  else Modell geladen
    VM->>VM: HasRenderResult = false, IsResultVisible = false
    VM->>VM: ProgressPercent = 0, StatusText = "Rendering..."
    rect rgba(127,127,127,0.12)
      note right of VM: CreateRenderScene()
      VM->>+CAM: FrameBounds(model.Bounds, RenderWidth, RenderHeight, CameraOrientation, CameraZoom)
      CAM-->>-VM: camera
      VM->>L: new Lighting(ambient 0.15, [PreviewLight])
      VM->>L: new Scene(model, lighting, camera)
    end
    VM->>FB: new FrameBuffer(camera.Width, camera.Height)
    VM->>+RT: Task.Run → Render(scene, RenderSettings.Default, target, None)
    loop jede Zeile y
      RT->>FB: SetPixel(x, y, color)
      RT->>FB: MarkRowCompleted(y)
    end
    RT-->>-VM: fertig
    alt Erfolg
      VM->>VM: RenderResult = target
      VM-->>V: PropertyChanged(RenderResult)
      VM->>VM: ProgressPercent = 100, HasRenderResult = true
      VM->>VM: IsResultVisible = true, StatusText = "Render finished."
    else ArgumentException / InvalidOperationException / OverflowException
      VM->>VM: LogRenderFailed(ex), StatusText = "Render failed: …"
    end
  end
  deactivate VM
```

## 6. Sequenzdiagramm: PNG speichern

Das ViewModel prüft nur die Voraussetzungen und delegiert an `IImageExporter`. Wie die Datei entsteht (SkiaSharp, sRGB-Konvertierung), weiß es nicht. Dadurch ist `SavePngAsync` mit einem Fake-Exporter testbar (`MainWindowViewModelExportTests`).

```mermaid
sequenceDiagram
  autonumber
  participant V as View (Photon.App)
  participant VM as MainWindowViewModel
  participant EXP as IImageExporter

  V->>+VM: SavePngAsync(path)
  VM->>VM: ThrowIfNullOrWhiteSpace(path)
  alt _imageExporter == null
    VM-->>V: throw InvalidOperationException
  else RenderResult == null
    VM-->>V: throw InvalidOperationException
  else bereit
    VM->>VM: StatusText = "Saving PNG..."
    VM->>+EXP: ExportPngAsync(RenderResult, path)
    note right of EXP: Implementierung liegt in Photon.App<br/>(SkiaImageExporter)
    EXP-->>-VM: Task abgeschlossen
    VM->>VM: StatusText = "Saved <Dateiname>."
    VM-->>-V: Task abgeschlossen
  end
```

## 7. Sequenzdiagramm: Punktlicht bearbeiten

Ablauf, wenn der Benutzer im UI z. B. die X-Position des Lichts ändert. Die View ist danach selbst für das Neuzeichnen der Vorschau zuständig (siehe Photon.App, Kamera-/Lichtaktualisierung).

```mermaid
sequenceDiagram
  autonumber
  participant V as View (Binding)
  participant LVM as LightViewModel
  participant VM as MainWindowViewModel
  participant PL as PointLight (Core)

  V->>LVM: PositionX = 2.5 (TwoWay-Binding)
  LVM-->>VM: PropertyChanged("PositionX")
  activate VM
  VM->>VM: LightPropertyChanged() → UpdatePreviewLight()
  VM->>+LVM: ToPointLight()
  LVM->>PL: new PointLight(position, intensity)
  alt gültige Werte
    PL-->>LVM: light
    LVM-->>-VM: light
    VM->>VM: PreviewLight = light
    VM-->>V: PropertyChanged(PreviewLight)
    VM->>VM: StatusText = "light updated."
  else ArgumentException
    PL--xVM: ArgumentException
    VM->>VM: StatusText = "Invalid light: …"
  end
  deactivate VM
```
