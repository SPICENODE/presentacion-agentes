# Guion · Desarrollo agéntico en SPICENODE

26 diapositivas · tres partes. **Controles:** `→` avanza · `←` retrocede · `F` pantalla completa · `M` sin animaciones.

## Parte 1 · Alejandro (1–7)

- 1: portada. 2: el problema. 3: la documentación es el contexto.
- 4–5: flujo y agentes en local. 6–7: contexto frente a pruebas y resultados.

## Parte 2 · Jose (8–16)

- 8: una fuente, tres herramientas. 9: cómo funciona. 10: ventajas e inversión.
- 11: comandos. 12: **SDD completo**; insistid en la revisión humana antes de desarrollar.
- 13–14: relevo y permisos. 15: comparación. 16: compatibilidad.

## Parte 3 · Ibai (17–26)

- 17: cómo se midió. 18: más calidad y menos vueltas. 19: arquitectura. 20: tablero React. 21: motor de SPICENODE.
- 22–23: tokens y todas las pasadas. 24: un modo para cada tarea. 25: instalación. 26: cierre.
- Menos iteraciones es el objetivo del diseño; decid que aún no está medido.
- Si preguntan: no usar método gastó menos tokens en las dos pruebas.
- Las medidas son de la versión anterior a la puerta SDD obligatoria.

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
