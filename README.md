# ENTRETIEMPO — Addon para Nuvio

Tres catálogos editoriales independientes de películas y series para Latinoamérica. No hay catálogos por plataforma.

## Catálogos de prueba
- Éxitos para una noche de cine (películas populares)
- Risas que se contagian (comedias)
- Una serie más y me duermo (series populares)

## Despliegue
Cloudflare Worker: `entretiempo-nuvio`. Configurar los secretos `TMDB_API_KEY` y opcionalmente `MDBLIST_API_KEY` desde Cloudflare. La versión inicial usa TMDB; MDBList queda reservado para una siguiente etapa de curaduría.

## Filtros
Prioriza producciones de países habituales en catálogos internacionales disponibles en Latinoamérica y excluye por defecto idiomas y países seleccionados. Los valores se pueden cambiar mediante variables de entorno.

## Paginación
Cada catálogo declara `skip` y entrega 20 resultados por página, recorriendo las páginas de TMDB y aplicando los filtros antes de contar el desplazamiento.
