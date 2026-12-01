# Guion · Desarrollo agéntico en SPICENODE

**Presentación:** `presentacion-desarrollo-agentico.html` · 27 diapositivas · ~23 minutos

| Bloque   | Presenta                      | Diapositivas | Tiempo  |
| -------- | ----------------------------- | ------------ | ------- |
| Apertura | Alejandro                     | 1–5          | ~3 min  |
| Técnica  | Jose (Tech Lead)              | 6–16         | ~11 min |
| Práctica | Ibai                          | 17–24        | ~6 min  |
| Cierre   | Alejandro                     | 25–27        | ~3 min  |

**Controles:** `→` / espacio avanzan · `←` retrocede · `F` pantalla completa ·
`M` quita las animaciones si el proyector va lento. Al cambiar de presentador aparece
solo la cortinilla «Turno de…»: es la señal para pasar el mando.

> Consejo general: no leáis las diapositivas. Cada una tiene una idea; decidla con
> vuestras palabras y dejad que la pantalla ponga los datos.

---

## Bloque 1 · Alejandro (apertura)

### 1 · Portada — 20 s

> «Buenos días. Somos el equipo de SPICENODE y hoy no venimos solo a enseñar la
> aplicación, sino **cómo la hicimos**: con un método propio de desarrollo agéntico
> que gasta pocos tokens. Al terminar lo empaquetamos como mod para OpenCode, Claude
> Code y Codex, y hoy os enseñamos los dos: el proyecto y el método.»

### 2 · Quién presenta — 30 s

> «Yo, Alejandro, llevo el frontend y la estética, y abro y cierro. Jose es el Tech
> Lead y os contará toda la parte técnica. Ibai, de backend y administración, os
> enseñará los agentes funcionando y cómo podéis usarlos vosotros.»

### 3 · Punto de partida — 40 s

- Tres personas, un mes (26/10 → 26/11), dos sprints.
- Cero euros en licencias: el recurso escaso eran los **tokens**.
- El producto: subes el ZIP de un proyecto web y SPICENODE lo analiza sin
  ejecutarlo: dependencias, grafo, calidad, SEO e informe.

### 4 · El problema — 40 s

> «Un agente sin contexto se pasa la sesión explorando el repositorio, reabre
> decisiones que ya estaban tomadas e inventa convenciones. Todo eso son tokens que
> no avanzan el producto. Con un plan gratuito, eso significa quedarte sin IA a
> mitad de tarea.»

### 5 · La idea central — 40 s

> «Nuestra respuesta fue sencilla: **la documentación es el contexto**. No
> documentamos al final para el profesor; documentamos al principio para que
> cualquier agente, o cualquier compañero, empiece una tarea leyendo poco y
> acertando a la primera.»

**Pase a Jose:** «Jose os explica cómo lo organizamos técnicamente.»

---

## Bloque 2 · Jose (Tech Lead)

### 6 · Arquitectura del sistema — 1 min

- Cuatro piezas: web en React + Vite, API en NestJS, PostgreSQL con Prisma, y un
  worker con el motor de análisis en Python.
- La cola de análisis vive en PostgreSQL (ADR-003): un trabajo activo por usuario,
  lease de 45 s y tres intentos como máximo.
- El contrato `result-v1` se valida en los dos lados: si un resultado viene
  alterado, no se guarda.
- Análisis pasivo: nunca se ejecuta el contenido del ZIP. Sesiones según ADR-001.

### 7 · Contexto por capas — 1 min

> «La documentación es una pirámide. Arriba, `AGENTS.md`: corto y se carga siempre.
> Debajo, arquitectura y flujo de Git. Después la tarea concreta, el prompt del
> módulo y, solo si hace falta, los ADR. El coste fijo de cada sesión es mínimo.»

### 8 · Por qué funciona — 1 min 20 s

- Trazabilidad: cada historia SP-xx tiene issue, rama y PR.
- Límites con números, no con adjetivos: un agente no puede «interpretarlos».
- Siete ADR: las decisiones se citan, no se discuten otra vez.
- Definition of Done con comandos verificables.
- Prohibido dar por hecho lo que no está comprobado.

**Jose explica qué es un ADR** al llegar al punto de los siete ADR:

> «Un ADR, *Architecture Decision Record*, es un documento corto que deja por escrito
> una decisión técnica importante: qué decidimos, por qué y qué alternativas
> descartamos. Por ejemplo, el ADR-003 fija que la cola de análisis va en PostgreSQL
> y no en Redis. Así ni una persona ni un agente vuelve a abrir ese debate: lo lee y
> lo aplica, y eso ahorra tokens y discusiones.»

Más detalle en el apartado [¿Qué es un ADR?](#qué-es-un-adr) al final del guion.

### 9 · Prompt engineering — 1 min

> «Un prompt nuestro no es una petición, es un contrato. Este es el real de la
> subida de ZIP: qué historias cubre, qué leer, el contrato del endpoint con sus
> errores, cuándo debe pararse el agente y hasta el mensaje del commit. Cada sección
> elimina una pregunta que el agente resolvería explorando o inventando.»

### 10 · Flujo de trabajo — 50 s

Planificar en el tablero → cargar contexto → implementar en rama `feature/` →
verificar → publicar con el agente de Git → integrar con CI y revisión humana.
Cada sesión queda en `AI_LOG`.

### 11 · El método en nueve comandos — 1 min

> «Todo lo que acabamos de ver lo hacíamos a mano durante el proyecto. Al terminar
> lo empaquetamos: cada práctica es hoy un comando.»

Recorred tres con su evidencia real: `/sp-inicio` (el 26/10 escribimos docs, backlog
y prompts antes de programar), `/sp-revisar` (#119, tres defectos reales) y
`/sp-relevo` (SP-75 en dos entregas). Si os preguntan: los comandos son del 1/12; las
prácticas, de todo el proyecto, y están en `AI_LOG`.

### 12 · Verificación automática — 1 min 10 s

> «El agente propone, la CI decide. Formato, tipos, pruebas con PostgreSQL temporal,
> pruebas del motor en Python y navegador en escritorio y móvil. Luego el gate, la
> política de ramas, el despliegue y siempre una persona distinta del autor. Lo
> determinista no gasta ni un token del modelo.»

**Jose explica qué es la CI** justo después:

> «La CI, integración continua, es un conjunto de comprobaciones automáticas que
> GitHub ejecuta cada vez que alguien abre o actualiza una pull request: formato,
> tipos, pruebas y build. Si algo falla, la PR no se puede integrar. Así no
> dependemos de que la IA o una persona diga “funciona”: lo demuestra una máquina, y
> esa comprobación no gasta ni un token.»

Más detalle en el apartado [¿Qué es la CI?](#qué-es-la-ci) al final del guion.

### 13 · Ocho reglas de tokens — 40 s

Recorred dos o tres con ejemplo: «una issue, una sesión», «referenciar, no pegar» y
«la CI como juez».

### 14 · Sesión real #164 — 1 min 15 s

> «Una sesión real: roles administrativos y arrastre de ZIP. Este fue el prompt de
> arranque. Toda la documentación pesa unos 252 k tokens; la sesión cargó
> **10,8 k, 23 veces menos**.»

Datos del registro real de Codex (05/11, 95 minutos):

- 29,5 M de tokens procesados en 173 peticiones.
- **97 % servido desde caché**: como el contexto por capas no cambia entre turnos,
  el proveedor lo reutiliza.
- 149 k tokens de salida.
- **12 % del límite semanal del plan** (del 16 % al 28 %).
- Resultado: 153 pruebas de API en verde y 44/44 pruebas de navegador.

### 15 · Fragmentación del trabajo — 1 min

> «Con planes gratuitos el límite llega siempre. Partimos el trabajo en fragmentos
> que caben en lo que queda. Por encima del 50 %, construir; entre el 25 y el 50 %,
> cerrar sin abrir nada nuevo; por debajo del 25 %, relevo: rama de respaldo, nada
> roto y el siguiente paso escrito. Así pasó con SP-75, en dos entregas, y con la
> issue #66, que se retomó tras un cierre accidental.»

### 16 · Configuración — 40 s

> «Cada agente es un Markdown con sus permisos. El de Git, por ejemplo, no puede
> editar código ni hacer force push, y solo lee el estado sin preguntar. Cada
> comando inyecta únicamente el resumen que necesita: `git diff --stat`, no el diff
> entero.»

**Pase a Ibai:** «Ibai os enseña cómo se usa todo esto en el día a día.»

---

## Bloque 3 · Ibai (práctica)

### 17 · Herramientas — 40 s

OpenCode orquesta, Codex implementa tareas acotadas, GitHub verifica (Projects,
Issues, Actions, CODEOWNERS) y el equipo decide. En el centro, la documentación
común.

### 18 y 19 · Subagentes con casos reales — 1 min 30 s

Un caso por agente, todos sacados de `AI_LOG`:

- **`spice`** (`/sp-tarea`): SEO estático (#83). Registró la ampliación y el ADR-004
  *antes* de programar.
- **`spice-explorador`** (`/sp-buscar`): tres rutas con línea, cero archivos volcados.
- **`spice-implementador`**: #164, 153 pruebas y 44/44 en navegador.
- **`spice-revisor`** (`/sp-revisar`): #119, tres defectos reales de accesibilidad y responsive.
- **`spice-git`** (`/sp-pr`): PR #207 con plantilla fija.
- **`spice-cronista`** (`/sp-registro`): #81, con la revisión pendiente marcada como pendiente.

### 20 · Instalación — 50 s

> «Todo esto está en `agentes-spicenode`. Se clona y un solo instalador detecta si
> tenéis OpenCode, Claude Code o Codex y lo instala en cada uno. El primer paso es
> `/sp-inicio`: un examen de diez bloques que genera toda la documentación por capas.
> La guía completa está en spicenode.github.io/agentes-spicenode.»

### 21 · Caso real: TaskFlow — 1 min 15 s

> «Para comprobar que el método funciona fuera de SPICENODE, lo probamos desde cero
> con un proyecto nuevo: TaskFlow, un Kanban local con FastAPI, SQLite y React.»

Datos reales (git log, `AI_LOG` del proyecto y registro de sesiones de OpenCode, 1/12):

- 22:25 `/sp-inicio` → 22:38 documentación (14 archivos, ~10,8 k tokens).
- 22:47 SP-01, 23:00 SP-02 y 23:15 SP-03: **3 de 8 historias en 53 minutos**, cada
  una con revisión READY (4, 3 y 5 correcciones), commit y registro.
- 1.053 líneas en 45 archivos y 10 commits, con un modelo gratuito de OpenCode: 0 €.
- 18,3 M tokens procesados, con el 96 % de la entrada servida desde caché.

> «Y aquí está lo honesto: a las 23:18 saltó el límite a mitad de SP-04. Quedaron 7
> archivos sin commit y sin relevo escrito, porque el aviso llegó tarde. La lección es
> escribir el relevo al empezar cada historia, no al final.»

### 22 · Gobernanza — 30 s

> «La IA acelera, las personas deciden. Nada se publica en ramas protegidas, revisa
> alguien distinto del autor y todo queda registrado.»

### 23 · Trazabilidad — 40 s

> «97 PR integradas y 93 sesiones registradas crecen juntas: el trabajo con IA no se
> queda en el chat, acaba revisado en el repositorio.»

### 24 · Más contexto, mejores entregas — 50 s

> «Cada barra es todo el contexto escrito que tenían los agentes ese día: de 67 k a
> 253 k tokens. Y la línea es la batería de pruebas de cada entrega: de 14 a 153.
> Cuanto más sabían los agentes de la app, más completo y mejor probado era lo que
> entregaban.»

**Pase a Alejandro:** «Alejandro cierra con los números del arranque.»

---

## Bloque 4 · Alejandro (cierre)

### 25 · El arranque en datos — 50 s

> «El 26 de octubre no programamos casi nada: escribimos el contexto. 28 commits de
> documentación, backlog y prompts. Al día siguiente, con las primeras sesiones
> agénticas, 86 commits: el triple. Y 183 en la primera semana.»

### 26 · Resultados — 40 s

381 commits, más de 200 issues y PR, 75 documentos con 7 ADR y 93 sesiones
registradas. Producto completo: cuentas, proyectos, ZIP, análisis, grafo,
resultados, informe y administración.

### 27 · Cierre — 20 s

> «El desarrollo agéntico no consiste en pedirle más a la IA, sino en darle menos y
> mejor. Menos tokens, más producto. ¿Preguntas?»

---

## Preguntas que pueden haceros

- **¿Los datos son reales?** Sí. Commits y PR salen de Git y GitHub; las sesiones,
  de `docs/AI_LOG.md`; el consumo de la #164, del registro local de Codex. Lo que es
  estimación (tokens ≈ caracteres ÷ 4) lo pone en la propia diapositiva.
- **¿Por qué la semana 3 y 4 tienen pocos commits?** Contestad con lo que pasó de
  verdad; la gráfica no lo oculta.
- **¿El análisis ejecuta el código subido?** No, nunca: es pasivo.
- **¿Puedo usar vuestros agentes?** Sí: `github.com/SPICENODE/agentes-spicenode`, con
  documentación en `spicenode.github.io/agentes-spicenode`.
- **¿Usasteis estos comandos durante el proyecto?** Usamos el método (capas, prompts,
  agente de Git, `AI_LOG`, relevos); los comandos `/sp-…` lo empaquetaron al final. Su
  primer uso completo es TaskFlow.
- **¿Qué es un ADR?** Ver el apartado [¿Qué es un ADR?](#qué-es-un-adr).
- **¿Qué es la CI?** Ver el apartado [¿Qué es la CI?](#qué-es-la-ci).

---

## ¿Qué es un ADR?

**ADR** son las siglas de *Architecture Decision Record*: registro de decisión de
arquitectura. Es un documento breve (una o dos páginas) que deja por escrito **una**
decisión técnica importante, el motivo y sus consecuencias.

### Qué contiene

| Apartado                    | Qué responde                                              |
| --------------------------- | --------------------------------------------------------- |
| Título y número             | Qué se decide (`ADR-003 · Cola durable PostgreSQL…`)       |
| Estado y fecha              | Aceptada, provisional o sustituida; quién la autorizó      |
| Contexto                    | Por qué había que decidir y con qué restricciones          |
| Decisión                    | Qué se elige, en frases concretas                          |
| Alternativas descartadas    | Qué otras opciones había y por qué no                      |
| Consecuencias               | Qué implica para el código, el equipo y los agentes        |

### Por qué los usamos

- **Las decisiones no se vuelven a discutir.** Si alguien quiere cambiar una, abre un
  ADR nuevo que sustituye al anterior; no se cambia en mitad de otra tarea.
- **Ahorran tokens.** Un agente que lee el ADR aplica la decisión directamente, en vez
  de explorar el código para deducirla o proponer otra distinta.
- **Dejan historia.** Dentro de un año se sabe por qué se hizo así, no solo qué se hizo.
- **Encajan en el método.** Son la capa 5 del contexto por capas: solo se leen cuando
  la tarea las cita. `/sp-inicio` genera el primero (`ADR-000`, el stack del proyecto).

### Los 7 ADR de SPICENODE

| ADR     | Decisión                                                                 |
| ------- | ------------------------------------------------------------------------ |
| ADR-001 | Mantener JWT corto y añadir refresh rotatorio hasheado con revocación     |
| ADR-002 | Cola durable para el correo de recuperación de contraseña                |
| ADR-003 | Cola de análisis durable en PostgreSQL (no Redis) para integrar el motor Python |
| ADR-004 | Evidencia SEO estática opcional                                          |
| ADR-005 | Evidencia de calidad y optimización estática                             |
| ADR-006 | Google Identity Services con sesión propia                               |
| ADR-007 | Calidad detallada aditiva y compatible con los análisis anteriores        |

**Ejemplo para el tribunal**: el ADR-003 explica que el equipo no tenía Redis ni Docker
en local y que PostgreSQL ya funcionaba, así que la cola de análisis se hizo con filas
de PostgreSQL. Cualquier agente que toque la cola lo lee y no propone Redis.

---

## ¿Qué es la CI?

**CI** son las siglas de *Continuous Integration*: integración continua. Es un sistema
que, cada vez que alguien sube cambios o abre una pull request, ejecuta
automáticamente las comprobaciones del proyecto (formato, tipos, pruebas, build) en un
servidor limpio. Si alguna falla, la PR queda marcada en rojo y no se integra.

En SPICENODE la CI está hecha con **GitHub Actions** (gratuito con el Student Pack) y
vive en `.github/workflows/`.

### Nuestros workflows

| Workflow            | Qué comprueba                                                                 |
| ------------------- | ----------------------------------------------------------------------------- |
| `quality.yml` · job estático     | `format:check`, `check` (tipos y lint), `test:regression:check`, `build` y documentación |
| `quality.yml` · job integración  | `npm test` con PostgreSQL temporal y migraciones, `test:deploy` y `test:python` (motor) |
| `quality.yml` · job navegador    | Playwright en escritorio y móvil, 2 shards en paralelo, con evidencia si falla |
| `quality.yml` · gate             | Exige que todos los jobs anteriores estén en verde                            |
| `branch-policy.yml` | Que el flujo de ramas sea `feature → develop → premain → main` y quién puede abrir PR a `main` |
| `deploy-develop.yml`| Al integrar en `develop`, reutiliza la evidencia de la PR y despliega imágenes ARM64 en Oracle |

### Por qué es clave en el desarrollo agéntico

- **La IA propone, la CI decide.** Un agente puede equivocarse o afirmar que algo
  funciona sin haberlo probado. La CI lo comprueba siempre, igual para todos.
- **No gasta tokens.** Ejecutar 150 pruebas en GitHub Actions no consume nada del plan
  de IA; pedirle al modelo que «revise si todo funciona» sí.
- **Atrapa regresiones.** Las pruebas de navegador detectaron, por ejemplo, selectores
  ambiguos tras añadir un buscador (sesión de #79 en `AI_LOG`), y se corrigieron sin
  quitar comprobaciones.
- **No sustituye a la persona.** CI en verde no es aprobación: siempre revisa alguien
  distinto del autor.

### CI y CD

- **CI** (integración continua): comprobar automáticamente cada cambio.
- **CD** (despliegue continuo): publicar automáticamente lo que ha pasado la CI. En
  SPICENODE es `deploy-develop.yml`, que despliega `develop` en el servidor de Oracle.

---

## Glosario de siglas y términos

### Siglas

| Sigla | Significado | En la presentación |
| ----- | ----------- | ------------------ |
| **ADR** | Architecture Decision Record (registro de decisión de arquitectura) | Documento que fija una decisión técnica para no volver a discutirla (ADR-001 sesiones, ADR-003 cola…). |
| **AI_LOG** | Registro de sesiones con IA | `docs/AI_LOG.md`: una entrada por sesión con lo que se hizo y se comprobó. |
| **API** | Application Programming Interface | La interfaz HTTP del backend (`/api/v1`). |
| **ARM64** | Arquitectura de procesador ARM de 64 bits | La del servidor de Oracle donde se despliega `develop`. |
| **CI** | Continuous Integration (integración continua) | Los workflows de GitHub Actions que validan cada PR (ver [¿Qué es la CI?](#qué-es-la-ci)). |
| **CD** | Continuous Deployment (despliegue continuo) | `deploy-develop.yml`: despliega `develop` en Oracle tras pasar la CI. |
| **CLI** | Command Line Interface | Programa de terminal, como el motor de análisis o `opencode`. |
| **CODEOWNERS** | Propietarios de código | Archivo de GitHub que asigna revisores por carpeta. |
| **CSV** | Comma-Separated Values | Formato de las hojas de sprint y backlog. |
| **DTO** | Data Transfer Object | Clase que define y valida los datos que entran en la API. |
| **DoD** | Definition of Done | Lista de comprobaciones para dar una tarea por terminada. |
| **E2E** | End to End (de extremo a extremo) | Pruebas en navegador real (Playwright), escritorio y móvil. |
| **GiB / MiB** | Gibibyte / Mebibyte (1024³ / 1024² bytes) | Límites de memoria del worker y tamaño del ZIP. |
| **HTTPS** | HTTP seguro | Comunicación entre la web y la API. |
| **IA** | Inteligencia artificial | — |
| **ID** | Identificador | SP-xx, número de issue, etc. |
| **JSON** | JavaScript Object Notation | Formato del contrato de resultados `result-v1`. |
| **JS / JSX / TS / TSX** | JavaScript, JavaScript con JSX, TypeScript, TypeScript con JSX | Lenguajes que analiza el MVP. |
| **JWT** | JSON Web Token | Token de sesión corto (ADR-001). |
| **k / M** | Miles / millones | Cantidades de tokens (10,8 k; 29,5 M). |
| **MVP** | Minimum Viable Product (producto mínimo viable) | Lo imprescindible para la entrega. |
| **NIT** | Detalle menor (del inglés *nitpick*) | Severidad más baja del revisor. |
| **ORM** | Object-Relational Mapping | Prisma: traduce entre código y tablas de PostgreSQL. |
| **PI** | Proyecto Intermodular | La asignatura de este proyecto. |
| **PR** | Pull Request | Petición para integrar una rama, con revisión y CI. |
| **RGPD** | Reglamento General de Protección de Datos | Lo que pregunta el examen sobre datos personales. |
| **SEO** | Search Engine Optimization | Uno de los análisis estáticos (ADR-004). |
| **SP-xx** | Historia del backlog de SPICENODE (SP-01, SP-75…) | Identificador de cada tarea. |
| **S1 / S2** | Sprint 1 / Sprint 2 | Prefijos de tareas por sprint (S2-16…). |
| **TFG** | Trabajo de Fin de Grado | Opción del examen inicial del mod. |
| **UI / UX** | User Interface / User Experience | Interfaz y experiencia de usuario. |
| **VPS** | Virtual Private Server | Servidor donde corre el despliegue. |
| **ZIP** | Formato de archivo comprimido | Lo que sube el usuario para analizar. |

### Términos

| Término | Qué es |
| ------- | ------ |
| **Agente** | IA que trabaja con herramientas (leer, editar, ejecutar) para completar una tarea. |
| **Subagente** | Agente especializado al que el principal delega una parte (explorar, revisar, Git). |
| **Desarrollo agéntico** | Desarrollar software con agentes de IA siguiendo un flujo definido. |
| **Token** | Unidad mínima de texto que procesa un modelo; aproximadamente ¾ de palabra. Es lo que consumen los planes. |
| **Contexto** | Todo lo que el modelo tiene «delante» en una petición: instrucciones, archivos y conversación. |
| **Contexto por capas** | Cargar solo la parte de la documentación que la tarea necesita. |
| **Caché (de prompt)** | Reutilización por el proveedor de la parte del contexto que no cambia; es mucho más barata. |
| **Prompt** | Instrucciones que se le dan al modelo. Los nuestros son contratos de trabajo. |
| **Skill** | Paquete de instrucciones que un agente carga cuando lo necesita (p. ej. `cavernicola`). |
| **Modo cavernícola** | Estilo de respuesta mínimo para ahorrar tokens de salida. |
| **Fragmentación** | Partir el trabajo en trozos que caben en el presupuesto de tokens. |
| **Relevo** | Dejar escrito el estado y el siguiente paso para que otra sesión continúe. |
| **Mod / plugin** | Extensión para OpenCode: `agentes-spicenode`. |
| **OpenCode** | Cliente de código abierto para trabajar con agentes desde la terminal. |
| **Codex** | Asistente de programación por agentes que usamos para tareas acotadas. |
| **GitHub Student Pack** | Paquete gratuito de herramientas para estudiantes. |
| **GitHub Projects / Issues / Actions** | Tablero, tareas y automatización (CI) de GitHub. |
| **Backlog** | Lista priorizada de historias pendientes. |
| **Sprint** | Periodo corto (una semana) con un objetivo cerrado. |
| **Rama feature / develop / premain / main** | Flujo de ramas: trabajo → integración → preproducción → producción. |
| **Commit convencional** | Mensaje con formato `tipo(ámbito): descripción`. |
| **Force push** | Sobrescribir la historia remota; prohibido a los agentes. |
| **Gate** | Paso de la CI que exige que todos los jobs estén en verde. |
| **Shard** | Partición de una batería de pruebas para ejecutarla en paralelo. |
| **Lease** | «Préstamo» temporal de un trabajo de la cola a un worker (45 s renovables). |
| **Worker** | Proceso que saca trabajos de la cola y ejecuta el análisis. |
| **Cola durable** | Cola que sobrevive a reinicios; la nuestra está en PostgreSQL. |
| **Análisis pasivo / estático** | Analizar el código sin ejecutarlo. |
| **Tree-sitter** | Analizador sintáctico que usa el motor para leer JS/TS. |
| **Playwright** | Herramienta de pruebas en navegador real. |
| **Prisma** | ORM de la API para PostgreSQL. |
| **NestJS / React / Vite** | Framework del backend / librería de la interfaz / herramienta de build de la web. |
| **Cytoscape / ECharts** | Librerías del grafo de dependencias y de los gráficos. |
| **BLOCKER / MAJOR / MINOR** | Severidades del revisor: impide integrar / grave / menor. |
| **READY / CHANGES_REQUESTED** | Veredicto del revisor: listo / requiere cambios. |
| **AGENTS.md** | Archivo corto con el contexto del proyecto que leen todas las herramientas en cada sesión. |
| **CLAUDE.md** | Equivalente de AGENTS.md en Claude Code; el método lo genera importando AGENTS.md. |
| **Comandos `/sp-…`** | Los nueve comandos del método (en Codex, skills `$sp-…`). |
| **Instalador único** | `instalar.ps1` / `instalar.sh`: detecta OpenCode, Claude Code y Codex e instala el método en cada uno. |
| **GitHub Pages** | Alojamiento web gratuito de GitHub; ahí está la documentación del mod. |
| **TaskFlow** | Proyecto de prueba hecho desde cero con el mod para comprobar el método. |
