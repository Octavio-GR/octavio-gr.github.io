# TOROIDE — CHECKLIST MAESTRO DE CONTINUIDAD Y CIERRE

**Última reconciliación:** 2026-12-07
**Repositorio:** `Octavio-GR/octavio-gr.github.io`
**Rama de referencia:** `main`
**Línea base:** `7b0d186` — `docs: record verified deployment evidence`

## Propósito y reglas operativas

Mantener una única lista rectora de tareas, decisiones, evidencia y criterios de cierre del Proyecto Toroide.

- El estado documentado no sustituye la comprobación de la implementación.
- No marcar una tarea como completada únicamente porque se haya escrito o actualizado su documentación.
- No inferir detalles que no estén respaldados por archivos, evidencia o decisiones explícitas del usuario.
- No duplicar tareas ya registradas en `toroide/DO_NOT_FORGET.md` o `docs/TECH_DEBT.md`; esta lista las consolida y enlaza con sus fuentes.
- No eliminar respaldos locales sin comprobar primero su función y destino.
- Mantener fuera de los commits de mantenimiento los seis PDF locales de CV hasta decidir su publicación.
- Cualquier futura publicación requiere autorización explícita. La autorización de esta intervención cubre la actualización acotada de este archivo.

**Estados:** `Completado`, `En curso`, `Pendiente`, `Diferido`, `Por decidir`, `Descartado`. Una tarea diferida no es un fallo; una tarea documentada no equivale a una tarea ejecutada.

---

## 1. Mantenimiento y línea base del repositorio

### Confirmado

- [x] Revisar el alcance del commit `df9f3b3`, que actualizó `.gitignore`, `docs/EVIDENCE.md` y `toroide/AUDITS.md` para documentar la higiene de respaldos.
- [x] Confirmar que `git ls-files '*.bak'` no devuelve respaldos rastreados.
- [x] Confirmar la regla `*.bak` de `.gitignore` mediante `git check-ignore`.
- [x] Inventariar y clasificar siete archivos `.bak` locales ignorados: cinco históricos y dos snapshots del 2026-11-11. Se conservaron; la procedencia de los siete sigue sin demostrarse.
- [x] Mantener los seis PDF nuevos fuera de los commits de mantenimiento.
- [x] Revisar la conciliación documental de roadmap, hitos y trazabilidad publicada en `d153eee`.
- [x] MNT-01: verificar el manifiesto externo de respaldos; 92 registros, 92 archivos presentes, 92 verificaciones PASS, cero ausencias y cero discrepancias.
- [x] MNT-03: completar la corrección puntual de EOL en `toroide/AUDITS.md`; 4,829 bytes, 207 LF, cero CRLF y cero CR aislados. SHA-256: `DCE37E92E83A1D46D7F166E6C6DD5740782F227FC4EA19703B7BF33E48F4D305`.

### Validaciones completadas

- [x] Completar la investigación razonable de procedencia: revisar historial disponible, scripts y referencias locales. No se encontró evidencia suficiente para atribuir el origen de los siete respaldos; conservarlos sin cambios.
- [x] Ejecutar la validación consolidada del alcance de mantenimiento: manifiesto externo PASS; inventario de respaldos completo con limitación de procedencia; higiene de respaldos rastreados PASS; corrección puntual de EOL PASS; cambios locales ajenos excluidos.
- [x] Evidencia histórica de despliegue de `MASTER_CHECKLIST.md`: HTTP 200 y coincidencia exacta entre el blob publicado y el blob del commit `8f371827742218dc5d74c3b2c851864aa9dc99b7` (SHA de blob `0e5017cb82e818d8b430ffc79dda0448a0b123d3`).

## 2. Documentación central: estado de reconciliación

### Revisado en el alcance actual
- [x] `docs/INDEX.md` y `docs/README.md`: verificar rutas y límites entre documentación pública, exhibits y documentación interna. Completado el 2026-11-27; 23 referencias verificadas y límites documentales aclarados. Commit: `865ac79`.

- [x] `toroide/ROADMAP.md`, `docs/MILESTONES.md` y `toroide/TRACEABILITY.md`: se ajustaron las afirmaciones generales de verificación en `d153eee`; las limitaciones de cada exhibit siguen siendo autoritativas.
- [x] `docs/EVIDENCE.md`: distingue afirmaciones, observaciones, artefactos y mediciones. El despliegue de la limpieza de respaldos se verificó en el run #309; la publicación documental PT-018 se verificó en el run #310.
- [x] PT-018: publicar `docs/EVIDENCE.md` y `toroide/AUDITS.md` en el commit `7b0d186`; GitHub Actions run #310: `build`, `report-build-status` y `deploy` finalizaron en estado `success`.
- [x] PT-019 — DNS, HTTPS y canonicalización: registros A y AAAA del apex y CNAME de www verificados mediante resolvers públicos; Enforce HTTPS habilitado en GitHub Pages; seis pruebas HTTP/HTTPS finalizaron en la URL canónica HTTPS con HTTP 200. Alcance cerrado el 2026-11-28. HSTS queda fuera del alcance y no está habilitado.
- [x] `docs/PROOF.md`: conserva estados parciales o conceptuales cuando no hay evidencia suficiente para una conclusión más fuerte.
- [x] `docs/EXHIBITS.md`: EX-001 a EX-005 mantienen estados distintos; no inferir conformidad WCAG 2.1 AA completa ni ausencia de toda actividad JavaScript de terceros.
- [x] `docs/OBSERVATIONS.md`: se mantiene como descripción de identidad observable, no como backlog operativo.
- [x] `toroide/DECISIONS.md`: ADR-001 a ADR-006 están marcadas como aceptadas. No reabrirlas sin evidencia concreta de conflicto.
- [x] `docs/TECH_DEBT.md`: TD-001 observado; TD-002 a TD-004 diferidos; TD-005 y TD-006 completados según el registro.

### Pendiente; revisar solo cuando corresponda a una tarea concreta

- [ ] `toroide/AUDITS.md`: conciliar el resumen con informes individuales solo donde exista una discrepancia concreta. La comprobación dirigida de EOL se completó el 2026-11-11.
- [ ] `docs/FOUNDATIONS.md`, `docs/CORE_LOOP.md` y `toroide/DESIGN_SYSTEM.md`: comprobar coherencia de principios si se modifica la arquitectura o el sistema visual.
- [ ] `docs/IDENTITY.md` y `docs/IDENTITY_OCTAVIO.md`: distinguir identidad del proyecto y presentación profesional cuando se trabaje la narrativa de empleabilidad.
- [ ] Mantener `toroide/DO_NOT_FORGET.md` como registro de continuidad e historia de decisiones; no copiarlo entero a esta lista.

## 3. Backlog histórico consolidado

Los identificadores PT son referencias operativas creadas para esta lista, no identificadores históricos originales. Las entradas DF y TD conservan la fuente de procedencia. Los estados propuestos se identifican como tales cuando no existe una decisión confirmada.

### PT-001 — Recuperar y aprobar la identidad visual y el logo

- **Estado:** Completado en el alcance de reconstrucción geométrica, modelo tridimensional C1 y aprobación del símbolo B04. La limitación de reproducción a 16x16 px queda documentada.
- **Fuente:** `toroide/DO_NOT_FORGET.md` (DF-009), `toroide/LOGO.md`, historial Git y aprobaciones explícitas del usuario.
- **Aclaración histórica:** la geometría anular actual es una reconstrucción nueva autorizada; no se presenta como recuperación de un SVG original.
- [x] Recuperar la filosofía de marca y los principios geométricos conceptuales.
- [x] Definir ocho expansiones exteriores y ocho ondulaciones interiores.
- [x] Establecer simetría radial exacta de orden 8, con expansiones idénticas cada 45 grados.
- [x] Definir circuito anular cerrado, vacío central y transiciones orgánicas suaves.
- [x] Construir el prototipo geométrico 2D B1.
- [x] Validar estructura XML, `viewBox`, ocho transformaciones radiales y SHA-256 del prototipo B1.
- [x] Registrar el VoBo conceptual del usuario a B1, distinguiéndolo de la aprobación del símbolo maestro.
- [x] Generar el modelo paramétrico tridimensional C1-v0.3 y su STL de validación.
- [x] Registrar la aprobación visual del usuario a C1-v0.3.
- [x] Desarrollar las direcciones 2D A, B y C; el usuario seleccionó B.
- [x] Generar B04 Regular y B04 Micro, con pruebas positivo/negativo y reducciones de 16, 24, 32, 48 y 64 px.
- [x] Registrar la aprobación explícita de B04 Regular como símbolo principal y B04 Micro como variante óptica.
- [x] Documentar la limitación observada a 16x16 px: no se garantiza la lectura inequívoca de las ocho ondulaciones.
- **Artefacto geométrico B1:** `toroide/prototypes/PT-001-B1-annular-geometry-v01.svg`.
- **Artefactos de identidad:** `toroide/prototypes/PT-001-symbol-B04-regular.svg`, `toroide/prototypes/PT-001-symbol-B04-micro.svg`.
- **Especificación:** `toroide/prototypes/PT-001-symbol-B04-specification.md`.
- **Evidencia visual:** `toroide/prototypes/PT-001-symbol-B04-comparison.png`.
- **Estado PT-001:** Completado en el alcance aprobado; la limitación de 16x16 px permanece documentada como restricción de reproducción.
- **Límite:** el cierre no certifica todas las aplicaciones futuras del sistema de marca ni conformidad de todos los tamaños y superficies.
### PT-002 — Refinamiento visual del octágono

- **Estado:** Observado; prioridad baja.
- **Fuente:** `docs/TECH_DEBT.md` (TD-001).
- **Acción:** evaluar la pérdida de contraste de los bordes diagonales a distancia normal de visualización.
- **Criterio de cierre:** comparación visual reproducible y decisión documentada de corregir o conservar el estado actual.

### PT-003 — Animación del octágono

- **Estado:** Diferido.
- **Fuente:** `toroide/DO_NOT_FORGET.md` (DF-001).
- **Acción:** reconsiderar después de cerrar la geometría, el logo y el sistema visual.
- **Criterio de cierre:** decisión explícita de mantenerla diferida o implementarla; si se implementa, respetar movimiento reducido y no bloquear contenido.

### PT-004 — Matemáticas del toroide

- **Estado:** Completado en el alcance introductorio acordado.
- **Fuente:** `toroide/DO_NOT_FORGET.md` (DF-004); Eric W. Weisstein, "Torus", Wolfram MathWorld.
- **Alcance:** comprender la ecuación cartesiana de la superficie de un toro circular anular y el significado de sus dos radios.
- **Artefacto:** `toroide/TORUS_EQUATION.md`.
- **Límite:** no incluye derivaciones avanzadas, cálculo de área o volumen, ni visualización interactiva.
- **Distinción geométrica:** la ecuación matemática del toro no demuestra equivalencia geométrica con el símbolo visual B04.
- **Criterio de cierre:** ficha introductoria con ecuación, variables, condición geométrica, interpretación y fuente identificable.

### PT-005 — Archivo histórico y nueva arquitectura editorial

- **Estado:** En curso. Inventario histórico y clasificación editorial reconciliados; 12 de 31 adaptaciones B tienen borrador. La nueva arquitectura está decidida, pero su diseño técnico detallado, implementación, migración y despliegue siguen pendientes.
- **Fuente:** `toroide/DO_NOT_FORGET.md` (DF-005); origen histórico indicado: `redrogue.blogspot.com`. Evidencia de recuperación, clasificación y borradores en el repositorio privado `Octavio-GR/toroide-private-evidence`.
- **Decisiones editoriales confirmadas por el usuario:**
  - Conservar el contenido recuperable de Blogger y WordPress, incluidas todas las revisiones y versiones; no es necesario elegir una única versión editorial principal.
  - Conservar las publicaciones de 2007–2012 como archivo histórico.
  - Mantener privados los recuerdos y textos personales identificados como tales.
  - Conservar los archivos multimedia originales, sidecars y duplicados.
  - Conservar los comentarios y sus datos de procedencia como registros de archivo.
  - Incorporar medios o comentarios a una publicación únicamente cuando exista evidencia suficiente de su asociación. Si no existe, no incorporarlos a esa publicación; no inferir ni reconstruir asociaciones.
  - Revisar atribución, derechos y participación de terceros antes de hacer público cualquier contenido. La recuperación integral no equivale a publicación integral.
  - La clasificación editorial A/B/C determina el tratamiento, pero no sustituye la aprobación final ni la verificación de publicación.
- **Inventario reconciliado:**
  - 64 publicaciones: 54 registros Blogger y 10 registros WordPress.
  - 10 páginas y 132 referencias multimedia.
  - Clasificación de las 64 publicaciones: A = 1; B = 31; C = 32; sin identificadores sin mapear.
  - Adaptaciones B: 12 borradores preparados de 31 registros; 19 permanecen sin borrador.
  - Limitaciones de recuperación: faltan los binarios de medios; no se dispone del Blogger Takeout ZIP ni de `wp-content/uploads`; el objeto de video de `NO Mirar` no contiene binario ni texto recuperable; nueve entradas WordPress carecen del HTML original Blogger en el CSV.
  - Los comentarios inventariados no tienen asociaciones demostradas con publicaciones o páginas dentro del paquete; no asignarlos por inferencia.
- **Destino editorial:**
  - **A — Publicar sin cambios sustanciales:** 1 registro. La clasificación A no demuestra que exista una publicación activa en la nueva plataforma.
  - **B — Adaptar y publicar como contenido nuevo:** 31 registros. Los borradores son material de trabajo privado, no publicaciones aprobadas. Cada adaptación conservará el vínculo con su identificador histórico y recibirá identidad editorial nueva después de aprobación.
  - **C — Archivo histórico únicamente:** 32 registros. No publicar en el blog nuevo en su forma actual.
  - No sobrescribir originales, no asignar identificadores de versión antes de aprobar borradores y no reproducir contenido de terceros sin autorización.
- **QA histórico:** `wp-109` cuenta con revisión de fuente archivada `ARCHIVE_SOURCE_QA_PASS / NEW_PUBLICATION_TARGET_PENDING`. El hosting/WordPress histórico fue retirado; no existe un destino WordPress activo que deba reimportarse. La QA de renderizado corresponde a la nueva plataforma cuando exista.
- **Nueva arquitectura editorial — decisión confirmada:**
  - Construir un **blog estático personalizado e integrado con Proyecto Toroide**.
  - Dominio previsto: `blog.octaviogro.xyz`.
  - `octaviogro.xyz` permanece como sitio principal; `redrogue.blogspot.com` se conserva como archivo Blogger durante la transición; WordPress queda retirado y no es destino de implementación.
  - Repositorio independiente sugerido: `Octavio-GR/toroide-blog` (nombre provisional; no creado ni aprobado como recurso existente).
  - La plataforma de hosting y el mecanismo final de despliegue permanecen por decidir y verificar.
  - Priorizar HTML5 semántico, CSS estático, accesibilidad WCAG 2.1 AA y ausencia de runtime JavaScript en el blog publicado. Un generador de compilación puede producir HTML, CSS, XML y recursos estáticos; PowerShell 5.1 es una opción de implementación, no una decisión cerrada.
  - Modelo de contenido previsto: identificador editorial, identificador histórico, título, slug, fechas, categoría, etiquetas, estado editorial, URL de origen, hash de contenido y URL canónica. No inventar valores ausentes.
- **Plan de arquitectura y ejecución:**
  - [ ] **FOUNDATIONS:** documentar arquitectura, límites entre sitio principal/blog/archivo, modelo de contenido, taxonomías, estructura de directorios, estrategia de URL, requisitos de hosting y criterios de aceptación.
  - [ ] **FOUNDATIONS:** decidir repositorio y hosting; verificar disponibilidad y capacidades antes de crear recursos o asumir compatibilidad con GitHub Pages.
  - [ ] **FOUNDATIONS:** definir el mapa de rutas históricas y la estrategia de preservación/redirects. No asumir que GitHub Pages ofrece redirecciones HTTP 301 generales; cualquier alternativa debe probarse.
  - [ ] **DESIGN SYSTEM:** adaptar la identidad visual y los tokens existentes de Toroide al blog; validar contraste, jerarquía, navegación, foco visible y diseño adaptable.
  - [ ] **IMPLEMENTATION:** construir plantillas estáticas para inicio, artículo, archivo, categorías, etiquetas, acerca de y error 404; definir navegación y metadatos.
  - [ ] **IMPLEMENTATION:** generar feed XML, sitemap y `robots.txt`; validar enlaces internos, canonicalización, codificación, HTML y accesibilidad.
  - [ ] **IMPLEMENTATION:** definir y probar el generador de compilación; validar que la salida publicada no dependa de JavaScript de ejecución.
  - [ ] **MIGRATION:** migrar únicamente contenido con destino editorial aprobado; preservar originales y trazabilidad por `legacy_id`; excluir C y material sin autorización.
  - [ ] **MIGRATION:** comprobar integridad de texto, metadatos, medios asociados con evidencia, enlaces y hashes antes de aprobar cada lote.
  - [ ] **DEPLOYMENT:** verificar DNS, dominio personalizado, HTTPS, URL canónica, hosting y despliegue en un entorno controlado.
  - [ ] **DEPLOYMENT:** probar rutas antiguas y estrategia de redirección; mantener Blogger disponible hasta completar validación y decidir expresamente la transición.
- **Restricciones de ejecución vigentes:** no modificar el sitio público ni desplegar contenido del blog durante la fase de planificación; no crear repositorios, cambiar DNS ni publicar sin autorización explícita. La actualización de este checklist no equivale a implementar o desplegar la arquitectura.
- **Acción inmediata:** completar FOUNDATIONS y documentar decisiones técnicas verificables antes de crear el repositorio o modificar DNS.
- **Criterio de cierre PT-005:** archivo histórico y procedencia preservados; destinos editoriales aprobados; nueva arquitectura documentada y validada; plataforma, rutas y estrategia de transición verificadas; contenido migrado por lotes con QA; despliegue y publicación autorizados y comprobados por separado.

### PT-006 — Narrativa profesional basada en evidencia

- **Estado:** Activo propuesto.
- **Fuente:** `toroide/DO_NOT_FORGET.md` (DF-006).
- **Acción:** reunir experiencias, decisiones, aprendizajes y artefactos demostrables que apoyen el objetivo de empleabilidad.
- **Criterio de cierre:** texto aprobado por el usuario, concreto y verificable, sin inflar credenciales ni resultados.

### PT-007 — Estrategia de monetización y diagnóstico de AdSense

- **Estado:** Activo; diagnóstico incompleto.
- **Fuente:** `toroide/DO_NOT_FORGET.md` (DF-007 y DF-010).
- **Evidencia disponible:** el usuario informó avisos sobre anuncios en pantallas sin contenido de editor y contenido de bajo valor.
- **No demostrado:** las URL exactas afectadas, el alcance del problema y qué corrección resolvería la revisión.
- **Acción:** inventariar las páginas que contienen anuncios o son candidatas a mostrarlos; clasificar contenido sustancial, índices/navegación, páginas en construcción y posibles páginas de bajo valor; contrastar los hallazgos con la política vigente.
- **Criterio de cierre:** mapa de URL con hallazgos verificables, correcciones prioritarias y revisión documentada antes de que el usuario decida solicitar una nueva evaluación. No prometer aprobación.

### PT-008 — Easter egg discreto

- **Estado:** Por decidir.
- **Fuente:** `toroide/DO_NOT_FORGET.md` (DF-008).
- **Acción:** decidir si se desea la experiencia y definir pista y recompensa aptas para todo público. No crear flujos hacia pornografía ni exponer datos personales.
- **Criterio de cierre:** concepto aprobado antes de implementarse; si se aprueba, debe ser accesible por teclado, no engañoso respecto a seguridad y respetuoso de la privacidad.

### PT-009 — «Papa Pascual eggs»

- **Estado:** Aplazado por decisión confirmada el 2026-10-28.
- **Fuente:** `toroide/DO_NOT_FORGET.md` (DF-002).
- **Acción:** ninguna durante el cierre acelerado. Reabrir solo si el usuario lo prioriza y define el concepto.
- **Restricción:** no inferir significado, diseño, contenido ni alcance.

### PT-010 — Concepto del cubo Rubik

- **Estado:** Descartado por decisión confirmada el 2026-10-28.
- **Fuente:** `toroide/DO_NOT_FORGET.md` (DF-003).
- **Acción:** ninguna.
- **Restricción:** no reintroducir sin una nueva decisión explícita del usuario.

### PT-011 — Optimización de recursos y pipeline

- **Estado:** Diferido; prioridad media.
- **Fuente:** `docs/TECH_DEBT.md` (TD-002).
- **Acción:** no añadir minificación, optimización SVG ni compresión automatizada hasta que exista una necesidad justificada y un pipeline apropiado.
- **Criterio de cierre:** decisión revisada ante una necesidad medible; no crear infraestructura por anticipado.

### PT-012 — Validación continua (CI)

- **Estado:** Diferido; prioridad media.
- **Fuente:** `docs/TECH_DEBT.md` (TD-003).
- **Acción:** mantener las validaciones locales existentes. Reevaluar CI si aparece una necesidad concreta de integración, compilación o despliegue automatizado.
- **Criterio de cierre:** decisión documentada basada en necesidad operativa, no en la mera disponibilidad de GitHub Actions.

### PT-013 — Jerarquía de CTA del Hero

- **Estado:** Diferido; prioridad baja.
- **Fuente:** `docs/TECH_DEBT.md` (TD-004).
- **Acción:** revisar cuando el contenido permita evaluar la importancia relativa de las acciones.
- **Criterio de cierre:** jerarquía justificada por contenido y evaluada en la interfaz; no reabrir solo por preferencia estética.

### PT-014 — Estandarización de directorios de exhibits

- **Estado:** Completado según el registro.
- **Fuente:** `docs/TECH_DEBT.md` (TD-005).
- **Acción:** ninguna, salvo que evidencia nueva revele una regresión.

### PT-015 — Consistencia de nombres del repositorio

- **Estado:** Completado según el registro.
- **Fuente:** `docs/TECH_DEBT.md` (TD-006).
- **Acción:** ninguna, salvo que evidencia nueva revele una regresión.

## 4. Portafolio profesional y CV

- [ ] Revisar el contenido y metadatos de los seis PDF locales antes de cualquier publicación.
- [ ] Definir qué especialidades profesionales se presentarán públicamente.
- [ ] Decidir si los CV se publicarán, se entregarán bajo solicitud o permanecerán locales.
- [ ] Revisar privacidad de datos personales y laborales.
- [ ] Definir enlaces, etiquetas y ubicación de acceso desde el sitio, si se aprueba la publicación.
- [ ] Confirmar que la narrativa profesional complementa, pero no sustituye, la evidencia técnica.
- **Restricción vigente:** los seis PDF no forman parte de esta intervención ni de ningún commit de mantenimiento hasta tomar la decisión de publicación.

## 5. Orden recomendado de ejecución

1. [x] Cerrar el mantenimiento y la validación consolidada del repositorio. La procedencia de los respaldos locales permanece desconocida; se conservan sin cambios.
2. [ ] Recuperar referencias históricas del logo y decidir la identidad visual; después reevaluar la animación y el octágono.
3. [ ] PT-005: preservar y cerrar el archivo histórico; completar FOUNDATIONS y después DESIGN SYSTEM, IMPLEMENTATION, MIGRATION y DEPLOYMENT del blog estático en `blog.octaviogro.xyz`, con aprobación editorial y QA por separado. No desplegar ni migrar en bloque.
4. [x] PT-004: documentar la ecuación introductoria del toroide circular, sus parámetros y límites.
5. [ ] PT-006: construir la narrativa profesional a partir de artefactos verificables y decidir el destino de los CV.
6. [ ] PT-007: diagnosticar AdSense mediante inventario de URL y políticas vigentes, sin presuponer la causa.
7. [ ] PT-008: resolver explícitamente el diseño del easter egg antes de implementarlo.
8. [x] PT-001: cerrado en el alcance aprobado. No reabrir sin prioridad explícita o evidencia nueva.
9. [x] PT-002: observado, prioridad baja. No reabrir sin prioridad explícita o evidencia nueva.
10. [x] PT-003: diferido. No reabrir sin prioridad explícita o evidencia nueva.
11. [ ] Mantener las ideas aplazadas y descartadas cerradas hasta que cambien las condiciones o el usuario decida reabrirlas.

## 6. Criterios de cierre global

- [ ] No hay estados contradictorios entre roadmap, hitos, auditorías, deuda técnica, registro de decisiones y evidencia.
- [ ] Cada elemento marcado como completado tiene una fuente o prueba identificable.
- [ ] Cada pendiente importante tiene fuente, acción siguiente y criterio de cierre.
- [ ] Las decisiones diferidas y descartadas no se presentan como trabajo activo.
- [ ] Las limitaciones conocidas no se expresan como capacidades verificadas.
- [ ] Los enlaces y las rutas documentales relevantes apuntan a archivos existentes.
- [x] La validación consolidada no deja errores conocidos sin clasificar dentro del alcance acordado; la procedencia de los respaldos queda registrada como no demostrada.
- [ ] El commit de esta reconciliación contiene únicamente `toroide/MASTER_CHECKLIST.md` y excluye cambios locales ajenos y los seis PDF.
- [x] El despliegue del checklist se comprobó después del push mediante comparación exacta del blob publicado con el commit `8f371827742218dc5d74c3b2c851864aa9dc99b7`.

## Regla para evitar ciclos de revisión

1. Recopilar la evidencia disponible una sola vez.
2. Analizarla como conjunto y consolidar hallazgos.
3. Corregir los hallazgos aceptados en una intervención coherente.
4. Ejecutar una validación final dirigida a los criterios de aceptación.
5. Reabrir una comprobación solo si falla una prueba, cambia el alcance o aparece evidencia contradictoria.

**No volver a solicitar contenido ya compartido salvo que exista una discrepancia concreta y explicada.**
**No marcar una tarea como completada solo porque esté documentada.**
**No publicar cambios futuros sin autorización explícita.**
