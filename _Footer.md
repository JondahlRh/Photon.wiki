# Projektkonfiguration & Templates – Photon

Diese Datei enthält die Konfigurationen und Vorlagen für die Entwicklungs- und Toolumgebung des Projekts Photon.

---

## 1. `.gitattributes`

- **Pfad:** `.gitattributes` (im Projekt-Root)
- **Zweck:** Einheitliche Behandlung von Zeilenenden (LF) über alle Betriebssysteme (Windows, macOS, Linux) hinweg.

```gitattributes
* text=auto eol=lf

```

---

## 2. `.csharpierrc.json`

- **Pfad:** `.csharpierrc.json` (im Projekt-Root)
- **Zweck:** Konfigurationsdatei für den C#-Code-Formatter CSharpier.

```json
{
  "endOfLine": "lf"
}
```

---

## 3. KI-Coding-Richtlinien

- **Pfad:** `.github/copilot-instructions.md` oder `AI_GUIDELINES.md` (im Projekt-Root)
- **Zweck:** System-Prompt und Regelwerk für KI-Tools (z. B. GitHub Copilot, Cursor), um konsistenten, richtlinienkonformen Code zu generieren.

````markdown
# AI Coding Instructions – Project Photon (Raytracer)

You are an expert C# software engineer assisting in the development of "Photon", a cross-platform 3D raytracer built with .NET.
Whenever generating or refactoring code for this project, you MUST strictly adhere to the rules below.

---

## 1. Language & Naming Conventions

- **Language:** Write ALL code, identifiers, XML documentation, and comments in **English**.
- **Identifiers:**
  - `PascalCase`: Classes, structs, records, enums, methods, properties, public fields, and constants (`const`).
  - `camelCase`: Method parameters and local variables.
  - `_camelCase` (leading underscore): Private and protected instance fields.
  - `IPascalCase` (prefixed with `I`): Interfaces (e.g., `IShape`, `ILightSource`).
- **Self-explaining code:** Use concise, intention-revealing names.

---

## 2. Architecture & Dependencies (Critical)

- **2-Layer Architecture:** The rendering core (`Photon.Core`) must be completely decoupled from any UI framework (Avalonia, WPF, Skia, etc.).
  - It must compile, run, and be testable headlessly.
  - Never introduce UI-related types (like `Bitmap`, `Window`, `Control`) into `Photon.Core`.
  - Represent render targets and framebuffers using pure data structures (e.g., raw arrays, `Vector3[,]`, or standard image byte buffers).
- **Standard Libraries:** Prefer standard, hardware-accelerated types from `System.Numerics` (e.g., `Vector3`, `Vector4`, `Matrix4x4`, `Quaternion`) over custom vector implementations.

---

## 3. C# Language Idioms

- **File-scoped Namespaces:** Always use file-scoped namespaces (e.g., `namespace Photon.Core.Rendering;`).
- **Nullable Reference Types:** The project has nullable checks enabled (`<Nullable>enable</Nullable>`).
  - Never ignore nullability warnings.
  - Explicitly mark optional types with `?` and handle null checks cleanly.
- **Type Inference:** Prefer `var` when the type is obvious from the right-hand side of the assignment (e.g., `var ray = new Ray(...);`), or use target-typed `new()` where applicable.

---

## 4. Documentation & Header Rules

### Mandatory File Header

Every newly generated `.cs` file MUST start with the following header:

```csharp
// -----------------------------------------------------------------------------
// Author:        [Author Name]
// AI Assistance: Generated with AI assistance
// -----------------------------------------------------------------------------
```

### Comments & XML Docs

- **No trivial comments:** Do not write comments that merely repeat what the code does (e.g., avoid `// set width`).
- **Public APIs:** Every `public` and `internal` interface, class, and method must have concise XML documentation:
  - Provide `<summary>`, `<param>`, and `<returns>` tags.
- **Math & Physics algorithms:** When implementing rendering mathematics (e.g., Möller-Trumbore intersection, Snell's law, Fresnel equations, Phong/Blinn-Phong reflection, coordinate transformations):
  - Include short inline comments explaining the formula, coordinate spaces, or mathematical derivation.

---

## 5. Code Formatting (CSharpier Compliance)

- Format code according to standard CSharpier formatting:
  - 4 spaces for indentation (no tabs).
  - Unix line endings (`LF`).
  - Do not leave trailing whitespaces.
````
