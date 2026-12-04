# Presentación · Desarrollo agéntico en SPICENODE

Presentación del Proyecto Intermodular (2026) sobre cómo construimos SPICENODE con un
método propio de desarrollo agéntico, y el mod
[agentes-spicenode](https://github.com/SPICENODE/agentes-spicenode) que lo empaqueta
para OpenCode, Claude Code y Codex.

▶ **Presentación online: https://spicenode.github.io/presentacion-agentes/** (pulsa `F`
para pantalla completa)

| Archivo      | Qué es                                                              |
| ------------ | ------------------------------------------------------------------- |
| `index.html` | La presentación (26 diapositivas, un solo archivo HTML)             |
| `guion.md`   | Guion por presentador, tiempos, preguntas probables y glosario      |

## Cómo presentarla

1. Abre `index.html` en Chrome, Edge o Firefox (doble clic basta).
2. Pulsa `F` para pantalla completa.

| Tecla                     | Acción                                           |
| ------------------------- | ------------------------------------------------ |
| `→` · espacio · `Enter`   | Siguiente diapositiva                            |
| `←`                       | Diapositiva anterior                             |
| `Inicio` · `Fin`          | Primera · última                                 |
| `F`                       | Pantalla completa                                |
| `M`                       | Quitar o volver a poner las animaciones          |

Puedes abrir una diapositiva concreta añadiendo `#N` a la dirección (por ejemplo,
`index.html#21`). La fuente Geist se carga de Google Fonts: con conexión se ve como
está diseñada, y sin ella usa la fuente del sistema.

## Reparto

| Parte | Presenta  | Diapositivas | Contenido |
| ----- | --------- | ------------ | --------- |
| 1     | Alejandro | 1–7          | Cómo trabajábamos con agentes en local |
| 2     | Jose      | 8–16         | agentes-spicenode y SDD completo |
| 3     | Ibai      | 17–26        | Calidad, mediciones e instalación |

Al cambiar de presentador aparece la cortinilla «Turno de…».

## Origen de los datos

Las cifras salen del repositorio de SPICENODE (`git log`, GitHub, `docs/AI_LOG.md`), del
registro local de la sesión de Codex de la issue #164 y, para el caso TaskFlow, del
repositorio de ese proyecto y del registro de sesiones de OpenCode. Lo que es una
estimación (tokens ≈ caracteres ÷ 4) se indica en la propia diapositiva.

Las mediciones de la parte 3 son pasadas de Codex (plan gratuito, `gpt-6-luna`) sobre la
historia SP-04 de TaskFlow (backend, 17 pruebas HTTP) y la SP-06 (frontend, build,
ESLint y el motor de SPICENODE). Dos historias pequeñas: no generalizan.

Equipo **SPICENODE** · Proyecto Intermodular 2026.
