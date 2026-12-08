# 0002 · CodeRabbit como revisión automática de cada PR

- Fecha: 2026-12-08
- Estado: aceptada
- Relacionada con: HAR-07, ADR 0001

## Contexto

El revisor independiente (ADR 0001) compara el trabajo con la spec en local, antes de abrir el PR, y lo ejecuta el mismo proveedor de modelos que implementa. Falta una revisión en el propio PR, visible en GitHub, hecha por una herramienta distinta y con analizadores propios (secretos, workflows, Dockerfile).

## Decisión

Se integra CodeRabbit en el repositorio. Revisa automáticamente cada PR, en castellano y con las reglas de `AGENTS.md` y la constitución como criterio (`.coderabbit.yaml`). Sus comentarios son consultivos: no es un check obligatorio de la protección de `main`, que sigue dependiendo del CI.

Reparto de papeles:

| Revisión | Cuándo | Qué mira |
| --- | --- | --- |
| Autor | spec y plan | Qué se construye y cómo |
| Revisor independiente | antes del PR | Código frente a acceptance criteria y constitución |
| CodeRabbit | en el PR | Errores, seguridad y estilo línea a línea, con otro modelo |
| CI | en el PR | Tests, lint, contrato y trazabilidad AC → test (bloqueante) |

## Alternativas consideradas

- Solo el revisor independiente: no deja rastro en el PR y comparte sesgos con el implementador.
- Hacer de CodeRabbit un check obligatorio: sus comentarios pueden ser falsos positivos y bloquearían la fusión sin una regla objetiva detrás.

## Consecuencias

- El agente lee los comentarios de CodeRabbit antes de pedir la fusión: corrige lo que proceda o responde por qué no.
- Hay solapamiento con el revisor independiente; tras la spec 001 se comparará qué detecta cada uno (`verification.md`) para decidir si se mantienen los dos.
- Depende de un servicio externo con plan gratuito para repositorios públicos; si cambian las condiciones, se reabre esta decisión.
