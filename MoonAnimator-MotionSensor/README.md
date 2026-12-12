# MoonAnimator-MotionSensor

**An open-source motion-data importer and animation prototyping plugin for Roblox Studio.**

> Current source version: **0.1.0**  
> Original in-plugin name: **AnimStudio Pro**  
> Original credit preserved: **Chanclotrotev**

[Español](#español)

## Overview

MoonAnimator-MotionSensor is an early Roblox Studio plugin prototype written in Luau. It provides a basic workflow for posing a selected character, recording timed poses, previewing/interpolating keyframes, importing motion data from JSON, and creating a `KeyframeSequence` for inspection.

The current prototype does **not** analyze video or perform AI-based pose estimation. Video decoding and body-landmark detection must be performed by a separate external tool that exports data in the JSON format described below.

## Current features

- Dockable Roblox Studio widget with a Spanish-language interface.
- Detection of a selected Model containing a `Humanoid`.
- Discovery of the model's `Motor6D` joints.
- Manual pose capture at specified times.
- Basic keyframe timeline and interpolation.
- Preview and playback using `Motor6D.Transform`.
- Import of motion data from JSON.
- Creation of a `KeyframeSequence` under the selected character for inspection.

## Repository layout

```text
MoonAnimator-MotionSensor/
├── src/
│   └── AnimStudioPro.plugin.lua
├── examples/
│   └── example_motion_capture.json
├── docs/
│   ├── INSTALLATION.md
│   └── MOTION_DATA_FORMAT.md
├── .gitignore
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Requirements

- Roblox Studio.
- A character Model containing a `Humanoid` and connected `Motor6D` joints.
- For motion-capture import: JSON text produced by an external processor in the supported format.

## Installation and testing

This repository currently distributes the **Luau source code**. The `.lua` source file is not a ready-made `.rbxm`/`.rbxmx` plugin package and should not be treated as a normal Script to run in a game.

To test it:

1. Download or clone this repository.
2. Open `src/AnimStudioPro.plugin.lua` in a code editor.
3. Use Roblox Studio's plugin-development workflow to place the source in a plugin Script running in the plugin context.
4. Test in a separate place file first.
5. Select a rig Model in Explorer and click **Detectar personaje seleccionado**.

Packaging and publishing a ready-to-install plugin model is a future release task. The exact packaging steps may vary with the Roblox Studio workflow/version.

## Basic workflow

1. Select the complete character Model in Explorer.
2. Open **AnimStudio Pro** from the Plugins toolbar.
3. Click **Detectar personaje seleccionado**.
4. Pose the rig at the desired starting position.
5. Enter a time (for example, `0`) and click **Guardar pose en este tiempo**.
6. Move the rig to another pose, enter a later time (for example, `1`), and save another pose.
7. Use preview/playback to inspect the motion.
8. Optionally paste compatible JSON into the motion-capture import box.
9. Create a `KeyframeSequence` for inspection. Review the result before attempting to publish an animation through Roblox.

## Motion JSON format

The importer expects a JSON object containing:

- `duration`: animation duration in seconds.
- `keyframes`: an array of frames.
- Each frame has `time` (seconds) and `motors` (object).
- Each motor value is an array of exactly 12 numbers representing the components returned by `CFrame:GetComponents()`.

Example:

```json
{
  "duration": 1,
  "keyframes": [
    {
      "time": 0,
      "motors": {
        "RightShoulder": [1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0]
      }
    }
  ]
}
```

See [`docs/MOTION_DATA_FORMAT.md`](docs/MOTION_DATA_FORMAT.md) and [`examples/example_motion_capture.json`](examples/example_motion_capture.json).

## Known limitations

- No video decoding or direct video import.
- No AI pose estimation inside Roblox Studio.
- The importer expects precomputed JSON motion data.
- Custom rigs may require a joint-name mapping/retargeting layer.
- `Motor6D.Transform` preview behavior can vary with rig setup and animation evaluation.
- The generated `KeyframeSequence` is an intermediate object for inspection; Roblox animation publishing still requires the appropriate Roblox permissions and workflow.
- Project saving, advanced timeline editing, curve editor, IK/FK, layers, audio, cinematic cameras, and complete retargeting are not implemented in this prototype.

## Roadmap

- [ ] Validate and harden JSON import.
- [ ] Add rig/joint mapping for common R6 and R15 rigs.
- [ ] Improve timeline controls and keyframe management.
- [ ] Add a companion video-to-motion processor.
- [ ] Add a packaged, ready-to-install Roblox Studio plugin release.
- [ ] Expand documentation and automated tests where possible.

## Contributing

Contributions, bug reports, and feature suggestions are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a pull request.

## License and attribution

This repository includes an MIT License file. The original in-plugin credit to **Chanclotrotev** has been preserved. Before redistributing or relicensing code, contributors should ensure they have the rights and permissions required for the code they submit. See [`LICENSE`](LICENSE).

---

## Español

### Descripción

MoonAnimator-MotionSensor es un prototipo inicial de plugin para Roblox Studio, escrito en Luau. Permite posar manualmente un personaje, guardar poses en distintos tiempos, interpolar fotogramas, previsualizar movimientos, importar datos de movimiento desde JSON y crear un `KeyframeSequence` para inspeccionarlo.

**Importante:** esta versión todavía no analiza videos ni detecta movimientos mediante IA. Para convertir un video en datos de movimiento hace falta un procesador externo que genere el JSON compatible.

### Funciones incluidas

- Ventana acoplable en Roblox Studio con interfaz en español.
- Detección de un modelo seleccionado que tenga `Humanoid`.
- Detección de articulaciones `Motor6D`.
- Guardado manual de poses en tiempos determinados.
- Fotogramas e interpolación básica.
- Vista previa y reproducción usando `Motor6D.Transform`.
- Importación de datos JSON.
- Creación de un `KeyframeSequence` para inspección.

### Instalación y pruebas

Este repositorio contiene actualmente el **código fuente Luau**. El archivo `.lua` no es por sí solo un paquete de plugin `.rbxm` o `.rbxmx`, ni debe ejecutarse como un Script normal dentro de un juego.

Para probarlo, utilizá el flujo de desarrollo de plugins de Roblox Studio y colocá el código en un Script que se ejecute en contexto de plugin. Probalo primero en un proyecto separado. La creación de un paquete listo para instalar queda pendiente para una versión futura.

### Créditos

Se conserva el crédito original: **Chanclotrotev**.
