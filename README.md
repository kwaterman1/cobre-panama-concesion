# Cobre Panamá: concesión, comunidades y Cuenca del Canal

Sitio estático que superpone el polígono oficial de la concesión minera de Cobre Panamá (Contrato Ley 406 de 2023, cuatro zonas en WGS84) con los poblados de la línea base del EsIA 2010 y los límites de la Cuenca Hidrográfica del Canal (Ley 44 de 1999).

Responde tres preguntas:

1. Qué comunidades habitadas están dentro del área de la concesión.
2. Qué comunidades podrían verse afectadas por agua.
3. Qué parte de la concesión se traslapa con la Cuenca del Canal.

## Contenido

| Archivo | Descripción |
|---|---|
| `index.html` | Sitio (una sola página, sin dependencias salvo Google Fonts) |
| `data/cobre_panama_concesion_ley406_comunidades.geojson` | 4 zonas de la concesión y 12 comunidades, WGS84 |
| `data/comunidades_vs_concesion_ley406.csv` | Comunidades con coordenadas, dentro/fuera y distancia al límite |
| `data/mapa_concesion_ley406.png` | Mapa estático de referencia |

## Límites

- La Ley 406 fue declarada inconstitucional el 27 de noviembre de 2023; se usa por ser la delimitación pública más reciente.
- Las comunidades se leyeron de la Figura 2-4 del Tomo 02 de la auditoría (EsIA 2010, NAD27): precisión aproximada ±150 m.
- La Cuenca del Canal solo está disponible como recuadro de coordenadas extremas (ACP, PIOTA anexo 1); el traslape es un rango (5,650–7,510 ha).
- Mapa de priorización, no delimitación oficial.

## Fuentes

- Contrato Ley 406 de 2023, Cláusula Primera.
- ACP, PIOTA anexo 1; ACP, comunicado del 24 de agosto de 2023.
- Auditoría Integral del Proyecto Mina de Cobre Panamá, SGS (2026), Tomos 02, 05, 07, 10 y 12.
- MEF, "Cobre Panamá: comunidades, agua y Cuenca del Canal" (26 nov 2026).
