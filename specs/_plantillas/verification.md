# NNN · Verificación

> Se rellena al terminar la implementación, antes de pedir la fusión del PR.
> PR: <enlace> · Fecha: AAAA-MM-DD

## Cobertura de acceptance criteria

| AC | Test que lo cubre | Resultado |
| --- | --- | --- |
| AC-01 | `backend/…/test_….py::test_…` | ✅ pasa |
| AC-02 | `frontend/…/….test.tsx` | ✅ pasa |

`python scripts/check_ac.py` → <salida>

## Revisión independiente

Subagente `revisor` (`docs/ia/revisor.md`, ADR 0001). Una fila por ronda.

| Ronda | Veredicto | Bloqueantes | Qué se corrigió |
| --- | --- | --- | --- |
| 1 | NO APTO | <resumen> | <cambio> |
| 2 | APTO | — | — |

Hallazgos que el CI no habría detectado: <lista, o "ninguno">.

## CodeRabbit

Comentarios en el PR (ADR 0002): <cuántos, cuáles se corrigieron, cuáles se descartaron y por qué>. Coincidencias con el revisor independiente: <lista, o "ninguna">.

## Comandos ejecutados

| Comando | Resultado |
| --- | --- |
| `docker compose exec backend pytest` | <N passed> |
| `docker compose exec backend ruff check .` | <limpio> |
| `pre-commit run --all-files` | <limpio> |
| CI del PR | <enlace al run, en verde> |

## Comprobación manual

<Qué se ha probado a mano (pantalla, flujo) y con qué resultado. "No aplica" si no hay interfaz.>

## Desviaciones

<Qué cambió respecto a spec o plan, y por qué. "Ninguna" si no hay.>
