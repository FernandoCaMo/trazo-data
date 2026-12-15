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
| `gpx_url` | texto o `null` | Trazado GPX en `gpx/`, solo si la ruta existe en OpenStreetMap (ver abajo) |
| `osm_relacion` | entero (opcional) | Relación `route=hiking` de OpenStreetMap de la que sale el GPX |
| `descripcion` | texto | |

## Trazados GPX (`gpx/`)

Los GPX salen de OpenStreetMap con la API Overpass, **solo para las rutas que existen en OSM como
relación `route=hiking`**. Se usan los nodos de las vías de la relación tal cual: no se añade, mueve
ni inventa ningún punto. Cuando dos vías no se tocan, quedan en segmentos (`<trkseg>`) distintos.
Si una ruta no está en OSM como relación, su `gpx_url` es `null`. Para estas rutas el punto de
inicio (`lat_inicio`, `lon_inicio`) es el primer punto del trazado.

| Ruta | Relación OSM |
| --- | --- |
| Los Cahorros de Monachil | [11894279](https://www.openstreetmap.org/relation/11894279) (PR-A 283) |
| Río Chíllar | [19872871](https://www.openstreetmap.org/relation/19872871) |
| Torcal de Antequera: ruta verde | [7095015](https://www.openstreetmap.org/relation/7095015) |
| Sendero del río Borosa | [17630223](https://www.openstreetmap.org/relation/17630223) |
| El Pinsapar | [10364043](https://www.openstreetmap.org/relation/10364043) (PR-A 347) |
| Alájar – Linares de la Sierra | [2534414](https://www.openstreetmap.org/relation/2534414) (SL-A 126) |
| Cerrada de Utrero | [17464592](https://www.openstreetmap.org/relation/17464592) |

Sin trazado (no están en OSM como `route=hiking`): Mulhacén desde la Hoya del Portillo, Cerro del
Hierro, Garganta Verde, Playa de los Genoveses a Mónsul y Cañón del río Bailón.

## Licencias

- **`rutas.json`**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es). Puedes reutilizarlo
  citando «trazo-data (Fernando Camino Mora)».
- **GPX de `gpx/`**: © colaboradores de OpenStreetMap. Datos disponibles bajo la
  [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/); ver
  [openstreetmap.org/copyright](https://www.openstreetmap.org/copyright). Si los reutilizas, mantén
  la atribución y comparte las mejoras con la misma licencia.

## Aviso

Los datos son **aproximados y orientativos**: rutas reales de Andalucía descritas para un proyecto
de clase (PMDM, 2.º DAM). Antes de salir, consulta la información oficial del espacio natural
(accesos, permisos, cierres) y la previsión meteorológica. En caso de emergencia, llama al 112.
