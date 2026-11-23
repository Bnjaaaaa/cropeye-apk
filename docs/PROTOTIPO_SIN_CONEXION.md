# CropEye sin conexión: el modelo dentro del teléfono

Estado al 15-11-2026. Ramas: `prototipo-celular` (el prototipo) y `gui-huerto-v2` (el prototipo más el rediseño del huerto).

## Qué hace

La app analiza la foto de una hoja **en el teléfono, sin internet y sin backend**, con el modelo v5 de CropEye:

```
foto (cámara o galería) + cultivo obligatorio
  → recorte central y reducción a 224 y 448 (igual que PIL)
  → filtro "¿es hoja?" (alumno ViT-S, 22 MB)  → si no: "no parece una hoja"
  → DINOv2-L + BioCLIP 2 + PlantCLEF (677 MB, int8), con XNNPACK
  → promedio → temperatura 0,85 → solo las clases del cultivo
  → clase, confianza, confiable (≥ 0,60 y no gana "Otra"), top 3
  → resultado, ficha e historial en el teléfono
```

5 cultivos (tomate, papa, maíz, manzano, pimiento): 25 enfermedades + 5 hojas sanas + "Otra". Sin mapa de calor en esta versión.

## Piezas

| Archivo | Qué hace |
|---|---|
| `lib/services/cropeye_api_local.dart` | `CropEyeApiLocal`: el análisis local. Es el camino por defecto de `CropEyeApi.actual` |
| `lib/services/modelo_local/config_modelo.dart` | Lee `assets/modelo/cropeye_v5.json` (clases, preparación, fórmula, umbral, SHA-256) |
| `lib/services/modelo_local/preparar_tensor.dart` | Recorte central y bilineal como PIL; normalización NCHW |
| `lib/services/modelo_local/combinar.dart` | Promedio, temperatura, máscara por cultivo, `confiable` y top 3 |
| `lib/services/modelo_local/motor.dart` | Corre los `.tflite` en un isolate con `flutter_litert` y XNNPACK |
| `lib/services/modelo_local/archivos_modelo.dart` | Carpeta de modelos; copia los modelos desde el APK al primer arranque |
| `android/app/src/main/kotlin/.../MainActivity.kt` | Canal `cropeye/modelos`: copia los `.tflite` del APK por partes |
| `lib/screens/probar_modelo_screen.dart` | Desarrollo: corre los 17 casos de prueba y mide tiempos y memoria |

**Opciones al compilar:**
- `--dart-define=CROPEYE_BACKEND=true`: muestra la cuenta y el historial en el servidor (oculto por defecto).
- `--dart-define=CROPEYE_PROBAR_MODELO=true`: abre "Probar modelo" en vez de la app.
- `--dart-define=CROPEYE_API_LAPTOP=true`: analiza con la API del laptop (solo desarrollo).
- En depuración, Perfil → Desarrollo tiene "Usar la API del laptop" y "Probar modelo", y la cámara tiene "Fotos de prueba" (lista las fotos de `modelos/casos` y `modelos/demo`, sin abrir la galería).

## Dónde van los modelos

Los modelos (4 `.tflite`, 700 MB) **no están en git**. Salen del paquete del modelo v5 (`cropeye_v5.json`, los `.tflite` y `casos/`, generado en el repo `cropeye-ia`, rama `v5`, `entrenamiento/v5/armar_paquete_app.py`). En el teléfono quedan en `/sdcard/Android/data/com.example.cropeye/files/modelos/`.

Dos formas de instalar (scripts en `herramientas/`; usan rutas del laptop de desarrollo, ajústalas al tuyo):

1. **APK completo (para cualquier celular):** `herramientas\ARMAR_APK_COMPLETO.bat` pone los modelos en `android/app/src/main/assets/modelos/` (en `.gitignore`), compila en release (~5 min) y deja `CropEye-completo.apk` (~780 MB). Al abrir la app por primera vez, copia los modelos a su carpeta. En el teléfono ocupa ~1,5 GB.
2. **Desarrollo, por USB:** `herramientas\INSTALAR_PROTOTIPO.bat <serie>` instala el APK de depuración, copia los modelos y los casos y comprueba el SHA-256. La carpeta la debe crear la app (si la crea `adb`, en el emulador la app no puede leerla); el script la abre antes de copiar.

## Medido

**POCO X3 Pro** (Snapdragon 860, 8 GB, Android 15), 17 casos de prueba:
- 17/17 con la misma clase que en el laptop; 16/17 con el mismo `confiable` (el caso 02 da 0,567 contra 0,606 y queda "no confiable"; la diferencia viene del intérprete del teléfono, no de la preparación de la foto, que da los mismos píxeles que PIL).
- **3,8 s por foto** con los modelos cargados (4,6 s según la app); 8 a 10 s el primer análisis tras abrir. Sin XNNPACK eran 35 s.
- Memoria máxima: 1,8 GB con los modelos cargados (por defecto); 1,0 GB cargándolos de a uno.
- Dos recorridos completos (5 cultivos, hoja sana, "no es hoja", dudosa con top 3, ficha, "¿Acertó?", Mi huerto, historial tras cerrar y abrir, 10 análisis seguidos) sin errores, **sin modo avión**.

**Emulador Pixel_10a** (x86_64, 6 GB): mismo recorrido completo **en modo avión**, sin errores ni mensajes de conexión.

**Pruebas:** `flutter analyze` limpio; `flutter test` 155/155 en `gui-huerto-v2` (152 en `prototipo-celular`), incluida una que corre el análisis con un `HttpClient` que falla si alguien lo usa.

## Pendiente

- El recorrido en modo avión en el POCO.
- Probar `CropEye-completo.apk` en un teléfono (instalación limpia, copia del primer arranque y un análisis en release).
- Mapa de calor: el del alumno no sirve; uno por parches de PlantCLEF marca la lesión en ~6 de 17 fotos (no alcanza).
- Las 12 fichas nuevas están marcadas "sin revisar" (una fuente verificada cada una, de extensiones de EE. UU.).
- La app usa el id `com.example.cropeye` y firma con la llave de depuración: para publicarla hay que cambiar ambas cosas.
