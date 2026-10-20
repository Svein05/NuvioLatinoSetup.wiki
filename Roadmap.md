# Roadmap de Nuvio Latino Setup

Este roadmap reúne las mejoras que estamos estudiando. Las funciones, el orden y las fechas pueden cambiar según las pruebas y la compatibilidad de Nuvio y AIOmetadata.

## Próxima etapa: colecciones personalizadas

- [ ] Permitir crear colecciones desde Mini Nuvio y ubicarlas en una sección existente, como «Géneros».
- [ ] Permitir añadir listas públicas de MDBList como fuente de una colección.
- [ ] Validar la URL y el tipo de contenido de cada lista antes de instalarla.
- [ ] Permitir editar el nombre, orden y visibilidad de las colecciones creadas.
- [ ] Permitir personalizar cover, backdrop y logo mediante URLs públicas.
- [ ] Mostrar una vista previa de los cambios en Mini Nuvio.
- [ ] Mantener sincronizadas la colección de Nuvio y su fuente en AIOmetadata.

La primera versión de esta función se centraría en MDBList para ofrecer un flujo sencillo y fiable. El contenido de las listas seguiría actualizándose a través de AIOmetadata, según la disponibilidad y caché del servicio.

## Conexiones de cuentas en el asistente

- [ ] Estudiar la conexión de Trakt para recomendaciones, watchlist y listas personales.
- [ ] Estudiar la conexión de Simkl para listas y seguimiento.
- [ ] Estudiar la conexión de AniList para listas y seguimiento de anime.
- [ ] Estudiar la conexión de MyAnimeList para listas y seguimiento de anime.
- [ ] Mostrar el estado de cada cuenta conectada y permitir desconectarla.
- [ ] Comprobar cada integración en la instancia de AIOmetadata utilizada por el usuario.

Estas conexiones son opcionales. El seguimiento automático de reproducción requerirá pruebas reales con Nuvio; conectar una cuenta no garantiza por sí solo que Nuvio envíe los eventos necesarios. La conexión de Trakt para catálogos y su posible seguimiento de reproducción se evaluarán por separado.

## Guardado y sincronización

- [ ] Evaluar el guardado de borradores para continuar un setup más tarde.
- [ ] Evaluar la sincronización de borradores entre dispositivos.
- [ ] Estudiar el alojamiento de imágenes subidas por usuarios para covers, backdrops y logos.
- [ ] Mantener el modo manual y la exportación de archivos para quienes prefieran usarlos.

Estas funciones podrían añadirse a la arquitectura actual de web estática y Cloudflare Workers. No requieren necesariamente trasladar la web a otro proveedor de hosting.

---

¿Tienes una sugerencia? Puedes compartirla mediante un issue en el repositorio. Este roadmap expresa planes en evaluación y no establece fechas de lanzamiento.
