# REPSA: modelos de nicho ecológico de tres reptiles

Geovisor web de modelos de distribución de herpetofauna (Wallace / MaxEnt) en la Reserva Ecológica del Pedregal de San Ángel (REPSA), Ciudad de México.

## Especies
- *Crotalus molossus*
- *Crotalus ravus*
- *Sceloporus torquatus*

## Funciones
- Capas de modelos de aptitud y de presencias por especie, con opacidad por capa
- Gráficas vinculadas: un clic en una década o en una especie filtra las gráficas y el mapa
- Carga de capas propias: GeoJSON, KML y Shapefile (.zip, o .shp con sus archivos acompañantes)
- Descarga de presencias (CSV y GeoJSON), modelos (PNG), reporte (PDF) y datos del reporte (JSON, para `reporte_geovisor.py`)

## Uso
Abre `index.html` en un navegador. Requiere conexión a internet para cargar los mapas de fondo, las tipografías y las librerías.

## Publicación
Es un sitio estático de un solo archivo, sin paso de compilación.

- Vercel: importa el repositorio, deja *Framework Preset* en "Other" y los campos de *Build* vacíos.
- GitHub Pages: *Settings*, *Pages*, rama `main`, carpeta raíz.

## Si se vuelve a generar el mapa
`index.html` parte de un mapa exportado con folium. Si se genera de nuevo desde Python, el estilo de esta versión se pierde: hay que aplicarlo otra vez o llevarlo al script que genera la página.

## Tecnologías
HTML, JavaScript, Leaflet 1.9.4, Chart.js 4.4.1, jsPDF, shpjs y togeojson. Tipografías Sofia Sans, Sofia Sans Condensed y Source Serif 4, de Google Fonts.

## Datos y créditos
- Registros de presencia: iNaturalist y ejemplares de colecciones científicas. Las coordenadas de los puntos se muestran redondeadas a dos decimales (aprox. 1 km).
- Límites de la REPSA: KML oficial de la reserva.
- Contorno de la CDMX: CONABIO 2022 (INEGI).
- Mapas base: Esri y OpenTopoMap.

## Limitaciones
Los modelos son exploratorios y se basan en pocos registros para algunas especies. No sustituyen la verificación en campo.

## Autor
Sergio Lemus Rincón, biólogo. BioGeo.
