---
name: revisar-busqueda-u3
description: >-
  Revisa de forma sencilla una implementación de búsqueda binaria sobre números,
  objetos (Comparable/Comparator) y fronteras en Unidad 3. Usar cuando el
  estudiante pida validar su algoritmo de búsqueda en Java.
---

# Guía Paso a Paso: Revisar Búsqueda en Unidad 3

Cuando revises un código de búsqueda binaria de las Sesiones 17 y 18, sigue estos 4 pasos en orden:

1. **Verificar que la colección esté ordenada:** confirmar que el arreglo (de números o de objetos `Producto`) ya viene ordenado según el atributo que se va a buscar.
2. **Comprobar el criterio de comparación:**
   - Si buscas por orden natural (`codigo`), usar `compareTo(...)`.
   - Si buscas por otro campo (`precio` o `nombre`), usar `Comparator.compare(...)`.
3. **Revisar los límites del ciclo:** confirmar `while (inicio <= fin)` y punto medio `int medio = inicio + (fin - inicio) / 2;`.
4. **Probar casos clave y fronteras:** ejecutar un caso existente, un caso ausente (`-1`) y validar si el algoritmo continúa hacia izquierda/derecha cuando busca primera o última aparición en valores repetidos.
