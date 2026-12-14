# trazo-data

Catálogo de rutas destacadas de **Trazo**, la app Android de rutas y senderismo
([trazo-android](https://github.com/FernandoCaMo/trazo-android)). Se publica con GitHub Pages:

https://fernandocamo.github.io/trazo-data/rutas.json

La app lo descarga por HTTPS, lo guarda en SQLite y lo consulta sin conexión.

## Formato (`version: 1`)

| Campo | Tipo | Notas |
| --- | --- | --- |
| `id` | texto | Identificador estable (se usa en favoritos y en `trazo://ruta/{id}`) |
| `nombre`, `provincia`, `municipio` | texto | |
| `dificultad` | `FACIL` · `MODERADA` · `DIFICIL` | |
| `distancia_km` | número | |
| `desnivel_m`, `duracion_min` | entero | |
| `circular` | booleano | |
| `lat_inicio`, `lon_inicio` | número | WGS84, punto de inicio |
| `gpx_url` | texto o `null` | Track GPX, cuando lo haya |
| `descripcion` | texto | |

## Aviso

Los datos son **aproximados y orientativos**: rutas reales de Andalucía descritas para un proyecto
de clase (PMDM, 2.º DAM). Antes de salir, consulta la información oficial del espacio natural
(accesos, permisos, cierres) y la previsión meteorológica. En caso de emergencia, llama al 112.
