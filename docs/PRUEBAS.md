# Pruebas en el teléfono

## Versión final, 18-12-2026

**Teléfono:** POCO X3 Pro (Android 15, LineageOS 22.2), con el APK de la release final, en limpio, y el servidor real de la cuenta.

Todo lo de esta sección está **medido**. Lo que no se midió se dice.

| Prueba | Resultado |
|---|---|
| Análisis de código (`flutter analyze`) y pruebas unitarias | Limpio; 176 de 176 |
| Instalar el APK completo en limpio | 49 s; abre en 1,1 a 1,4 s; copia los modelos y analiza. El primer análisis tarda más (9,1 s, con la carga de los modelos) |
| Las 67 fotos de prueba, teléfono contra laptop | 65 de 67 dan la misma enfermedad y el mismo "confiable"; las 2 distintas son dudosas en los dos lados (casi empates: 44 % y 51 %). Confiable o dudoso: igual en las 67 |
| Crear cuenta en el servidor | Entra con la sesión iniciada y respalda lo analizado antes; el historial del servidor muestra los análisis, sin fotos |
| Sin red (se le quitó la red solo a la app) | Analiza igual; el historial del servidor da un mensaje claro; al volver la red, "Reintentar" respalda lo pendiente |
| Recorrido completo | Mi huerto, planta, riego, cosecha, análisis desde la planta y desde el botón, historial (filtro, detalle y borrar), fichas y Perfil: sin errores ni cierres |
| Tiempo por foto | No se volvió a medir con precisión: la lectura automática de la pantalla tarda 2,4 s. El dato vigente es el de noviembre (abajo) |
| Prueba de carga del servidor | No se hizo |

- En el teléfono, la confianza se aleja hasta 6 puntos de la del laptop. Una foto de antracnosis que en el laptop daba 56 % salió con 60 % (confiable) en el teléfono; se cambió por otra antes de publicar.
- El "guardado en una planta sin pedirlo" de noviembre no es un error: si la cámara se abre desde una planta, lo dice arriba ("De …") y guarda ahí.

---

## Pruebas del 22 y 23 de noviembre (versión anterior, sin cuenta)

**Teléfono:** POCO X3 Pro (Snapdragon 860, 8 GB de RAM, Android 15), conectado por USB.

**Fecha:** 22 y 23 de noviembre de 2026.

**Qué se probó:** la app de esta versión compilada en modo depuración (mismo código que el APK publicado). El APK completo en release todavía no se probó en limpio en el teléfono (ver "Pendiente").

Todo lo de esta página está **medido**. Lo que no se midió se dice.

### Resumen

| Prueba | Resultado |
|---|---|
| Análisis de código (`flutter analyze`) y pruebas unitarias | Limpio; 159 de 159 |
| Modelo en el teléfono contra el laptop (17 casos de control) | 17/17 misma clase; 16/17 mismo "confiable" |
| Ensayo completo de la app, dos veces seguidas | Sin errores |
| 10 análisis seguidos, app en segundo plano a mitad de un análisis | Sin cierres; mediana 2,8 s por foto |
| Uso de red durante los análisis | Ninguna conexión externa ni bytes enviados |
| Pruebas de integración automáticas (`integration_test`) | No corrieron: falla la preparación (ver abajo) |
| APK completo en release, instalación limpia | Pendiente |

### 1. El modelo en el teléfono contra el laptop

Se corren los 17 casos de control (al menos 3 por cultivo, sanas y dudosas) en el teléfono y se compara con el modelo original (PyTorch) en el laptop.

**Resultado:**
- 17/17 casos dan la misma clase.
- 16/17 dan el mismo "confiable".
- El caso 02 (virus del mosaico del tomate) da 0,567 en el teléfono contra 0,606 en el laptop y cae bajo el umbral de 0,60. Pasó lo mismo en la prueba del 13-11.
- La diferencia máxima de confianza es 0,041.
- Las dos pasadas (cargando los modelos de a uno y con los tres cargados) dan exactamente lo mismo.

| Caso | Clase (= igual al laptop) | Laptop | Teléfono | Diferencia |
|---|---|---|---|---|
| 01 | Tomate, virus del rizado amarillo | 0,999 | 0,999 | 0,000 |
| 02 | Tomate, virus del mosaico | 0,606 | 0,567 | −0,039 (cruza el umbral) |
| 03 | Tomate, sana | 1,000 | 1,000 | 0,000 |
| 04 | Papa, tizón tardío | 0,996 | 0,997 | +0,001 |
| 05 | Papa, tizón temprano | 1,000 | 1,000 | 0,000 |
| 06 | Papa, sana | 1,000 | 1,000 | 0,000 |
| 07 | Maíz, roya común | 0,996 | 0,996 | 0,000 |
| 08 | Maíz, tizón norteño | 0,965 | 0,973 | +0,008 |
| 09 | Maíz, sana | 0,999 | 0,999 | 0,000 |
| 10 | Manzano, oídio | 0,999 | 0,999 | 0,000 |
| 11 | Manzano, roya | 1,000 | 1,000 | 0,000 |
| 12 | Manzano, sana | 0,996 | 0,996 | 0,000 |
| 13 | Pimiento, rizado de la hoja | 1,000 | 1,000 | 0,000 |
| 14 | Pimiento, mancha por Cercospora | 0,993 | 0,996 | +0,002 |
| 15 | Pimiento, sana | 0,975 | 0,974 | −0,001 |
| 16 | Pimiento, mancha por Cercospora (dudosa) | 0,504 | 0,491 | −0,013 |
| 17 | Pimiento, mancha por Cercospora | 0,659 | 0,617 | −0,041 |

**Tiempos y memoria, medidos por la app:**

| | Modelos de a uno | Modelos cargados (por defecto) |
|---|---|---|
| Mediana por foto | 4,3 s | 2,7 s |
| Máximo por foto | 4,4 s | 4,4 s (el primero) |
| Memoria máxima | 1.008 MB | 1.876 MB |

### 2. Ensayo completo, dos veces seguidas

Recorrido manual automatizado con `uiautomator`, sin abrir la galería. Las dos rondas dieron lo mismo:

| Paso | Resultado |
|---|---|
| Perfil sin cuenta ("Sin cuenta", no hay "Iniciar sesión") | OK |
| Sin cultivo elegido no se puede analizar; no existe "No sé" | OK |
| Un análisis por cultivo | OK. Tomate: virus del rizado amarillo, 100 %. Papa: tizón tardío, 100 %. Maíz: roya común, 100 %. Manzano: roya, 100 %. Pimiento: Cercospora, 99 % |
| Hoja sana (tomate) | OK, sana 100 % |
| Foto que no es hoja (un perro) | OK: "No parece una hoja" y no queda en el historial |
| Foto dudosa (pimiento) | OK: "Resultado poco confiable", Cercospora 36 %, con top 3 |
| Ficha desde un resultado (roya común del maíz) | OK: "Ficha sin revisar" |
| "¿Acertó?" | Abre Sí / No / No sé. No se comprobó que la respuesta se guarde, porque antes pide consentimiento y no se aceptó en nombre del usuario |
| Mi huerto: crear una planta, regar, ver la racha en Inicio y analizar desde la planta | OK: la cámara llega con el cultivo de la planta y el análisis queda en su línea de tiempo |
| Sonidos y vibración | Sin errores en el registro |
| Cerrar la app a la fuerza y volver a abrir | OK: siguen el historial, las plantas y la racha |
| Mensajes de conexión o "Mapa de calor" | No aparecen en ningún paso |

### 3. Robustez

- 10 análisis seguidos sin cierres. Tiempos según la app, en segundos: 6,0 (el primero tras abrir), 2,8, 2,7, 2,7, 2,8, 2,8, 2,8, 2,9 y 2,7, más uno de 11,4 con la app enviada a segundo plano a mitad del análisis. **Mediana: 2,8 s.**
- **App en segundo plano:** con Inicio a mitad de un análisis, 10 s de espera y vuelta a la app, no se cayó ni se colgó y mostró el resultado terminado.
- **Memoria** después de los 10 análisis: 1.233 MB (TOTAL PSS).
- Registro de cierres vacío y proceso vivo al final.

### 4. Sin red (sin cortar la red)

El teléfono tenía internet durante la prueba. Se revisaron las conexiones de la app en `/proc/net/tcp`, `tcp6`, `udp` y `udp6`, y sus bytes en `dumpsys netstats`, antes, durante y después de 3 análisis:
- La única entrada de la app es un socket en escucha en `127.0.0.1` (interno del teléfono), presente antes y después. Probablemente es el servicio de depuración del APK de depuración; no se comprobó.
- **Bytes:** sin cambios.
- **Resultado:** la app no abrió conexiones externas ni envió datos al analizar.

### 5. Lo que falló o falta

- **Pruebas de integración automáticas (`integration_test`):** no corren en el teléfono. La prueba espera a que estén los modelos antes de abrir la app, pero la carpeta de modelos solo existe después de abrirla.
  - Primer intento: la prueba esperó 10 minutos sin que llegaran los modelos.
  - Segundo intento: la prueba no puede crear esa carpeta por su cuenta (`PathAccessException: Creation failed, path = '/sdcard/Android/data/com.example.cropeye' (OS Error: Permission denied, errno = 13)`).
  - Arreglo probable, sin probar: pedir la carpeta con `getExternalStorageDirectory()` dentro de la prueba.
- **Guardado en una planta sin pedirlo:** en la segunda ronda, un análisis hecho desde la pestaña de la cámara quedó guardado en la planta usada antes, porque la cámara conservó su contexto. Falta decidir si es un error.
- **Pendiente:**
  - Instalar el APK completo en release en limpio, medir la copia de los modelos del primer arranque y comprobar sus SHA-256.
  - El ensayo en modo avión.
