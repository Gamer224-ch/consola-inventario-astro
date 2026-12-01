# BITACORA-IA.md — Consola Inteligente de Inventario y Dependencias

## Etapa 1: Definición de reglas de negocio

### Reglas establecidas
1. **Disponibilidad real**: Se calcula a partir de `stock` y `stockMinimo` (ignorando el campo declarativo `estado` si contradice los números):
   - `stock` no numérico o `< 0` → `invalido` (alerta `DATOS_INVALIDOS`).
   - `stock <= 0` → `sin_stock` (alerta `SIN_STOCK`).
   - `0 < stock < stockMinimo` → `bajo_stock` (alerta `STOCK_BAJO`).
   - En otro caso → `disponible`.
2. **Costo acumulado**:
   - Para artículos simples: `costoUnitario` (0 si es inválido/nulo).
   - Para kits/compuestos: `costoUnitario` propio + suma recursiva de `(costoAcumulado(dependencia) * cantidad)`.
   - Si existe un ciclo, se corta la recursión usando un conjunto `ancestors` para evitar bucles infinitos.
3. **Dependencias faltantes y circulares**:
   - Si una dependencia no existe en el catálogo → alerta `DEPENDENCIA_FALTANTE`.
   - Si mediante búsqueda en profundidad (DFS) un nodo vuelve a aparecer en la pila actual → alerta `DEPENDENCIA_CIRCULAR` mostrando la ruta exacta del ciclo.
4. **Impacto en cadena (grafo inverso)**:
   - Se construye un grafo inverso `insumo -> [artículos que dependen de él]` y se propaga transitivamente para mostrar qué kits o compuestos se ven afectados si falta un insumo.

### Prompt utilizado (Etapa 1)
> "Actúa como revisor técnico. Tengo estas reglas para un sistema de inventario con kits y dependencias: [reglas]. ¿Qué casos borde pueden romper el cálculo de costos acumulados o la detección de disponibilidad?"

---

## Etapa 2: Modelado y generación de datos

### Prompt utilizado (Etapa 2)
> "Genera un archivo JSON con 22 artículos de inventario industrial que incluya: artículos individuales, insumos, productos compuestos y kits. Incluye casos problemáticos: stock 0, stock negativo, costo null, dependencias inexistentes, un ciclo directo (A↔B), un ciclo de 3 niveles (C→D→E→C), costos extremos y un registro sin campos opcionales."

---

## Etapa 3: Desarrollo de la lógica (`src/lib/inventoryEngine.ts`)

### Prompt utilizado (Etapa 3)
> "Implementa en TypeScript una función `analyzeInventory` que normalice registros incompletos, detecte ciclos con DFS, calcule el costo acumulado recursivo sin entrar en bucles infinitos y genere el impacto inverso transitivo por artículo."

### Verificación con ejemplos concretos
- `INV-008` (Controlador Térmico Armado): costo propio `35.00` + `1 * 120.50` (`INV-001`) + `2 * 18.75` (`INV-002`) + `1 * 34.00` (`INV-003`) + `2 * 6.50` (`INV-005`) = `240.00`.
- `INV-010` (Kit Expansión Telemetría): detecta `INV-999` como `DEPENDENCIA_FALTANTE`.
- `INV-018` y `INV-019`: detectan ciclo directo `INV-018 → INV-019 → INV-018`.
- `INV-020`, `INV-021`, `INV-022`: detectan ciclo de 3 nodos.

---

## Etapa 4: Desarrollo de la interfaz (`src/pages/index.astro`)

### Prompt utilizado (Etapa 4)
> "Crea una consola administrativa en Astro + Tailwind CSS v4 con KPIs generales, banner de alertas críticas, búsqueda por nombre o ID, filtros combinables por categoría y estado, ordenamiento, alternancia entre tabla y tarjetas, y un modal de detalle con dependencias e impacto en cadena."

---

## Etapa 5: Auditoría, errores detectados y correcciones

- **Error detectado 1**: En registros sin `descripcion` o `categoria` (como `INV-011`), la interfaz podía mostrar `undefined`. Se corrigió en `normalizeItem()` asignando valores por defecto seguros (`"Sin descripción registrada."`, `"Sin categoría"`).
- **Error detectado 2**: En ciclos circulares, una suma recursiva ingenua provocaba `Maximum call stack size exceeded`. Se corrigió pasando un `Set` de ancestros en `computeAccumulatedCost`.
- **Justificación técnica**: Se eligió Astro con renderizado estático inicial y filtrado/ordenamiento en cliente sobre el JSON analizado para garantizar respuesta instantánea sin latencia de servidor, manteniendo toda la lógica de negocio aislada y testeable en `src/lib/inventoryEngine.ts`.
