# CropEye: instalador para Android

CropEye es una app para el **huerto casero**. Con la foto de una hoja sugiere qué enfermedad podría tener, con qué confianza, y muestra una ficha con qué hacer. También sirve para llevar el registro de tus plantas, riegos y cosechas.

**El análisis ocurre dentro del teléfono, sin internet. La foto no sale del teléfono.**

> **Es un prototipo académico**, hecho como proyecto de título en INACAP. Orienta, pero puede equivocarse. **No es un diagnóstico y no reemplaza a un agrónomo.** Antes de aplicar un tratamiento, consulta a un especialista.

## Descargar

El instalador está en **[Releases](../../releases/latest)**: `CropEye-completo.apk`, de unos 785 MB. Pesa tanto porque lleva los modelos dentro.

Descarga directa: https://github.com/Bnjaaaaa/cropeye-apk/releases/latest/download/CropEye-completo.apk

SHA-256, para comprobar la descarga (también en `SHA256SUMS.txt`):
`c5f6059688eefb6f66f699c9e03582ccb3216254c29180044ad07ce6dc3b7421`

## Requisitos

- Android 7.0 o superior (API 24). No hay versión para iPhone.
- Procesador arm64, como casi todos los teléfonos actuales.
- Unos 2 GB de memoria (RAM) libre: la app usó hasta 1,9 GB en las pruebas.
- Unos 2,5 GB de espacio: la primera vez que se abre, copia los modelos a su carpeta.

## Instalar

1. Descarga `CropEye-completo.apk` en el teléfono, desde [Releases](../../releases/latest).
2. Ábrelo. Android pedirá permiso para instalar apps de origen desconocido: dáselo solo a tu navegador o administrador de archivos.
3. Si Play Protect avisa, es porque la app no está en Google Play y lleva una firma de pruebas.
4. Abre CropEye y acepta el permiso de la cámara.

Si ya tenías una versión anterior y la instalación falla, desinstálala primero. **Se borran las plantas y el historial guardados en el teléfono.**

## Usar

1. Toca **Analizar** y elige el cultivo. Es obligatorio.
2. Saca la foto de una sola hoja, de cerca y con buena luz, o elige una de la galería.
3. Mira el resultado: la enfermedad más probable, la confianza, las tres opciones y la ficha.
4. Si quieres, guarda el análisis en una planta de **Mi huerto**.

Si la confianza es menor que 60 %, o el modelo no reconoce la enfermedad, la app lo dice: **"Resultado poco confiable"**. Si la foto no es una hoja, responde **"No parece una hoja"**.

**¿No tienes una hoja a mano?** En la cámara, elige el cultivo y toca **Fotos de prueba**. Son 67 fotos que el modelo no vio al entrenar, con el cultivo y la enfermedad real en el nombre, para comparar con el resultado. Hay enfermas y sanas de cada cultivo, fotos de celular, una enfermedad que el modelo no conoce (antracnosis de ají) y fotos que no son hojas. Están **elegidas** para mostrar la app: la mayoría acierta y algunas salen dudosas. No miden la exactitud; las cifras están más abajo.

## Qué hace y qué no

| Hace | No hace |
|---|---|
| Reconoce 5 cultivos: tomate, papa, maíz, manzano y pimiento o ají | No reconoce otros cultivos |
| Distingue 30 clases: 25 problemas y la hoja sana de cada cultivo | No analiza tallos, frutos ni raíces |
| Avisa cuando el resultado es dudoso | No asegura que el resultado sea correcto |
| Muestra una ficha con síntomas y manejo, primero sin químicos | No receta productos ni dosis |
| Analiza sin internet | No funciona en iPhone |
| Con una cuenta opcional, respalda el resultado de cada análisis | No respalda las fotos ni las plantas del huerto |

Esta versión no muestra mapa de calor.

## Qué tan bien funciona

Medido con fotos que el modelo no vio al entrenar, con el cultivo indicado. La meta era una exactitud de 0,90 y un F1 de 0,85.

| Prueba | Fotos | Exactitud | F1 | ¿Cumple la meta? |
|---|---|---|---|---|
| Campo, 5 cultivos (propia) | 3.363 | 0,967 | 0,935 | Sí |
| Maíz CD&S (externa) | 1.016 | 0,967 | 0,970 | Sí |
| Ají de celular (externa) | 813 | 0,959 | 0,976 | Sí |
| Papa de Tanzania (externa) | 470 | 0,926 | 0,961 | Sí |
| PlantDoc, tomate y papa (externa) | 76 | 0,724 | 0,719 | **No** |
| Tomate de Pakistán (externa) | 445 | 0,618 | 0,631 | **No** |
| Maíz de Pretoria (externa) | 1.059 | 0,582 | 0,552 | **No** |

"Externa" quiere decir que las fotos son de otro origen. El modelo acierta entre 58 % y 97 %, según cuánto se parezca la foto a las de entrenamiento. No se ha probado con fotos propias de huertos de Chile ni con usuarios.

Con enfermedades que no conoce: rechaza el 66 % en tomate y solo el 42 % de la antracnosis de ají.

En un POCO X3 Pro tarda 2,7 segundos por foto (medido el 22-11-2026). La versión final se probó completa en ese teléfono el 18-12-2026: instalación en limpio, cuenta, respaldo, uso sin red y las 67 fotos de prueba ([docs/PRUEBAS.md](docs/PRUEBAS.md)).

## Cuenta y privacidad

- **La cuenta es opcional.** Sin ella, todo queda en el teléfono.
- Con cuenta, el servidor guarda tu nombre, tu correo, tu región si la indicas y el resultado de cada análisis. **La foto no se envía.**
- El servidor de este prototipo corre en un laboratorio académico que se apaga a las pocas horas. Si no responde, la app sigue analizando y respalda después.
- Para eliminar tu cuenta, pídelo abriendo un *issue* en este repositorio, sin escribir tu contraseña: todavía no hay un botón en la app.
- Los avisos de clima son opcionales y consultan el pronóstico en Open-Meteo con la comuna que elijas.

## Cómo funciona

La app revisa primero si la foto es una hoja. Después la analizan tres modelos (DINOv2-L, BioCLIP 2 y PlantCLEF), se promedian sus respuestas y compiten solo las clases del cultivo elegido. Los modelos corren en el teléfono con LiteRT.

## Autores

Benjamín Contesso, Felipe Mardones y Esteban Gutiérrez. Proyecto de Título, INACAP, 2026.
