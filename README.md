# CropEye: APK para Android

CropEye analiza la foto de una hoja y sugiere qué enfermedad tiene, con su confianza y una ficha de manejo. **Todo pasa dentro del teléfono:** no necesita internet, cuenta ni servidor.

Es un prototipo de un proyecto de título de INACAP. **No reemplaza el diagnóstico de un agrónomo.**

## Descargar

El APK está en **[Releases](../../releases)** porque pesa 781 MB (GitHub no acepta archivos de más de 100 MB dentro del repositorio).

| Archivo | Tamaño | SHA-256 |
|---|---|---|
| `CropEye-completo.apk` | 781 MB (818.636.511 bytes) | `55789ac48ac5034c0af3c8485062a3d4648635606c9b68b48218ad30c1603e97` |

Comprobar la descarga: `sha256sum CropEye-completo.apk` (Linux, macOS o Git Bash) o `Get-FileHash CropEye-completo.apk` (PowerShell).

## Requisitos

- Android 7.0 o más nuevo (API 24). Probado en Android 15.
- Procesador arm64 (casi todos los teléfonos actuales). El APK también trae versiones para arm de 32 bits y x86_64, pero no se probaron en un teléfono.
- **Unos 2,5 GB libres:** el APK pesa 781 MB y, al abrir la app por primera vez, saca los modelos a su carpeta (~700 MB más).
- **Memoria:** la app llega a usar ~1,9 GB de RAM al analizar. Se recomiendan 6 GB o más.

## Instalar

1. Descarga `CropEye-completo.apk` en el teléfono, desde Releases.
2. Ábrelo. Android pedirá permiso para instalar apps de origen desconocido: acéptalo solo para tu navegador o administrador de archivos.
3. Abre CropEye. La primera vez tarda un poco más, porque copia los modelos que vienen dentro del APK.

Desde un computador, con la depuración USB activada: `adb install CropEye-completo.apk`.

> El APK está firmado con una llave de depuración y usa el identificador `com.example.cropeye`: sirve para probar, pero no para publicarlo en Google Play. Si Play Protect avisa, es por eso.

## Cómo se usa

1. Toca la cámara y **elige el cultivo** (es obligatorio): tomate, papa, maíz, manzano o pimiento/ají.
2. Saca una foto de una sola hoja, de cerca y con buena luz, o elígela de la galería.
3. CropEye muestra la enfermedad más probable y su confianza. Si la confianza es menor a 60 % o el modelo no reconoce la enfermedad ("Otra"), marca el resultado como **poco confiable** y muestra las 3 opciones más probables.
4. Desde el resultado puedes abrir la ficha de la enfermedad, responder "¿Acertó?" y guardar el análisis en una planta de **Mi huerto** (con riegos, racha de cuidados y línea de tiempo).

El historial, las plantas y los cuidados se guardan **solo en el teléfono**.

## Qué reconoce

5 cultivos, con 25 enfermedades y la hoja sana de cada cultivo. Además, "Deficiencia de nutrientes" y "Otra" (enfermedad desconocida). Si la foto no es una hoja, responde "No parece una hoja".

| Cultivo | Clases |
|---|---|
| Tomate | Mancha bacteriana, Tizón temprano, Tizón tardío, Moho de la hoja, Mancha por Septoria, Ácaro de dos manchas, Mancha diana, Virus del mosaico, Virus del rizado amarillo, Sana |
| Papa | Tizón temprano, Tizón tardío, Sana |
| Maíz | Roya común, Mancha gris, Tizón norteño, Sana |
| Manzano | Mancha por Alternaria, Sarna del manzano, Podredumbre negra, Virus del mosaico, Oídio, Roya, Sana |
| Pimiento o ají | Mancha bacteriana, Mancha por Cercospora, Rizado de la hoja, Oídio, Sana |

## Cómo funciona

```
foto + cultivo
  → recorte central de la foto
  → filtro "¿es hoja?" (ViT-S, 22 MB)            → si no: "No parece una hoja"
  → 3 modelos fundacionales afinados, int8 (677 MB):
      DINOv2-L, BioCLIP 2 y PlantCLEF (ViT-B), con LiteRT y XNNPACK
  → promedio de probabilidades, temperatura 0,85
  → solo compiten las clases del cultivo elegido (más "Otra")
  → clase, confianza, ¿confiable? (≥ 0,60 y no gana "Otra"), top 3
```

Esta versión no muestra mapa de calor. El detalle técnico está en [`docs/PROTOTIPO_SIN_CONEXION.md`](docs/PROTOTIPO_SIN_CONEXION.md).

## Qué tan bien funciona

Exactitud con el cultivo indicado, medida en el laptop con fotos que el modelo no vio al entrenar. En el teléfono el modelo da la misma clase en los 17 casos de control (ver [Pruebas](docs/PRUEBAS.md)).

| Prueba | Fotos | Exactitud |
|---|---|---|
| Pakistán, tomate de campo (externa) | 445 | 0,618 |
| Tanzania, papa de campo (externa) | 470 | 0,926 |
| PlantDoc, tomate y papa (externa) | 76 | 0,724 |
| Maíz CD&S (externa) | 1.016 | 0,967 |
| Maíz Pretoria (externa) | 1.059 | 0,582 |
| Ají de celular (externa) | 813 | 0,959 |
| Prueba de campo propia (`campo_v4`) | 1.387 | 0,952 |

- **Enfermedades desconocidas:** rechaza ("Otra" o poco confiable) el 66 % de 857 fotos de enfermedades que no conoce.
- **Antracnosis de ají** (no es una clase): rechaza solo el 42 %; al resto lo llama sobre todo "Mancha por Cercospora".

## Límites conocidos

- Es más débil con fotos de campo difíciles: tomate de Pakistán (0,618) y maíz de Pretoria (0,582; confunde mucho con "tizón norteño").
- Si eliges un cultivo equivocado, el resultado empeora.
- El recorte central puede dejar fuera parte de la hoja: centra la hoja en la foto.
- La Alternaria y el mosaico del manzano no tienen una prueba externa.
- 12 fichas de enfermedades están marcadas **"sin revisar"**: tienen una fuente verificada cada una (extensiones agrícolas de EE. UU.), pero falta la revisión del equipo.
- Sin mapa de calor.

## Privacidad

- **Sin conexión:** el análisis no usa la red. Medido en el teléfono: la app no abrió conexiones ni envió bytes durante los análisis.
- Las fotos, el historial y Mi huerto quedan solo en el teléfono.
- **Permisos que declara el APK:**
  - Cámara.
  - Lectura de almacenamiento, para elegir una foto de la galería.
  - Micrófono (`RECORD_AUDIO`): lo pide el complemento de cámara. La app no graba audio.
  - Internet y estado de la red: solo para funciones opcionales que vienen apagadas (avisos de clima) o que no están en esta compilación (cuenta en un servidor). El análisis no los usa.

## Documentos

- [`docs/PRUEBAS.md`](docs/PRUEBAS.md): pruebas en un POCO X3 Pro (noviembre de 2026).
- [`docs/PROTOTIPO_SIN_CONEXION.md`](docs/PROTOTIPO_SIN_CONEXION.md): cómo está hecho el modelo dentro del teléfono (estado al 15-11).
- [`SHA256SUMS.txt`](SHA256SUMS.txt): suma de comprobación del APK.

## Versión

- **App:** 1.0.0 (versionCode 1), compilada en release el 22-11-2026.
- **Modelo:** `cropeye_v5_profesor` (12-11-2026).
- Plataformas nativas: arm64-v8a, armeabi-v7a y x86_64. minSdk 24, targetSdk 36.

El código fuente de la app y del modelo está en otros repositorios del proyecto: `cropeye-app` (Flutter) y `cropeye-ia` (entrenamiento y evaluación).
