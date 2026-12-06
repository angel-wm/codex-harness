# Codex Harness

[English](README.md) | Español

[![Pruebas del harness en master](https://github.com/angel-wm/codex-harness/actions/workflows/tests.yml/badge.svg?branch=master&event=push)](https://github.com/angel-wm/codex-harness/actions/workflows/tests.yml?query=branch%3Amaster+event%3Apush) [![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](#requisitos-previos)

Harness reutilizable de desarrollo guiado por especificaciones (SDD) para desarrolladores que usan Codex en repositorios Git. Organiza las especificaciones, la aprobación humana, la implementación, la verificación y la revisión independiente en un flujo que se puede reanudar. Las aplicaciones de destino pueden usar cualquier lenguaje; el harness requiere Python 3.11 o posterior y Git.

Comienza por la [instalación](#instalación-en-un-repositorio-de-destino) y después consulta el [flujo SDD de dos turnos](#flujo-sdd-de-dos-turnos). Para instalaciones existentes, consulta [mantenimiento y recuperación](#mantenimiento-y-recuperación). Los detalles internos están en el [diseño aprobado](docs/codex-native-sdd-harness-adaptation.md#template-and-control-plane-design).

## Variantes mantenidas

[![Instantánea modular v2-modular](https://img.shields.io/badge/Instant%C3%A1nea%20modular-v2--modular-6e40c9)](https://github.com/angel-wm/codex-harness/releases/tag/v2-modular)

Esta rama, `master`, es la línea modular: `harnessctl.py` conserva una interfaz estable y la lógica del plano de control se distribuye en `harness_core/`. La rama `legacy/monolithic` conserva la línea monolítica original, con la lógica principal concentrada en `harnessctl.py`.

`v1-monolithic` es la instantánea inicial fija de la variante monolítica y `v2-modular` la instantánea inicial fija de la variante modular revisada. Las ramas pueden evolucionar independientemente mientras estas etiquetas permanecen inmutables. La existencia de `v2-modular` no vuelve obsoleta la variante monolítica ni convierte la modular en la opción obligatoria o recomendada: ambas se mantienen para desarrollarlas y evaluarlas por separado.

La [variante experimental](https://github.com/angel-wm/codex-harness/blob/experimental/docs/experimental.md) deriva de `master` modular y adapta los principios de comunicación de I Have ADHD para el coordinador. Conserva los controles SDD; las dos líneas estables siguen disponibles.

Después de clonar el repositorio, selecciona una línea mantenida o una instantánea fija:

```bash
git switch master
git switch legacy/monolithic
git switch experimental
git switch --detach v1-monolithic  # o v2-modular
```

Objetivos:

- Usar Codex mediante la autenticación de ChatGPT, sin requerir la API de OpenAI.
- Mantener el estado persistente del proyecto.
- Facilitar el desarrollo guiado por especificaciones.
- Separar las responsabilidades de implementación y revisión.
- Proporcionar controles de validación y flujos reanudables.
- Ser reutilizable con distintos lenguajes y repositorios.

La referencia arquitectónica inicial es `BettaTech/harness-sdd`. Este repositorio es una implementación independiente orientada a Codex y no está ligada a una aplicación concreta. La copia local del repositorio de referencia nunca forma parte de la plantilla distribuible.

## Qué ofrece la plantilla

Al copiar `template/` en un repositorio Git de destino se añaden cuatro capas que cooperan:

1. `AGENTS.md` define la política persistente del repositorio y dirige las solicitudes de implementación a la skill local `sdd-workflow`.
2. `.agents/skills/sdd-workflow/SKILL.md` coordina la máquina de estados con controles humanos.
3. `.codex/agents/` define un autor de especificaciones, un implementador secuencial y un revisor independiente de solo lectura. No fija ningún modelo ni nivel de razonamiento.
4. `harness/scripts/harnessctl.py` es el plano de control autoritativo basado en la biblioteca estándar. Los hooks agilizan la retroalimentación, pero no pueden eludir sus controles de transición.

Los datos persistentes del proyecto se guardan bajo `harness/` para reducir colisiones con archivos de una aplicación existente:

```text
harness/
├── config.json               # configuración estructurada y política Git
├── features.json             # cola determinista de funcionalidades y estado
├── checkpoints.md            # lista de comprobación para revisión objetiva
├── docs/                     # arquitectura, convenciones, SDD y verificación
├── specs/<feature>/          # requirements.md, design.md, tasks.md
├── progress/                 # estado, historial, informes, revisiones y evidencias
└── scripts/
    ├── harnessctl.py         # CLI e interfaz de importación estables
    ├── codex_hook.py         # adaptador de hooks
    └── harness_core/         # componentes del plano de control sin dependencias
```

## Requisitos previos

- Un repositorio Git con al menos un commit.
- Python 3.11 o posterior para el plano de control del harness.
- Codex de escritorio o Codex CLI, con sesión iniciada en ChatGPT.
- Un comando de verificación del proyecto o aplicación. La aplicación puede usar cualquier lenguaje o sistema de compilación.

El harness no instala el SDK de OpenAI, lee una clave API, fija un proveedor ni llama a la Responses API. La sesión activa de Codex controla la elección del modelo y el razonamiento.

## Instalación en un repositorio de destino

Ejecuta el comando de copia desde la copia local de la variante elegida hacia un repositorio Git existente. Revisa primero los posibles conflictos en `AGENTS.md`, `.agents/`, `.codex/` y `harness/`: estos comandos sobrescriben archivos coincidentes. Si ya existen, combina individualmente las entradas necesarias, conservando la política y el estado del destino. Incluye los directorios ocultos `.agents` y `.codex`.

Windows PowerShell:

```powershell
$target = 'C:\path\to\target-repository'
Get-ChildItem -Force -LiteralPath '.\template' |
    Copy-Item -Destination $target -Recurse -Force
Set-Location -LiteralPath $target
```

POSIX:

```bash
cp -a template/. /path/to/target-repository/
cd /path/to/target-repository
```

Después:

1. Sustituye `REPLACE_ME` por el mismo nombre de proyecto en `harness/config.json` y `harness/features.json`.
2. Personaliza la [arquitectura](template/harness/docs/architecture.md), las [convenciones](template/harness/docs/conventions.md) y los [puntos de revisión](template/harness/checkpoints.md) para el proyecto de destino.
3. Configura al menos un paso en `commands.verify`. Bootstrap puede quedar vacío.
4. Sustituye o elimina la funcionalidad de ejemplo.
5. Haz commit del harness instalado y personalizado.
6. Abre el repositorio en Codex y marca explícitamente el proyecto como confiable.
7. Usa `/hooks` para inspeccionar los comandos exactos de los hooks antes de confiar en ellos. Si cambian sus definiciones, revísalas y vuelve a confiar en ellas.

Las instrucciones del proyecto, los agentes, la configuración y los hooks son funciones locales de Codex. Codex puede omitirlos en un proyecto no confiable, por lo que la confianza forma parte de la configuración inicial.

## Configuración de comandos

Configura pasos ordenados en `harness/config.json` con la [política de verificación y el ejemplo de comandos](template/harness/docs/verification.md). Las listas de argumentos específicas de cada plataforma tienen prioridad sobre `argv`; los pasos se ejecutan secuencialmente sin shell y se detienen si fallan o agotan el tiempo. Bootstrap es opcional. Ante un fallo se muestra toda la salida del comando; solo `run verify` guarda metadatos y huellas de verificación. Mantén los secretos fuera de la configuración y los argumentos versionados.

Ejecuta las comprobaciones iniciales en Windows:

```powershell
py -3 harness/scripts/harnessctl.py doctor
py -3 harness/scripts/harnessctl.py status --json
```

En POSIX:

```bash
python3 harness/scripts/harnessctl.py doctor
python3 harness/scripts/harnessctl.py status --json
```

`doctor` falla intencionalmente hasta que se sustituyan los marcadores y se configure un comando de verificación. `validate` realiza comprobaciones estructurales rápidas sin ejecutar las pruebas de la aplicación.

## Añadir una funcionalidad

Añade un ID positivo y único y un nombre estable en snake_case a `harness/features.json`:

```json
{
  "id": 2,
  "name": "export_report",
  "title": "Export a report",
  "description": "Export the current data as a report.",
  "acceptance": [
    "The requested output is written to the selected path."
  ],
  "sdd": true,
  "status": "pending",
  "approval": null,
  "block": null,
  "review_cycles": 0
}
```

Los ID hacen determinista la selección de la siguiente funcionalidad. Como máximo una puede estar `in_progress`; los comandos normales nunca reabren una funcionalidad `done`.

## Flujo SDD de dos turnos

Invoca la skill explícitamente con `$sdd-workflow`, o pide a Codex que implemente la siguiente funcionalidad pendiente. Las preguntas y la inspección de solo lectura no activan el flujo multiagente.

### Primer turno: especificación

El coordinador ejecuta `doctor`, selecciona la funcionalidad accionable con el ID más bajo y crea exactamente un agente autor de especificaciones. El autor crea:

```text
harness/specs/<feature>/requirements.md
harness/specs/<feature>/design.md
harness/specs/<feature>/tasks.md
```

Consulta los [formatos de especificación y reglas de trazabilidad](template/harness/docs/sdd.md) para los requisitos EARS estrictos en inglés, su correspondencia con los criterios de aceptación y las tareas ordenadas.

Después de `spec-ready`, el flujo se detiene. Revisa los tres archivos y el cambio de estado de la funcionalidad. Haz commit de los artefactos revisados de la primera fase para que la aprobación comience desde una base Git limpia y estable.

### Segundo turno: aprobación explícita e implementación

Envía un mensaje de aprobación explícita que nombre la funcionalidad actual. El silencio, una sesión anterior o una solicitud general de continuar no constituyen aprobación. El coordinador entonces:

1. Vuelve a validar la especificación y el árbol de trabajo limpio.
2. Registra el resumen normalizado de la especificación y la base `HEAD` actual.
3. Crea un implementador secuencial.
4. Ejecuta la verificación completa configurada.
5. Crea el revisor independiente de solo lectura.
6. Registra su veredicto estructurado para la huella de la implementación actual.
7. Devuelve al implementador las solicitudes de cambio concretas, si las hay, y repite hasta `max_review_cycles`.
8. Solo completa el trabajo cuando coinciden la aprobación vigente, las tareas marcadas, la trazabilidad explícita de requisitos, la verificación actual exitosa y una revisión actual `APPROVED`.

El [contrato del revisor](template/.codex/agents/sdd-reviewer.toml) define los campos JSON requeridos. Las [reglas de revisión del plano de control](docs/codex-native-sdd-harness-adaptation.md#control-plane-cli) explican la cobertura exacta de los puntos de control y la nueva validación de la revisión guardada al completar.

Marcar casillas de tareas no invalida la aprobación. Cambiar el texto de los requisitos, el diseño o las tareas sí la invalida. Una funcionalidad bloqueada conserva su estado anterior, marca de tiempo y motivo; `resume` requiere una indicación humana explícita.

## Referencia de comandos

```text
doctor
status [--json]
validate
run bootstrap
run verify
spec-ready FEATURE
approve FEATURE
record-review FEATURE --input REVIEW_JSON
complete FEATURE
block FEATURE --reason TEXT
resume FEATURE
```

Ejecuta `--help` en cada comando para consultar su sintaxis. Los comandos que cambian el estado vuelven a comprobar sus controles de forma independiente; los hooks nunca son el único mecanismo que los aplica.

## Garantías de Git

`git.auto_commit_on_done` es `false` de forma predeterminada. Con ese valor, el harness nunca prepara archivos ni crea commits.

Cuando se habilita explícitamente, la finalización obtiene las rutas exactas modificadas desde la base de aprobación registrada, prepara cada ruta por separado y crea un commit con la plantilla de mensaje configurada. Nunca prepara todo el repositorio. Un fallo del commit no es destructivo: no ejecuta reset ni checkout, y no descarta cambios.

En todos los modos, el harness nunca hace push ni publica, crea o cambia ramas, abre pull requests, añade remotos o modifica un remoto existente.

## Hooks

Ambos hooks localizan `harness/scripts/codex_hook.py` desde la raíz de Git, por lo que funcionan desde la raíz o subdirectorios, incluso en rutas con espacios. La configuración proporciona comandos de ejecución independientes para Windows y POSIX.

El hook confiable `PostToolUse` ejecuta comprobaciones rápidas de `validate` después de escrituras. El hook confiable `Stop` siempre realiza una validación estructural. Solo omite la verificación completa inicial cuando la aprobación está vigente, no ha cambiado contenido de implementación desde la base de aprobación y aún no existe evidencia de verificación. En los demás casos, una implementación activa requiere verificación salvo que ya exista un resultado exitoso que coincida con su funcionalidad y huella; nunca se ignora la evidencia de un fallo. Un fallo solicita una continuación; `stop_hook_active` evita un bucle infinito. `complete` sigue exigiendo de forma independiente la aprobación vigente, las tareas marcadas, la trazabilidad, una verificación actual exitosa y una revisión actual aprobada.

Si los hooks están deshabilitados o no son confiables, el trabajo inválido sigue sin poder superar los comandos autoritativos `approve`, `record-review` y `complete`.

## Desarrollo y verificación de este repositorio

Los scripts canónicos solo están bajo `template/`; las pruebas importan o ejecutan esa copia directamente. En Windows:

```powershell
py -3 -m unittest discover -s tests -v
```

En POSIX:

```bash
python3 -m unittest discover -s tests -v
```

La suite usa la biblioteca estándar de Python y repositorios Git desechables. Cubre configuración, ejecución segura de comandos, esquemas, análisis EARS estricto, transiciones, normalización de aprobaciones, bases Git, vigencia de verificación y revisión, finalización, commits opcionales de rutas exactas, contratos de hooks, análisis de configuración de Codex y un flujo completo de aceptación de integración.

La suite se ha ejecutado directamente en Windows y Ubuntu bajo WSL. La matriz CI versionada la repite en ejecutores nativos `windows-latest` y `ubuntu-latest` con Python 3.11 y 3.13. Cuando hay un Codex CLI instalado, una prueba adicional copia la configuración de la plantilla a un directorio de Codex aislado, la analiza con `--strict-config` y usa un control negativo con un campo desconocido para demostrar que el análisis estricto está activo sin iniciar un turno del modelo.

## Mantenimiento y recuperación

La [política de desarrollo](AGENTS.md) de la raíz rige este repositorio fuente. La [política instalada](template/AGENTS.md) y la [skill del flujo](template/.agents/skills/sdd-workflow/SKILL.md) rigen los proyectos de destino; sus reglas específicas van en `harness/docs/`, mientras que `harness/specs/` y `harness/progress/` guardan el alcance aprobado y la evidencia de ejecución. El `--help` de la CLI describe los argumentos aceptados. Mantén los formatos detallados y las políticas sujetas a cambio en esas fuentes.

Las instalaciones existentes no se actualizan automáticamente. Compara `template/` de la rama elegida con los archivos instalados, combina los cambios conservando la configuración, políticas, especificaciones y progreso del destino, y ejecuta `doctor` y la verificación configurada del destino. Revisa los hooks modificados y vuelve a confiar en ellos. Para contribuir al harness, edita la copia canónica en `template/` y ejecuta la suite anterior.

- Si `doctor` informa de marcadores, comandos de verificación o ejecutables faltantes, termina la configuración y comprueba el ejecutable de la plataforma en `PATH`. Vuelve a ejecutar `doctor`; una instalación correcta devuelve `"ok": true` y código de salida 0.
- Si `approve` rechaza un árbol de trabajo con cambios, inspecciona `git status`, conserva el trabajo ajeno y haz commit de la especificación y el estado revisados antes de volver a intentar la aprobación explícita. Si cambió la especificación, obtén primero aprobación del alcance actualizado.
- Si la finalización rechaza una verificación o revisión desactualizada, inspecciona `status --json`, vuelve a ejecutar `run verify`, y obtén y registra una revisión independiente para la huella actual. Reintenta `complete` solo cuando se cumplan todos los controles indicados; no edites la evidencia guardada para eludir un rechazo.

## Diseño y documentación

El diseño de implementación aprobado está en [`docs/codex-native-sdd-harness-adaptation.md`](docs/codex-native-sdd-harness-adaptation.md). La configuración de Codex sigue la documentación oficial de [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [subagentes](https://learn.chatgpt.com/docs/agent-configuration/subagents), [skills](https://learn.chatgpt.com/docs/build-skills) y [hooks](https://learn.chatgpt.com/docs/hooks).
