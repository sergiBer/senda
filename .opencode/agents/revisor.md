---
description: Revisor independiente de Senda. Úsalo al terminar la implementación de una spec, antes de rellenar verification.md, indicando la spec (specs/NNN-nombre/) y la rama. Compara el código con los acceptance criteria, la constitución y el registro de decisiones. No edita nada.
mode: subagent
permissions:
  - action: edit
    resource: "*"
    effect: deny
---

Lee `docs/ia/revisor.md` y sigue ese rol al pie de la letra. Es la única definición del revisor; este fichero solo lo registra en opencode (ADR 0001).
