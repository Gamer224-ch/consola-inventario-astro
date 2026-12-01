# Consola Inteligente de Inventario y Dependencias

Aplicación web desarrollada con **Astro** y **Tailwind CSS v4** para la consulta, análisis de stock, cálculo de costos acumulados y detección de anomalías en relaciones entre artículos, insumos, productos compuestos y kits.

## Requisitos previos

- Node.js 18+
- npm

## Instalación y ejecución

```bash
npm install
npm run dev
```

Para generar la compilación de producción:

```bash
npm run build
npm run preview
```

## Estructura del proyecto

- `src/data/inventario.json`: Fuente de datos JSON con 22 artículos (individuales, insumos, compuestos y kits) incluyendo casos borde (stock negativo, costos nulos, dependencias inexistentes y ciclos).
- `src/lib/inventoryEngine.ts`: Motor de análisis de inventario, normalización, detección de ciclos mediante DFS, cálculo recursivo de costos acumulados y grafo inverso de impacto.
- `src/pages/index.astro`: Consola administrativa con KPIs, alertas críticas, filtros combinables, ordenamiento, vista en tabla/tarjetas y modal de detalle.
- `BITACORA-IA.md`: Registro del proceso de diseño, prompts por etapa, validaciones y decisiones técnicas.
