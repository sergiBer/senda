# NNN · Tareas

> Plan: `./plan.md` (aprobado el AAAA-MM-DD)

Tareas pequeñas (una sesión de agente como máximo), en orden. Cada una cita los criterios que cubre y no se cierra sin su test en verde y las puertas de calidad pasando.

- [ ] T01 · <descripción> — covers AC-01
- [ ] T02 · <descripción> — covers AC-02
- [ ] T03 · Revisión independiente: subagente `revisor` en APTO, o decisión del autor anotada en `verification.md` si tras dos rondas sigue en NO APTO (ADR 0001)
- [ ] T04 · Verificación final: rellenar `verification.md`, todos los AC con test en verde, `pre-commit run --all-files` limpio, estado de la spec a "hecha" en `spec.md` (o `spec-ligera.md`, según el formato) y en `specs/README.md`
