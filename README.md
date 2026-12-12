# MoonAnimator-MotionSensor
Motion Sensor tool for Moon Animator 2 in Roblox Studio. Import real-world movement and convert it into Roblox animations.

# tutorial y soluciones para errores
# Video Mocap for Moon Animator (R15)


# Español

## Mocap desde video para Moon Animator (R15)

Convierte un video tuyo moviéndote en una animación con keyframes para un personaje **R15** de Roblox, lista para abrir en **Moon Animator 2** (o en el editor de animaciones de Roblox).

Funciona en dos partes:

| Archivo | Qué hace |
|---|---|
| `video_a_json.py` | App de escritorio (Python). Lee tu video, detecta tu cuerpo con MediaPipe y guarda un archivo `.json` con las rotaciones de cada articulación. |
| `ImportarMovimientoVideo.lua` | Plugin de Roblox Studio. Lee el `.json` y crea un `KeyframeSequence` dentro de `AnimSaves` en el rig seleccionado. |

**Flujo completo:** video → app de Python → JSON → plugin de Studio → keyframes → Moon Animator 2.

> Proyecto independiente. No está afiliado a Roblox ni a los creadores de Moon Animator.

### Requisitos

- Windows.
- Roblox Studio y Moon Animator 2.
- Python 3.10 o más nuevo (probado con 3.13).
- Internet la primera vez que procesás un video (descarga el modelo de detección).

### Instalación

**1. Instalar Python.** Descargalo desde [python.org](https://www.python.org/downloads/) y, en el instalador, marcá **"Add Python to PATH"**.

**2. Instalar las librerías.** Abrí una consola (tecla Windows, escribí `cmd`, Enter) y ejecutá:

```
python -m pip install mediapipe opencv-python numpy
```

> Si aparece el mensaje *"Defaulting to user installation because normal site-packages is not writeable"*, es normal: solo significa que se instala solo para tu usuario.

**3. Descargar los archivos** de este repositorio (`video_a_json.py` e `ImportarMovimientoVideo.lua`) en una carpeta.

**4. Instalar el plugin en Roblox Studio.**
1. En Studio, abrí la pestaña **Plugins** y apretá **Plugins Folder**.
2. Copiá `ImportarMovimientoVideo.lua` en esa carpeta.
3. Cerrá y volvé a abrir Studio. Aparece el botón **MocapVideo**.

### Uso

**Paso 1 — Convertir el video en JSON**

En la consola, andá a la carpeta de los archivos y ejecutá:

```
python video_a_json.py
```

Se abre una ventana: elegí tu video, elegí dónde guardar el JSON y apretá **Procesar video**.

- La primera vez descarga el modelo de detección (unos pocos MB) y lo guarda en una carpeta `modelos`, junto al script.
- Al terminar, además del JSON se crea un video `..._control.mp4` con el esqueleto dibujado. **Mirá ese video**: si el esqueleto sigue bien tu cuerpo, la animación va a salir bien.

Opciones de la ventana:

| Opción | Para qué sirve |
|---|---|
| Espejar | Activala si la animación sale con izquierda y derecha cambiadas (típico de la cámara frontal del celular). |
| Mover los pies | Puede temblar un poco; desactivala si te molesta. |
| Cuadros por segundo máx. | 30 es un buen valor de partida. |
| Calidad | "Máxima" es más precisa pero más lenta. |

**Paso 2 — Importar en Roblox Studio**

1. Poné un rig **R15** en el Workspace (sirve uno de Rig Builder) y seleccionalo en el Explorer.
2. Abrí el plugin con el botón **MocapVideo**.
3. Poné un nombre, ajustá las opciones si querés y apretá **Elegir JSON y crear animación**.
4. El plugin crea la animación dentro del rig, en un modelo llamado `AnimSaves`.

**Paso 3 — Abrirla en Moon Animator 2**

Abrí Moon Animator 2, elegí el rig y buscá la animación. Desde ahí la podés retocar como cualquier otra.

### Cómo grabar un buen video

- Cámara **quieta** (apoyada o en trípode).
- **Cuerpo completo** visible, de la cabeza a los pies, durante todo el video.
- Buena luz y ropa que contraste con el fondo.
- Empezá de pie, mirando a la cámara.
- Evitá movimientos muy rápidos o con partes del cuerpo tapadas.

### Solución de problemas

| Error / problema | Causa y solución |
|---|---|
| `'python' no se reconoce como un comando` | Python no está en el PATH. Reinstalalo marcando **"Add Python to PATH"**, o probá con `py` en lugar de `python`. |
| `ModuleNotFoundError: No module named 'numpy'` (o `cv2`, `mediapipe`) | Faltan las librerías. Ejecutá: `python -m pip install mediapipe opencv-python numpy` |
| `module 'mediapipe' has no attribute 'solutions'` | Estás usando una versión vieja de `video_a_json.py`. Las versiones nuevas de MediaPipe eliminaron esa parte. Descargá la versión actual de este repositorio, que usa la API nueva (`PoseLandmarker`). **No hace falta bajar la versión de MediaPipe.** |
| `ERROR: No matching distribution found for mediapipe==0.10.21` | Con Python 3.13 esa versión vieja no existe. No fijes la versión: instalá la última con `python -m pip install mediapipe` y usá la versión actual del script. |
| `A module that was compiled using NumPy 1.x cannot be run in NumPy 2` | Choque de versiones. Probá: `python -m pip install --upgrade mediapipe opencv-python numpy`. Si sigue, `python -m pip install "numpy<2"`. |
| No se puede descargar el modelo | Falta internet o algo lo bloquea (firewall, antivirus). Descargalo a mano y guardalo en la carpeta `modelos` junto al script, con el nombre exacto. Modelo normal: [pose_landmarker_full.task](https://huggingface.co/litert-community/MediaPipe-PoseLandmarker-Full/resolve/main/pose_landmarker_full.task). Rápido: [pose_landmarker_lite.task](https://huggingface.co/litert-community/MediaPipe-PoseLandmarker-Lite/resolve/main/pose_landmarker_lite.task). Máxima calidad: [pose_landmarker_heavy.task](https://huggingface.co/litert-community/MediaPipe-PoseLandmarker-Heavy/resolve/main/pose_landmarker_heavy.task). |
| `No se pudo abrir el video` | El formato o el códec no es compatible. Convertilo a `.mp4` (H.264) con cualquier conversor. |
| `No se detectó ninguna persona en el video` | El cuerpo no se ve completo o hay poca luz. Grabá de nuevo siguiendo los consejos de arriba. |
| La animación sale con brazos o piernas cambiados | Activá **Espejar** y procesá de nuevo. |
| Los pies tiemblan | Desactivá **Mover los pies**. |
| El procesamiento es muy lento | Bajá la **Calidad** a "Rápida", bajá los cuadros por segundo o usá un video más corto. |
| No aparece el botón **MocapVideo** en Studio | Revisá que el `.lua` esté en la carpeta que abre **Plugins Folder** y reiniciá Studio. Si sigue sin aparecer, mirá la ventana **Output** de Studio por errores. |
| El plugin dice *"Seleccioná primero un rig R15 completo"* | Seleccioná el **modelo entero** (no una sola parte) en el Explorer. Tiene que ser **R15**, no R6, y conservar los nombres originales de las partes. |
| El plugin dice que el archivo no tiene cuadros o que la versión no es compatible | Usá un JSON generado por la versión actual de `video_a_json.py`. |
| La animación aparece con poses torcidas | El rig tiene articulaciones (`Motor6D`) con rotación propia. Está pensado para el rig R15 estándar. Probá primero con un rig de Rig Builder. |
| La animación no aparece en Moon Animator 2 | Revisá que dentro del rig exista el modelo `AnimSaves` con la animación. Probá abrirla en el editor de animaciones de Roblox: si ahí se ve, la animación es válida. Después volvé a seleccionar el rig en Moon o reabrí Studio. |

### Limitaciones

- Con una sola cámara, la profundidad (adelante/atrás) es aproximada.
- El personaje **no se desplaza ni se agacha**: solo se mueven las articulaciones.
- Las manos no se animan.
- Los giros del antebrazo (torcer la muñeca) no se detectan.
- Funciona solo con rigs R15.

### Créditos

Creado por **Chanclotrotev**. Usa [MediaPipe](https://github.com/google-ai-edge/mediapipe) (Google), bajo licencia Apache 2.0, para detectar el cuerpo.

# English

## Video Mocap for Moon Animator (R15)

Turn a video of yourself moving into a keyframe animation for a Roblox **R15** character, ready to open in **Moon Animator 2** (or in Roblox's own animation editor).

It works in two parts:

| File | What it does |
|---|---|
| `video_a_json.py` | Desktop app (Python). Reads your video, detects your body with MediaPipe, and saves a `.json` file with the rotation of every joint. |
| `ImportarMovimientoVideo.lua` | Roblox Studio plugin. Reads the `.json` and creates a `KeyframeSequence` inside `AnimSaves` on the selected rig. |

**Full pipeline:** video → Python app → JSON → Studio plugin → keyframes → Moon Animator 2.

> Independent project. Not affiliated with Roblox or the creators of Moon Animator.

### Requirements

- Windows.
- Roblox Studio and Moon Animator 2.
- Python 3.10 or newer (tested with 3.13).
- Internet access the first time you process a video (it downloads the detection model).

### Installation

**1. Install Python.** Download it from [python.org](https://www.python.org/downloads/) and, in the installer, check **"Add Python to PATH"**.

**2. Install the libraries.** Open a console (Windows key, type `cmd`, Enter) and run:

```
python -m pip install mediapipe opencv-python numpy
```

> If you see *"Defaulting to user installation because normal site-packages is not writeable"*, that's normal: it just means the libraries are installed for your user only.

**3. Download the files** from this repository (`video_a_json.py` and `ImportarMovimientoVideo.lua`) into a folder.

**4. Install the plugin in Roblox Studio.**
1. In Studio, open the **Plugins** tab and click **Plugins Folder**.
2. Copy `ImportarMovimientoVideo.lua` into that folder.
3. Close and reopen Studio. The **MocapVideo** button appears.

### Usage

**Step 1 — Convert the video to JSON**

In the console, go to the folder with the files and run:

```
python video_a_json.py
```

A window opens: choose your video, choose where to save the JSON, and click **Procesar video** (Process video).

- The first time, it downloads the detection model (a few MB) and stores it in a `modelos` folder next to the script.
- When it finishes, besides the JSON it creates a `..._control.mp4` video with the detected skeleton drawn on it. **Watch that video**: if the skeleton follows your body well, the animation will come out well.

Window options:

| Option | What it does |
|---|---|
| Espejar (Mirror) | Turn it on if the animation comes out with left and right swapped (typical of a phone's front camera). |
| Mover los pies (Move feet) | Can jitter a little; turn it off if it bothers you. |
| Cuadros por segundo máx. (Max FPS) | 30 is a good starting value. |
| Calidad (Quality) | "Máxima" is more accurate but slower. |

**Step 2 — Import into Roblox Studio**

1. Place an **R15** rig in the Workspace (a Rig Builder rig works) and select it in the Explorer.
2. Open the plugin with the **MocapVideo** button.
3. Type a name, adjust the options if you want, and click **Elegir JSON y crear animación** (Choose JSON and create animation).
4. The plugin creates the animation inside the rig, in a model called `AnimSaves`.

**Step 3 — Open it in Moon Animator 2**

Open Moon Animator 2, pick the rig, and look for the animation. From there you can edit it like any other.

### How to record a good video

- **Still** camera (on a surface or a tripod).
- **Full body** visible, head to feet, for the whole video.
- Good lighting and clothes that contrast with the background.
- Start standing, facing the camera.
- Avoid very fast movements or parts of the body being hidden.

### Troubleshooting

| Error / problem | Cause and fix |
|---|---|
| `'python' is not recognized as an internal or external command` | Python is not on the PATH. Reinstall it with **"Add Python to PATH"** checked, or try `py` instead of `python`. |
| `ModuleNotFoundError: No module named 'numpy'` (or `cv2`, `mediapipe`) | The libraries are missing. Run: `python -m pip install mediapipe opencv-python numpy` |
| `module 'mediapipe' has no attribute 'solutions'` | You're using an old version of `video_a_json.py`. Newer MediaPipe versions removed that module. Download the current version from this repository, which uses the new API (`PoseLandmarker`). **You do not need to downgrade MediaPipe.** |
| `ERROR: No matching distribution found for mediapipe==0.10.21` | That old version doesn't exist for Python 3.13. Don't pin the version: install the latest with `python -m pip install mediapipe` and use the current script. |
| `A module that was compiled using NumPy 1.x cannot be run in NumPy 2` | Version clash. Try: `python -m pip install --upgrade mediapipe opencv-python numpy`. If it persists, `python -m pip install "numpy<2"`. |
| The model can't be downloaded | No internet, or something is blocking it (firewall, antivirus). Download it manually and save it in the `modelos` folder next to the script, using the exact file name. Standard: [pose_landmarker_full.task](https://huggingface.co/litert-community/MediaPipe-PoseLandmarker-Full/resolve/main/pose_landmarker_full.task). Fast: [pose_landmarker_lite.task](https://huggingface.co/litert-community/MediaPipe-PoseLandmarker-Lite/resolve/main/pose_landmarker_lite.task). Best quality: [pose_landmarker_heavy.task](https://huggingface.co/litert-community/MediaPipe-PoseLandmarker-Heavy/resolve/main/pose_landmarker_heavy.task). |
| `No se pudo abrir el video` (could not open the video) | The format or codec isn't supported. Convert it to `.mp4` (H.264) with any converter. |
| `No se detectó ninguna persona en el video` (no person detected) | The full body isn't visible, or the light is too low. Record again following the tips above. |
| The animation comes out with arms or legs swapped | Turn on **Espejar** (Mirror) and process again. |
| Feet jitter | Turn off **Mover los pies** (Move feet). |
| Processing is very slow | Set **Calidad** to "Rápida" (Fast), lower the FPS, or use a shorter video. |
| The **MocapVideo** button doesn't appear in Studio | Check that the `.lua` is in the folder opened by **Plugins Folder**, then restart Studio. If it still doesn't show up, check Studio's **Output** window for errors. |
| The plugin says *"Seleccioná primero un rig R15 completo"* (select a full R15 rig first) | Select the **whole model** (not a single part) in the Explorer. It must be **R15**, not R6, and keep the original part names. |
| The plugin says the file has no frames or the version isn't supported | Use a JSON generated by the current version of `video_a_json.py`. |
| The animation shows twisted poses | The rig has joints (`Motor6D`) with their own rotation. The tool is designed for the standard R15 rig. Try a Rig Builder rig first. |
| The animation doesn't show up in Moon Animator 2 | Check that the `AnimSaves` model with the animation exists inside the rig. Try opening it in Roblox's animation editor: if it shows up there, the animation is valid. Then reselect the rig in Moon or reopen Studio. |

### Limitations

- With a single camera, depth (forward/backward) is approximate.
- The character **does not travel or crouch**: only the joints move.
- Hands are not animated.
- Forearm twisting (rotating the wrist) is not detected.
- Works with R15 rigs only.

### Credits

Created by **Chanclotrotev**. Uses [MediaPipe](https://github.com/google-ai-edge/mediapipe) (Google), under the Apache 2.0 license, to detect the body.
