# Changelog

Cambios de la skill `init-project`. Versionado semántico.

## [1.0.1] - 2026-12-13

### Corregido
- **Webs (regla 2.16):** si el proyecto es una web, la página 404 se crea sí o sí, con el diseño del
  sitio, enlaces para volver y código HTTP 404 real (nunca un 200).
- **SEO (regla 2.16):** si se trabaja el SEO, son obligatorios `sitemap.xml` (generado desde las
  rutas reales, sin páginas privadas, redirigidas ni `noindex`) y `robots.txt` que lo enlaza.
- **Documentación viva (regla 2.16):** si se documenta la aplicación, el cuestionario pregunta dónde
  (carpeta del repositorio, sitio de documentación, wiki...) y la documentación se actualiza en la
  misma fase que cambia el comportamiento: la fase del login se cierra con la documentación del
  login escrita.
- **Planes en repositorio privado aparte (regla 2.17 y paso 7):** `plans/` deja de versionarse en el
  repositorio del proyecto; vive en un repositorio privado propio enlazado como symlink `plans`
  e ignorado por git. Incluye el procedimiento de migración para proyectos existentes.
- Nueva ronda de preguntas 1.10 (tipo de proyecto, SEO y documentación) y pregunta del
  repositorio de planes en 1.9; la plantilla del `CLAUDE.md` recoge las nuevas decisiones.

### Cómo actualizar
Reinstala la skill (`npx skills add CodeIA-Academy/codeia-init-project`) y, en proyectos ya
arrancados, ejecútala con `--actualizar` para responder las preguntas nuevas.

## [1.0.0]
- Versión inicial: cuestionario de arranque, reglas universales y `CLAUDE.md` en tres capas.
