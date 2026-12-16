# Banco editorial: CI/CD, herramientas y flujo de trabajo con IA

## Qué hice y por qué

Convertí las ideas compartidas por José en un inventario editorial para que no dependan de esta conversación. La nota funciona como fuente maestra de ideas; el CMS queda para borradores que ya tengan una intención, un ejemplo y un esquema suficientemente claros. No creé borradores en Payload.

La línea que conecta estas propuestas es **cómo construyo, documento, pruebo y despliego proyectos de software en la práctica**. Esto mantiene el blog enfocado aunque se toquen herramientas distintas: cada artículo debe partir de una necesidad concreta, mostrar el proceso real y dejar una guía útil que otra persona pueda repetir.

## Series y temas posibles

### 1. CI/CD de GitHub y GitLab

- **Cómo funciona un pipeline de CI/CD**: explicar pipeline, job, etapas y runner con un ejemplo pequeño que se pueda seguir de principio a fin.
- **Primer pipeline de GitHub Actions**: configurar verificaciones básicas y explicar cada parte del YAML.
- **Primer pipeline de GitLab CI**: el mismo recorrido conceptual en `.gitlab-ci.yml`; precisar que el runner ejecuta los jobs y que la configuración define el pipeline.
- **GitHub-hosted runners y minutos gratuitos**: explicar qué uso es gratuito para repositorios públicos y cuáles son los límites que siguen aplicando. Revisar la documentación y la política vigente justo antes de publicar; evitar decir “sin límite” sin matices.
- **GitLab runners y minutos de cómputo**: distinguir runners compartidos de GitLab.com, runners propios y límites por plan. Las cuotas cambian; incluir fecha de consulta y enlace oficial.
- **Caso real: desplegar este blog con GitHub Actions, Docker y GHCR**: documentar el flujo existente en el repositorio, desde las verificaciones hasta el despliegue y el warm-up. Hay material relacionado en `blog/docs/runbooks/ci-cd.md` y un borrador previo en `blog/docs/agent-notes/2026-07-08-borrador-notion-ci-cd.md`; revisar vigencia y exactitud antes de reutilizarlo.

### 2. Pipelines más rápidos y confiables

- **Cómo reducir el tiempo de CI paralelizando verificaciones**: medir primero una ejecución, identificar tareas independientes, ejecutar en paralelo y comparar resultados y duración.
- **Qué conviene paralelizar y qué debe esperar**: explicar dependencias entre lint, pruebas unitarias, build y E2E, con una matriz sencilla de etapas.
- **Cómo evitar pipelines lentos sin sacrificar confianza**: caché, selección de pruebas, artefactos y ejecución por cambios, usando ejemplos medidos.

El workflow actual de este blog tiene una secuencia de lint, build/push, deploy y warm-up; el workflow de pull request ejecuta lint. No presentarlo como ejemplo de E2E paralelos si ese flujo aún no existe. Para un antes/después auténtico, usar mediciones de otro proyecto o instrumentar primero el caso.

### 3. Planeación e implementación asistidas por IA

- **Cómo paso de una idea a un plan técnico con IA**: partir de contexto y restricciones reales, pedir análisis con razonamiento profundo, revisar supuestos y convertir el plan en entregables verificables.
- **Cómo divido una tarea grande en incrementos implementables**: definir cortes que puedan probarse y revisarse por separado, incluyendo criterios de aceptación y dependencias.
- **Cómo continúo una implementación en sesiones nuevas sin perder contexto**: preparar un handoff compacto por incremento; enlazar con la entrada existente sobre compactación de contexto y con la serie de harnesses.
- **Cómo uso MCP de GitHub, Notion y Playwright en tareas de desarrollo**: un artículo o caso por flujo; explicar qué contexto aporta cada servidor, qué acciones puede ejecutar y cómo limitar permisos.
- **Cómo uso pruebas unitarias y E2E dentro de este flujo**: mostrar qué riesgo cubre cada nivel, cómo se decide dónde probar y cómo se incorporan las pruebas al pipeline.

Presentar estos artículos como experiencia reproducible, no como una receta universal. Mostrar también cuándo la propuesta del modelo necesita corrección humana.

### 4. Documentación técnica conectada

- **Cómo organizar documentación de proyecto con Diátaxis**: explicar tutoriales, guías de tareas, referencia y explicación mediante ejemplos del mismo proyecto.
- **Cómo uso Obsidian para navegar relaciones entre documentos**: enseñar un grafo que responda preguntas reales, no solo una captura decorativa; explicar enlaces, notas y límites del grafo.
- **Índice de herramientas y prácticas del proyecto**: crear una página hub cuando ya existan varias guías relacionadas y enlaces suficientes. Puede agrupar documentación, CI/CD, pruebas, automatización e IA.

### 5. Gemini como herramienta aplicada

Tratarlo como una serie de experimentos con tareas concretas, no como un catálogo general de funciones. Posibles casos: NotebookLM para sintetizar fuentes del proyecto; Workspace para preparar documentos; generación de video para demos; generación de imagen o música; integración de IA en el trabajo diario y uso del almacenamiento asociado.

En cada caso indicar qué se intentó, qué entrada se usó, cuánto trabajo ahorró, qué salió mal y para quién resulta útil. Los nombres, límites, disponibilidad, precios e integraciones de productos cambian: verificarlos con documentación oficial y fechar la revisión.

## Orden editorial sugerido

1. **Cómo funciona un pipeline CI/CD y qué hace un runner**: base conceptual para las demás piezas.
2. **Cómo automatizo el despliegue de este blog con GitHub Actions y Docker**: artículo práctico con evidencia del repositorio y capturas del flujo.
3. **GitHub Actions vs. GitLab CI para un proyecto pequeño**: comparación acotada, con límites vigentes y criterios de elección.
4. **Cómo optimizar un pipeline lento con jobs paralelos**: publicar cuando haya mediciones comparables y un caso real verificable.
5. **Cómo organizo documentación técnica con Diátaxis** y luego **cómo conecto esas notas con Obsidian**.
6. **Cómo convierto una tarea grande en un plan de incrementos con IA** y **cómo continúo el trabajo en sesiones nuevas**; enlazar con compactación de contexto y harness.
7. Publicar los casos de MCP y Gemini cuando haya un flujo real, pruebas y resultados propios que compartir.

El orden puede cambiar si un proyecto en curso produce primero un caso más sólido. La calidad y la experiencia demostrable pesan más que cumplir una frecuencia fija.

## Enlaces internos que conviene preparar

- CI/CD y pipelines ↔ las entradas existentes de Git Flow, branching estratégico y Pull Requests/Merge Requests.
- Paralelismo de CI ↔ el artículo de pruebas unitarias/E2E y el caso real de despliegue.
- Planeación con IA, sesiones nuevas y MCP ↔ las entradas existentes de compactación de contexto, harness y artículos de OpenClaw cuando la relación sea directa.
- Diátaxis y Obsidian ↔ la página hub de documentación, una vez que haya un conjunto suficiente de artículos.
- Gemini ↔ demos o proyectos donde se haya usado el resultado multimedia.

Los enlaces deben ayudar a continuar una tarea o entender un concepto; evitar añadir enlaces solo por aumentar el enlazado interno.

## Formatos visuales y multimedia

- Diagramas propios para pipeline, dependencias entre jobs y flujo de planificación por incrementos.
- Capturas anotadas de configuraciones y resultados, limpiando secretos, tokens, identificadores privados y datos personales.
- Mini demostraciones reproducibles en repositorios de ejemplo o fragmentos probados.
- Probar un video corto tipo **motion graphics** o infografía animada para explicar un concepto (pipeline, runner o paralelismo). “Infografía animada” o “motion graphics” describe mejor el formato que “infomotion”.
- Pilotar el video en una sola entrada; reutilizar el guion para un diagrama estático y clips cortos si el resultado compensa el esfuerzo.

## Cuándo convertir una idea en borrador del CMS

Crear un borrador cuando la idea tenga, como mínimo:

1. Una pregunta concreta que responderá y un lector definido.
2. Un título provisional centrado en esa pregunta.
3. Una descripción de la promesa y un esquema de secciones.
4. Una experiencia, prueba o ejemplo propio que sostenga el artículo.
5. Enlaces internos previstos y las fuentes externas que deberán verificarse.
6. Una idea de imagen, diagrama o demo, si ayuda a comprender el contenido.

Una nota breve de una sola línea puede seguir en este banco editorial. Evitar llenar el CMS con títulos sin enfoque: hace más difícil priorizar y mantener fechas, categorías y metadatos que todavía no están decididos.

## Revisión antes de publicar

- Verificar cuotas, precios, modelos, funciones y disponibilidad en las fuentes oficiales más recientes; agregar fecha de revisión y enlazar las fuentes.
- Ejecutar los comandos de ejemplo y comprobar capturas contra la interfaz actual.
- Distinguir lo que hace hoy el workflow del blog de las mejoras propuestas o de ejemplos hipotéticos.
- Comprobar que cada artículo tenga una intención diferenciada y no canibalice otro post existente; consolidar o enlazar cuando dos temas respondan a la misma pregunta.
- Añadir enlaces a los artículos relacionados y actualizar el hub cuando haya suficiente contenido.

## Fuentes oficiales iniciales

- GitHub Actions, facturación y uso: https://docs.github.com/en/actions/concepts/billing-and-usage
- GitLab CI/CD, compute minutes: https://docs.gitlab.com/ci/pipelines/compute_minutes/
- GitLab CI/CD, introducción y runners: https://docs.gitlab.com/ci/quick_start/

Estas páginas sirven como punto de partida, no como cifras permanentes. Revalidar su contenido al redactar cada artículo.
