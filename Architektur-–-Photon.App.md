# Photon.App

`Photon.App` ist das ausführbare Projekt (`Photon.dll`). Es enthält die Avalonia-Oberfläche, die OpenGL-Vorschau, den PNG-Export mit SkiaSharp, das Logging und den Programmeinstieg. Hier werden die Schichten **zusammengesetzt**.

**Inhalt**
1. [Paketdiagramm](#1-paketdiagramm)
2. [Klassendiagramm](#2-klassendiagramm)
3. [Sequenzdiagramm: Programmstart und -ende](#3-sequenzdiagramm-programmstart-und--ende)
4. [Sequenzdiagramm: Kamera steuern und Vorschau neu zeichnen](#4-sequenzdiagramm-kamera-steuern-und-vorschau-neu-zeichnen)
5. [Zustandsdiagramm: OpenGL-Lebenszyklus der Vorschau](#5-zustandsdiagramm-opengl-lebenszyklus-der-vorschau)

## 1. Paketdiagramm

Namespaces von `Photon.App`, ihre Abhängigkeiten untereinander und zu externen Bibliotheken. `Photon.App.Views` ist der zentrale Knoten: `MainWindow` verbindet ViewModel, Vorschau, Bildanzeige und Exporter. Plattformspezifisches (OpenGL, Skia) liegt getrennt unter `Platform`.

```mermaid
flowchart TB
  subgraph APP["Assembly Photon.App (Photon.dll)"]
    direction TB
    ROOT["<b>Photon.App</b><br/>Program · App"]
    VIEWS["<b>Photon.App.Views</b><br/>MainWindow · ModelPreviewControl"]
    LOGNS["<b>Photon.App.Logging</b><br/>LoggingSetup · FileLoggerProvider"]
    IMG["<b>Photon.App.Imaging</b><br/>FrameBufferBitmap"]
    GL["<b>Photon.App.Platform.OpenGL</b><br/>TriangleRenderer · AvaloniaGlBinding<br/>Shaders: preview.vert / preview.frag"]
    SK["<b>Photon.App.Platform.Skia</b><br/>SkiaImageExporter"]

    ROOT -->|"LoggingSetup.Create()"| LOGNS
    ROOT -->|"new MainWindow()"| VIEWS
    VIEWS -.->|"Program.Loggers"| ROOT
    VIEWS -->|"FrameBufferBitmap.Create()"| IMG
    VIEWS -->|"TriangleRenderer"| GL
    VIEWS -->|"new SkiaImageExporter()"| SK
  end

  APPL[["Photon.Application"]]
  CORE[["Photon.Core"]]
  VIEWS -->|"MainWindowViewModel"| APPL
  APP ==>|"FrameBuffer, Model, PointLight,<br/>IImageExporter, SrgbConverter …"| CORE

  subgraph EXT["Externe Bibliotheken (NuGet)"]
    direction LR
    AV(["Avalonia 12"])
    OTK(["OpenTK 4"])
    SKS(["SkiaSharp 3"])
    MEL(["MS.Extensions.Logging"])
  end
  ROOT --- AV
  VIEWS --- AV
  IMG --- AV
  GL --- OTK
  SK --- SKS
  LOGNS --- MEL
```

## 2. Klassendiagramm

- `MainWindow` erzeugt das ViewModel und den `SkiaImageExporter` und setzt `DataContext`. Benutzereingaben, die nicht über Bindings laufen (Datei-Dialoge, Maus in der Vorschau), behandelt der Code-Behind.
- `ModelPreviewControl` ist ein `OpenGlControlBase`. Die eigentliche GPU-Arbeit (VAO/VBO, Shader, Zeichnen) steckt im `TriangleRenderer`. `AvaloniaGlBinding` verbindet OpenTK mit dem OpenGL-Kontext von Avalonia.
- `FrameBufferBitmap` (Anzeige) und `SkiaImageExporter` (PNG) verwenden beide `SrgbConverter`, damit Anzeige und Export identische Farben liefern.

```mermaid
classDiagram
  direction TB

  class Program {
    <<static partial>>
    +ILoggerFactory Loggers$
    +Main(string[] args)$ void
    +BuildAvaloniaApp()$ AppBuilder
  }
  class App {
    +Initialize() void
    +OnFrameworkInitializationCompleted() void
  }
  class MainWindow {
    <<partial>>
    -ModelPreviewControl _preview
    -Image _resultImage
    -Point? _lastCameraPointerPosition
    -double CameraDegreesPerPixel = 0.4$
    +MainWindow()
    -ViewModelPropertyChanged(sender, e) void
    -PreviewPointerPressed(sender, e) void
    -PreviewPointerMoved(sender, e) void
    -PreviewPointerReleased(sender, e) void
    -PreviewPointerCaptureLost(sender, e) void
    -PreviewPointerWheelChanged(sender, e) void
    -ImportModelClicked(sender, e) async void
    -SavePngClicked(sender, e) async void
    #OnClosed(EventArgs e) void
  }
  class ModelPreviewControl {
    <<sealed>>
    -TriangleRenderer? _renderer
    -Quaternion _cameraOrientation
    -float _cameraZoom
    -PointLight? _light
    -Model _model
    -bool _modelNeedsUpload
    +Model Geometry
    +UpdateCamera(Quaternion orientation, float zoom) void
    +UpdateLight(PointLight? light) void
    +HitTest(Point point) bool
    #OnOpenGlInit(GlInterface gl) void
    #OnOpenGlRender(GlInterface gl, int fb) void
    #OnOpenGlDeinit(GlInterface gl) void
    #OnOpenGlLost() void
  }
  class TriangleRenderer {
    <<internal sealed>>
    -int _vao
    -int _vbo
    -int _shaderProgram
    -int _vertexCount
    -Aabb _modelBounds
    +Initialize(bool isOpenGlEs) void
    +UploadModel(Model model) void
    +Render(int fb, int w, int h, Quaternion orientation, float zoom, PointLight? light) void
    +Deinitialize() void
    -CreateShaderProgram(bool isOpenGlEs)$ int
    -CompileShader(ShaderType type, string source)$ int
    -ReadShader(string fileName)$ string
  }
  class AvaloniaGlBinding {
    <<internal sealed>>
    -GlInterface _gl
    +GetProcAddress(string procName) IntPtr
  }
  class FrameBufferBitmap {
    <<internal static>>
    +Create(FrameBuffer buffer)$ WriteableBitmap
  }
  class SkiaImageExporter {
    +ExportPngAsync(FrameBuffer buffer, string path) Task
    -Export(FrameBuffer buffer, string path)$ void
  }
  class LoggingSetup {
    <<internal static>>
    -string _logFilePath$
    +Create()$ ILoggerFactory
  }
  class FileLoggerProvider {
    <<internal sealed>>
    -StreamWriter _writer
    -bool _disposed
    +CreateLogger(string categoryName) ILogger
    +Dispose() void
    -Write(LogLevel, string, string, Exception?) void
  }
  class FileLogger {
    <<private nested>>
    +Log(...) void
    +IsEnabled(LogLevel) bool
  }

  class Window { <<Avalonia>> }
  class AvaloniaApplication["Avalonia.Application"] { <<Avalonia>> }
  class OpenGlControlBase { <<Avalonia>> }
  class ICustomHitTest { <<interface · Avalonia>> }
  class IBindingsContext { <<interface · OpenTK>> }
  class ILoggerProvider { <<interface · MS.Extensions.Logging>> }
  class IImageExporter { <<interface · Photon.Core>> }
  class SrgbConverter { <<static · Photon.Core>> }
  class MainWindowViewModel { <<Photon.Application>> }

  AvaloniaApplication <|-- App
  Window <|-- MainWindow
  OpenGlControlBase <|-- ModelPreviewControl
  ICustomHitTest <|.. ModelPreviewControl
  IBindingsContext <|.. AvaloniaGlBinding
  IImageExporter <|.. SkiaImageExporter
  ILoggerProvider <|.. FileLoggerProvider
  FileLoggerProvider *-- FileLogger : innere Klasse

  Program ..> LoggingSetup : Create()
  Program ..> App : AppBuilder.Configure
  App ..> MainWindow : «create»
  MainWindow *-- ModelPreviewControl : _preview (aus XAML)
  MainWindow ..> MainWindowViewModel : «create» · DataContext
  MainWindow ..> SkiaImageExporter : «create»
  MainWindow ..> FrameBufferBitmap : Create()
  ModelPreviewControl *-- "0..1" TriangleRenderer
  ModelPreviewControl ..> AvaloniaGlBinding : «create»
  LoggingSetup ..> FileLoggerProvider : «create»
  FrameBufferBitmap ..> SrgbConverter
  SkiaImageExporter ..> SrgbConverter
```

## 3. Sequenzdiagramm: Programmstart und -ende

`Program.Main` richtet zuerst das Logging ein (Konsole und Datei unter `<LocalApplicationData>/Photon/logs/photon.log`, auf dem Mac `~/.local/share/Photon/logs/photon.log`) und startet dann Avalonia. Unter macOS wird der OpenGL-Rendermodus erzwungen, weil die Vorschau OpenGL braucht. Die OpenGL-Initialisierung der Vorschau passiert erst, wenn Avalonia das Steuerelement zum ersten Mal darstellt.

```mermaid
sequenceDiagram
  autonumber
  participant OS as Betriebssystem
  participant P as Program
  participant LS as LoggingSetup
  participant AV as Avalonia
  participant A as App
  participant MW as MainWindow
  participant VM as MainWindowViewModel
  participant MPC as ModelPreviewControl
  participant TR as TriangleRenderer

  OS->>+P: Main(args)
  P->>+LS: Create()
  LS-->>-P: ILoggerFactory (Konsole + Datei)
  P->>P: Loggers = factory, LogStarting()
  P->>AV: BuildAvaloniaApp() [macOS: OpenGL-Modus]
  P->>+AV: StartWithClassicDesktopLifetime(args)
  AV->>A: Initialize() → App.axaml laden
  AV->>A: OnFrameworkInitializationCompleted()
  A->>+MW: new MainWindow()
  MW->>MW: MainWindow.axaml laden
  note over MW,VM: Composition Root: hier werden die Abhängigkeiten verdrahtet
  MW->>VM: new MainWindowViewModel(Program.Loggers.CreateLogger(), new SkiaImageExporter())
  MW->>MW: DataContext = viewModel
  MW->>MW: FindControl("Preview"), FindControl("RenderResultImage")
  MW->>VM: PropertyChanged += ViewModelPropertyChanged
  MW->>MPC: UpdateCamera(orientation, zoom)
  MW->>MPC: UpdateLight(previewLight)
  MW-->>-A: Fenster
  A->>AV: desktop.MainWindow = window
  AV->>+MPC: OnOpenGlInit(gl)
  MPC->>MPC: GL.LoadBindings(new AvaloniaGlBinding(gl))
  MPC->>MPC: OpenGL-Version prüfen (≥ 3.2 bzw. ES 3.0)
  MPC->>TR: new TriangleRenderer().Initialize(isOpenGlEs)
  deactivate MPC
  note over AV: Ereignisschleife läuft …
  AV->>MW: Fenster schließen → OnClosed()
  MW->>VM: PropertyChanged -= …
  MW->>MW: Ergebnis-Bitmap freigeben
  AV-->>-P: Lifetime beendet
  P->>P: LogStopped(), Factory freigeben
  P-->>-OS: Ende
```

## 4. Sequenzdiagramm: Kamera steuern und Vorschau neu zeichnen

Die Kamera-Daten gehören dem ViewModel. Die View rechnet nur Mausbewegung in Grad um (0,4 °/Pixel) und gibt sie weiter. Die Änderung kommt per `PropertyChanged` zurück und wird an die Vorschau durchgereicht. Gezeichnet wird nicht sofort, sondern beim nächsten Frame von Avalonia (`RequestNextFrameRendering`), nur dann ist der OpenGL-Kontext aktiv. Das Punktlicht läuft genauso: `PreviewLight` → `UpdateLight()`.

```mermaid
sequenceDiagram
  autonumber
  actor U as Benutzer
  participant MW as MainWindow
  participant VM as MainWindowViewModel
  participant MPC as ModelPreviewControl
  participant AV as Avalonia Render-Loop
  participant TR as TriangleRenderer

  U->>MW: Rechte Maustaste drücken (PointerPressed)
  MW->>MW: _lastCameraPointerPosition merken, Pointer einfangen
  loop solange Maus bewegt wird
    U->>MW: PointerMoved
    MW->>MW: delta × 0,4 °/px
    alt Shift gedrückt
      MW->>VM: RotateCamera(0, 0, roll)
    else
      MW->>VM: RotateCamera(horizontal, vertical)
    end
    VM->>VM: CameraOrientation = Normalize(q × Δq)
    VM-->>MW: PropertyChanged(CameraOrientation)
    MW->>MPC: UpdateCamera(orientation, zoom)
    MPC->>AV: RequestNextFrameRendering()
    AV->>+MPC: OnOpenGlRender(gl, fb)
    opt _modelNeedsUpload
      MPC->>TR: UploadModel(model)
    end
    MPC->>TR: Render(fb, w × scaling, h × scaling, orientation, zoom, light)
    deactivate MPC
  end
  U->>MW: Maustaste loslassen (PointerReleased)
  MW->>MW: Position löschen, Pointer freigeben

  U->>MW: Mausrad (PointerWheelChanged)
  MW->>VM: CameraZoom = Clamp(zoom × 1,1^Δ, 0,1 … 2,0)
  VM-->>MW: PropertyChanged(CameraZoom)
  MW->>MPC: UpdateCamera(orientation, zoom)
```

## 5. Zustandsdiagramm: OpenGL-Lebenszyklus der Vorschau

GPU-Ressourcen dürfen nur angelegt werden, solange Avalonia den OpenGL-Kontext aktiv hat. Deshalb setzt `Geometry` nur das Flag `_modelNeedsUpload`, und das eigentliche Hochladen passiert in `OnOpenGlRender`. Geht der Kontext verloren, sind alle GPU-Objekte ungültig. Der Renderer wird verworfen und beim nächsten `OnOpenGlInit` neu angelegt, mit erneutem Upload.

```mermaid
stateDiagram-v2
  direction TB
  [*] --> OhneKontext
  OhneKontext: Kein OpenGL-Kontext
  OhneKontext: _renderer = null

  OhneKontext --> Fehler: OnOpenGlInit [Version < 3.2 / ES 3.0] / NotSupportedException
  OhneKontext --> Bereit: OnOpenGlInit / LoadBindings, new TriangleRenderer().Initialize()

  state Bereit {
    direction LR
    [*] --> UploadAusstehend
    UploadAusstehend: Modell muss hochgeladen werden
    UploadAusstehend: _modelNeedsUpload = true
    Aktuell: Modell liegt auf der GPU
    UploadAusstehend --> Aktuell: OnOpenGlRender / UploadModel(), Render()
    Aktuell --> Aktuell: OnOpenGlRender / Render()
    Aktuell --> UploadAusstehend: Geometry = model / RequestNextFrameRendering()
  }
  Bereit: Bereit (Kontext aktiv)

  Bereit --> OhneKontext: OnOpenGlDeinit / Deinitialize(), _renderer = null
  Bereit --> OhneKontext: OnOpenGlLost / _renderer = null (GPU-Ressourcen ungültig)
  Fehler --> [*]
```
