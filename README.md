# Metvisor — archivo y lecciones aprendidas

Este repositorio contuvo un visor meteorológico web (estilo wxcharts) para la península ibérica, con datos del modelo ICON-EU del DWD.
**El proyecto se archivó el 9 de diciembre de 2026** porque no gustó su apariencia ni su manejo, y porque daba demasiados errores.
Este documento es lo único que se conserva a propósito: qué se hizo, qué falló y qué hacer distinto la próxima vez.

El código completo sigue en el historial de git, por si hiciera falta consultarlo:

```bash
git checkout f8fde18        # último estado de la versión archivada
```

## Qué se construyó

Una web estática en GitHub Pages: mapa MapLibre con un campo de colores por variable (temperatura, viento, rachas, presión, humedad,
precipitación, nieve, nubosidad, CAPE, isoterma 0 °C, T 850 hPa, Z 500 hPa), barra de tiempo con animación (+0 a +120 h), isobaras con
etiquetas, viento animado con partículas, valor bajo el cursor, meteograma al pulsar, buscador de lugares, fronteras, comunidades,
provincias y relieve. Los datos los generaba un proceso en Python dentro de GitHub Actions (cron cada 6 h).

## Qué falló (y por qué)

**Lo más importante: nunca se vio funcionando de verdad antes de dárselo al usuario.**
El entorno de desarrollo no tenía acceso a los servidores del DWD, a las librerías del mapa ni a los proveedores de teselas. Todo se probó con
datos inventados y con un mapa simulado, así que el aspecto real y el manejo real solo los descubría el usuario después de cada despliegue.

Errores que llegaron al usuario, todos evitables:

| Qué pasó | Causa |
|---|---|
| Marca de agua «API KEY REQUIRED» sobre todo el mapa | Se eligió un proveedor de mapa base sin comprobar que seguía siendo gratuito |
| El workflow fallaba solo, de madrugada | Una prueba dependía de la fecha del día |
| El despliegue fallaba tras fusionar | El entorno `github-pages` solo permitía desplegar desde la primera rama que existió |
| Panel del meteograma abierto y vacío al cargar | Un estilo `display` anulaba el atributo `hidden` |
| En el móvil no se podía cerrar el menú | El panel tapaba su propio botón |
| La web quedaba «en verde» con datos viejos | `continue-on-error` ocultaba los fallos de descarga |

Problemas de fondo, más graves que los errores sueltos:

- **Demasiadas funciones demasiado pronto.** Se pasó de un mapa vacío a 12 variables, partículas de viento, isobaras con etiquetas, buscador,
  tres niveles de límites administrativos y optimización de formatos, sin parar a comprobar si la base gustaba. Cada cosa añadida era una
  fuente más de fallos.
- **El diseño se decidió con tres maquetas estáticas y no se volvió a discutir.** Nunca se probó con capturas reales ni con el usuario en su
  móvil hasta muy tarde. La apariencia y la usabilidad, que era lo que más importaba, fueron lo último en revisarse.
- **Optimización antes de tiempo** (WebP con y sin pérdida, rejillas de 12 bit por paso, URLs versionadas) sobre algo que ni siquiera se había
  validado que funcionara bien.
- **Falta de bucle corto con el usuario.** Muchas fusiones fueron «hecho, fusiona» sin que se hubiera visto el resultado en un teléfono.

## Qué se aprendió de los datos (útil si se retoma algo parecido)

- **ICON-EU** (≈6,5 km, hasta +120 h) cubre toda Iberia. **ICON-D2** (2 km) solo cubre Europa central y no incluye la península.
- Datos abiertos del DWD: `https://opendata.dwd.de/weather/nwp/icon-eu/grib/<HH>/<variable en minúsculas>/icon-eu_europe_regular-lat-lon_single-level_<AAAAMMDDHH>_<paso 3 cifras>_<VARIABLE>.grib2.bz2`.
  Niveles de presión: `..._pressure-level_<AAAAMMDDHH>_<paso>_<nivel>_<VARIABLE>.grib2.bz2`. Pasadas 00/06/12/18 UTC, publicadas unas 4 h después.
  Precipitación y nieve son acumuladas (hay que restar pasos). Las rachas no existen en +0 h.
- Se lee con `eccodes` (`pip install eccodes eccodeslib`, sin librerías del sistema). Una pasada completa de 12 variables y 93 pasos se generó en ≈6 min en Actions.
- **Open-Meteo** sirve bien lo puntual (meteograma por punto, `models=icon_eu`) y tiene geocodificación gratuita; no sirve como base de un visor de mapas
  para muchos usuarios (límites de uso, uso no comercial).
- Fronteras y costas: Natural Earth vía el paquete npm `world-atlas`. Comunidades y provincias de España: IGN vía el paquete npm `es-atlas`.
  Relieve: teselas de elevación `terrarium` de AWS (sin clave). Esri «Light Gray Canvas» como fondo claro; OpenStreetMap como respaldo.
- GitHub Pages: límite de 1 GB; los workflows programados se desactivan tras 60 días sin actividad en el repositorio.
- Peso real de lo que se publicaba: del orden de 100 MB por pasada con las 12 variables.

## Qué hacer distinto la próxima vez

1. **Empezar por lo que el usuario ve y toca, no por los datos.** Antes de escribir nada, ver capturas de webs que le gusten y decidir juntos qué
   es «buena usabilidad» para él (móvil o escritorio, qué debe verse en la primera pantalla, qué no debe estorbar).
2. **Un prototipo pequeño con datos reales desde el primer día**: una variable, un mapa, una barra de tiempo. Enseñarlo en el móvil del usuario
   antes de añadir nada más.
3. **Una sola cosa por iteración y comprobarla en el dispositivo real** antes de seguir. No fusionar «a ciegas».
4. **No dar por válido lo que no se ha podido comprobar** (proveedores gratuitos, nombres de ficheros, formatos). Si el entorno no permite
   verificarlo, decirlo al principio y pedir al usuario que lo compruebe en el primer paso, no en el último.
5. **Que los fallos sean visibles**: no ocultar errores de descarga; mostrar siempre en la interfaz cuándo son los datos.
6. **Posponer la optimización** (formatos, cachés, WebP) hasta que lo básico guste y funcione.
7. **Preguntar qué errores ve el usuario** en cuanto aparezcan, con captura, en lugar de adivinar. En esta versión no se llegó a saber
   cuáles eran «los muchos errores» del final.

## Preguntas abiertas para la próxima versión

- ¿Para qué se usará: uso propio, compartirlo con otras personas o publicarlo? Cambia mucho el tamaño y el coste.
- ¿Qué apariencia de referencia le gusta (capturas)? ¿Qué le disgustó exactamente de esta?
- ¿Se usa sobre todo en móvil o en ordenador?
- ¿Realmente hacen falta 12 variables y capas, o bastan tres o cuatro bien hechas?
