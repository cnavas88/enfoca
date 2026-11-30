---
name: tdd
description: Ciclo TDD obligatorio de Enfoca guiado por los escenarios de OpenSpec. Úsala SIEMPRE antes de crear o modificar código de producción (backend Go, frontend React, migraciones o queries SQL), incluidos refactors y correcciones de bugs.
---

# Ciclo TDD de Enfoca

Ningún código de producción se escribe sin un test en rojo que lo justifique, y ningún test existe sin un escenario de la spec. El hook `.claude/hooks/tdd-guard.sh` bloquea editar código de producción fuera de las fases `red`, `green` o `refactor` de **esta** sesión.

**Requisito previo:** si no existe `scripts/tdd.sh`, el harness aún no está montado. No escribas código del producto: la primera tarea es la 1.0 del core (Harness TDD), según el contrato de AGENTS.md §2. Las piezas del harness son herramientas, no código del producto, y no pasan por este ciclo.

## 0. Escenarios primero

1. Busca en `openspec/changes/*/specs/*/spec.md` (y `openspec/specs/`) los escenarios que cubren la petición. Anota sus IDs: `<capability> / <título exacto>`. El ticket de `docs/tickets/` de la tarea en curso lista sus escenarios, su diseño y sus dependencias, y la historia de `docs/historias/` da el contexto de usuario. Un escenario nuevo se añade también a su historia.
2. Si algún comportamiento que vas a implementar **no tiene escenario**:
   - Redáctalo en el `spec.md` del change que toca (dentro del requisito adecuado, con `WHEN`/`THEN` y números concretos).
   - `openspec validate --strict <change>`.
   - **Para y pide aprobación al usuario** con la propuesta. Sin aprobación no se escribe el test.
3. Para ver qué escenarios no tienen test aún: `make trace-coverage`.

## 1. Suite de partida: `make tdd-baseline`

- **Verde** → sigue.
- **Rojo** → **no desarrolles**. Abre el informe que indica la salida (`reports/tdd/<fecha>-baseline.md`), muestra al usuario un resumen (qué falla, a qué escenario corresponde, la ruta del informe) y pregúntale cómo seguir. Arreglar esos fallos es otro ciclo TDD.

## 2. Test en rojo: escribir el test y `make tdd-red`

- Un test (o varios) **por escenario**, en la capa más baja que lo pruebe (ver «Tests por capa» en AGENTS.md).
- Encima de cada test, una línea por escenario que cubre:
  ```go
  // Scenario: auth / Registro correcto
  func TestRegister_CreatesAccountAndSession(t *testing.T) { ... }
  ```
  ```js
  // Scenario: folders / Confirmación de borrado
  test('pide confirmación antes de borrar una carpeta con fotos', async () => { ... });
  ```
  Los subtests (`t.Run`) heredan el escenario del test padre. Los tests de tabla citan todos los escenarios que cubren.
- `make tdd-red` **debe fallar**. Lee el informe y comprueba que fallan **los tests nuevos** y **por la razón esperada** (falta el comportamiento; un error de compilación por una función que aún no existe también vale).
- Si `make tdd-red` sale en verde, el test no prueba nada: corrígelo. Si falla algo que ya existía, para y revísalo.

## 3. Código mínimo y `make tdd-green`

- Escribe el código mínimo que hace pasar el test respetando la arquitectura hexagonal y las reglas de seguridad de AGENTS.md.
- `make tdd-green`: **toda** la suite en verde y la trazabilidad correcta. Si no, lee el informe, corrige el código (no el test, salvo que el test esté mal y lo expliques) y repite.

## 4. Refactor

- Con la suite en verde puedes refactorizar; al terminar, `make tdd-green` otra vez.
- **Refactor puro** (sin comportamiento nuevo): `make tdd-baseline` → `make tdd-refactor` → refactor → `make tdd-green`. Si durante el refactor aparece comportamiento nuevo, vuelve al paso 0.

## 5. Cierre

- Marca la tarea en el `tasks.md` del change y actualiza su ticket de `docs/tickets/` (escenarios `[x]` y estado, en el ticket y en el índice).
- En la historia de `docs/historias/` que contiene cada escenario, márcalo `[x]` y actualiza el estado (`En curso` / `Hecha`) en su fichero y en el índice `docs/historias/README.md`.
- Resume al usuario: escenarios cubiertos, tests añadidos, resultado de `make tdd-green`.

## Reglas

- Nunca edites `.tdd/` ni borres informes para cambiar la fase; nunca desactives el hook.
- Nunca debilites un test para ponerlo en verde.
- Un escenario por comportamiento observable: no inventes escenarios para detalles internos; si un test unitario de una pieza interna es necesario, cita el escenario al que sirve.
- Los informes se guardan en `reports/tdd/` (ignorado por git) y se muestran al usuario cuando la suite de partida falla o cuando él lo pida.
