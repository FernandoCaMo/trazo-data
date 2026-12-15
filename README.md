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
relación `route=hiking`** (y Garganta Verde, que está como `route=foot`). Se usan los nodos de las vías de la relación tal cual: no se añade, mueve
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
| Garganta Verde | [10364032](https://www.openstreetmap.org/relation/10364032) (SL-A 118, `route=foot`) |

Sin trazado (no están en OSM como relación de ruta a pie): Mulhacén desde la Hoya del Portillo,
Cerro del Hierro, Playa de los Genoveses a Mónsul y Cañón del río Bailón. Para estas cuatro, las
cifras de `rutas.json` son estimaciones aproximadas.

### Cifras de las rutas con trazado

En las rutas con GPX, `distancia_km`, `desnivel_m` y `duracion_min` se calculan a partir del trazado.
En las lineales son solo de ida.

- **Distancia**: suma de los tramos del GPX (fórmula del semiverseno); los huecos entre segmentos no cuentan.
- **Desnivel** (solo la subida): altitud de la [API de elevación de Open-Meteo](https://open-meteo.com/en/docs/elevation-api)
  (modelo Copernicus DEM GLO-90, CC BY 4.0) en un punto cada 25 m. Las altitudes se suavizan con una media
  móvil de 200 m y la subida solo se suma con cambios de 10 m o más; se redondea a la decena. Sin suavizar, en
  los cañones (Cahorros, Utrero) el modelo de 90 m mezcla el fondo con las paredes y el desnivel salía 2 o 3
  veces mayor del real.
- **Duración**: método MIDE (4 km/h en llano, 400 m/h de subida y 600 m/h de bajada; el mayor de los dos
  tiempos más la mitad del menor), redondeada a 5 minutos, sin paradas.

## Licencias

- **`rutas.json`**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es). Puedes reutilizarlo
  citando «trazo-data (Fernando Camino Mora)».
- Las altitudes usadas para el desnivel son de Open-Meteo (CC BY 4.0), a partir de Copernicus DEM GLO-90
  (© DLR e.V. 2010-2014 y © Airbus Defence and Space GmbH 2014-2018, proporcionado bajo COPERNICUS por la
  Unión Europea y la ESA).
- **GPX de `gpx/`**: © colaboradores de OpenStreetMap. Datos disponibles bajo la
  [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/); ver
  [openstreetmap.org/copyright](https://www.openstreetmap.org/copyright). Si los reutilizas, mantén
  la atribución y comparte las mejoras con la misma licencia.

## Aviso

Los datos son **aproximados y orientativos**: rutas reales de Andalucía descritas para un proyecto
de clase (PMDM, 2.º DAM). Antes de salir, consulta la información oficial del espacio natural
(accesos, permisos, cierres) y la previsión meteorológica. En caso de emergencia, llama al 112.
