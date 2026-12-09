# Guía de Trabajo Autónomo (TA — 1.0h) — Sesión 18 (Unidad 3)

**Asignatura:** Estructuras de Datos y Algoritmos (`CDS-0202`)  
**Docente:** Ing. Luiggi Alexander Jalca Saltos  
**Fecha de Sesión:** Miércoles `09/12/2026`  
**Tema:** Búsqueda de fronteras en arreglos ordenados y diseño básico de una Skill

---

## Reglas rápidas de fronteras izquierda y derecha

Dado un arreglo ordenado **con valores repetidos**, queremos saber desde qué índice empieza un valor y en qué índice termina:
- **Frontera izquierda (`primeraAparicion`):** cuando encuentras `datos[medio] == objetivo`, guardas `resultado = medio` y **sigues buscando a la izquierda** (`fin = medio - 1`) por si aparece antes.
- **Frontera derecha (`ultimaAparicion`):** cuando encuentras `datos[medio] == objetivo`, guardas `resultado = medio` y **sigues buscando a la derecha** (`inicio = medio + 1`) por si aparece después.
- **Total de repeticiones:** `ultima - primera + 1` (si existe), o `0` si no se encontró.

---

## Ejercicio 1 — Trazar `primeraAparicion` (Frontera Izquierda)

Arreglo de precios repetidos (`8` elementos):

| Índice | `0` | `1` | `2` | `3` | `4` | `5` | `6` | `7` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Valor (`datos`)** | `10` | `20` | `20` | `20` | `35` | `40` | `40` | `50` |

**Objetivo:** `20`

| Paso | `inicio` | `fin` | `medio` | `datos[medio]` | `resultado` | Actualización (`inicio` / `fin`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | `0` | `7` | `3` | `20` | `3` | Igual -> guarda `3` y mueve `fin = 2` |
| 2 | | | | | | |
| 3 | | | | | | |

- **Primera aparición encontrada:** `________`

---

## Ejercicio 2 — Trazar `ultimaAparicion` (Frontera Derecha) y Conteo

Con el **mismo arreglo** `[10, 20, 20, 20, 35, 40, 40, 50]` y objetivo **`20`**:

| Paso | `inicio` | `fin` | `medio` | `datos[medio]` | `resultado` | Actualización (`inicio` / `fin`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | `0` | `7` | `3` | `20` | `3` | Igual -> guarda `3` y mueve `inicio = 4` |
| 2 | | | | | | |
| 3 | | | | | | |

- **Última aparición encontrada:** `________` | **Cantidad total (`der - izq + 1`):** `________`

---

## Ejercicio 3 — Traza de Fronteras con `40` y con `25` (ausente)

1. Para el valor **`40`** en `[10, 20, 20, 20, 35, 40, 40, 50]`:
   - `primeraAparicion` = `________`, `ultimaAparicion` = `________`, total = `________`.
2. Para el valor **`25`** (no existe):
   - ¿Por qué `contarOcurrencias` retorna `0` sin restar `-1 - (-1) + 1`?

---

## Ejercicio 4 — Preguntas Cortas (`Comparable`/`Comparator` y Skill IA)

1. En un catálogo de `Producto` (código, nombre, precio), ¿cuándo conviene usar `Comparable` y cuándo `Comparator`?
2. Revisa el archivo `.agents/skills/revisar-busqueda-u3/SKILL.md` incluido en el proyecto base: ¿para qué le sirve esa *Skill* a un agente de IA cuando revisa código de la Unidad 3? Escribe un 5.º paso sencillo que agregarías a esa Skill.
