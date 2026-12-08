# 0001 · Un revisor independiente en lugar de un equipo de agentes

- Fecha: 2026-12-08
- Estado: aceptada
- Relacionada con: HAR-02, HAR-03, HAR-05, HAR-07

## Contexto

El flujo SDD tiene dos revisiones humanas (spec y plan) y las puertas de calidad automáticas, pero entre ellas el mismo agente que escribe el código decide si cumple los acceptance criteria. El CI comprueba que cada AC tiene un test etiquetado, no que ese test compruebe lo que dice el criterio.

Se valoró pasar a un equipo de agentes especializados con orquestador (spec-writer, implementer, tester, reviewer), como hacen frameworks del estilo BMAD. La práctica dominante en 2026 es otra: un solo agente por defecto y subagentes puntuales cuando aporta un contexto limpio, con el revisor independiente como el rol que más se recomienda. Los equipos rinden en tareas paralelas e independientes; en trabajo secuencial añaden traspasos, pérdidas de contexto y bastantes más tokens.

## Decisión

Se añade un único rol, el **revisor**, que se ejecuta como subagente al terminar la implementación de cada spec completa, antes de `verification.md`. En las specs ligeras no se usa salvo que el autor lo pida. Lee la spec, la constitución y el diff, y devuelve un veredicto APTO / NO APTO con hallazgos. No edita nada. El resto del flujo lo sigue llevando un solo agente.

El rol se define una vez en `docs/ia/revisor.md`. `.claude/agents/revisor.md` y `.opencode/agents/revisor.md` solo lo registran en cada herramienta; en Codex se invoca con una sesión nueva.

## Alternativas consideradas

- Seguir sin revisor: el implementador da por bueno su propio trabajo antes del CI, y los tests débiles pasan.
- Equipo completo con orquestador: el spec-writer duplica la revisión humana de la spec; un tester duplica el CI; el orquestador encarece cada tarea y es un punto de fallo en los traspasos. No compensa en un proyecto de una persona que avanza spec a spec.
- Agentes en paralelo (agent teams): experimentales y pensados para tareas independientes.

## Consecuencias

- Una revisión con contexto limpio por spec, a coste de una sesión de subagente.
- El resultado queda en `verification.md` (sección "Revisión independiente"): sirve de evidencia para el TFM y para decidir, tras la spec 001, si el revisor aporta lo bastante como para mantenerlo.
- Si en dos rondas sigue habiendo bloqueantes, decide el autor.
- Si más adelante aparece trabajo paralelo de verdad, se reabre esta decisión.

Fuentes: [The Code Agent Orchestra (Addy Osmani)](https://addyosmani.com/blog/code-agent-orchestra/), [Single vs multi-agent AI (Augment)](https://augmentcode.com/guides/single-agent-vs-multi-agent-ai), [How and when to use subagents in Claude Code](https://claude.com/blog/how-and-when-to-use-subagents-in-claude-code), [Agent teams (Claude Code)](https://code.claude.com/docs/en/agent-teams), [Agents (opencode)](https://opencode.ai/docs/agents/).
