# Taller Sesión 18 (Unidad 3) — Búsqueda Binaria sobre Objetos y Rangos

**Institución:** ESPAM MFL • Carrera de Desarrollo de Software  
**Asignatura:** Estructuras de Datos y Algoritmos (`CDS-0202`)  
**Docente:** Ing. Luiggi Alexander Jalca Saltos  
**Fecha de Sesión:** Miércoles `09/12/2026`

---

## 1. Contenido del Repositorio

- `guia_ta_fronteras_rangos_eda_clase18.md`: **Guía de Trabajo Autónomo (TA)** con trazas de fronteras izquierda/derecha y análisis de Skill IA.
- `.agents/skills/revisar-busqueda-u3/SKILL.md`: **Ejemplo práctico de Skill para agentes de IA** conectada paso a paso con la Unidad 3.
- `src/Producto.java`: clase modelo ya implementada (`Comparable<Producto>` por `codigo`).
- `src/BuscadorProductos.java`: **`TODO 1`** (`buscarPorCodigo`) y **`TODO 2`** (`buscarConComparador`).
- `src/BuscadorRangos.java`: **`TODO 3`** (`primeraAparicion`) y **`TODO 4`** (`ultimaAparicion`), más `contarOcurrencias`.
- `src/Main.java`: programa principal listo para probar todo desde el inicio.

---

## 2. Compilar y Ejecutar en Consola (JDK 17)

```bash
javac -d out src/*.java
java -cp out Main
```

---

## 3. Detalle de los 4 `TODO` a Resolver

1. **`TODO 1` (`BuscadorProductos.buscarPorCodigo`):** crea un `Producto` clave con `codigoObjetivo` y aplica búsqueda binaria comparando con `compareTo`.
2. **`TODO 2` (`BuscadorProductos.buscarConComparador`):** aplica búsqueda binaria usando `comparador.compare(catalogo[medio], clave)`.
3. **`TODO 3` (`BuscadorRangos.primeraAparicion`):** busca la primera aparición (cuando coincide, guarda `resultado = medio` y mueve `fin = medio - 1`).
4. **`TODO 4` (`BuscadorRangos.ultimaAparicion`):** busca la última aparición (cuando coincide, guarda `resultado = medio` y mueve `inicio = medio + 1`).

### Salida esperada de referencia al completar todo

```text
Buscar codigo 104 (Comparable) -> indice=1 | Producto{codigo=104, nombre=Mochila, precio=$25.00}
Buscar codigo 999 (no existe) -> indice=-1
Buscar precio $25.00 (Comparator) -> indice=3 | Producto{codigo=104, nombre=Mochila, precio=$25.00}
Rango 20 -> primera=1, ultima=3, total=3
Rango 40 -> primera=5, ultima=6, total=2
Rango 25 -> primera=-1, ultima=-1, total=0
```

---

## 4. Flujo Obligatorio de Trabajo en GitHub Público

1. Haz **Fork** o crea tu **repositorio público propio** en GitHub a partir de este repositorio base.
2. Crea un **Issue** por cada `TODO` (`TODO 1`..`TODO 4`).
3. Crea una **rama** por cada Issue desde `main` (ejemplo: `git checkout -b feat/todo1-buscar-codigo`).
4. Resuelve el `TODO`, compila y ejecuta (`javac -d out src/*.java && java -cp out Main`), haz `commit` y `push`.
5. Abre un **Pull Request** hacia `main` y fusiónalo.
6. En Moodle entrega tu **informe PDF** (trazas resueltas de `guia_ta_fronteras_rangos_eda_clase18.md` y capturas de consola) junto con el **enlace público a tu repositorio en GitHub**.
