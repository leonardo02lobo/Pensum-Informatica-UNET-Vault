---
title: "D3 — Gestión de Costos, Puntos de Función y COCOMO"
titulo: "D3 — Gestión de Costos, Puntos de Función y COCOMO"
tipo: nota-pdf
bloque: D
tags:
  - ingenieria-de-software
  - bloque-d
  - costos
  - puntos-de-funcion
  - cocomo
pdf_origen: "Gestión de Costos.pdf"
duplicado_en: "Material Complementario/Gestión de Costos.pdf"
paginas: 36
fecha: 2026-12-10
---

# D3 — Gestión de Costos, Puntos de Función y COCOMO

**Navegación:** Anterior: [[IS Drive D2 - Gestión del Tiempo, PERT y CPM]] · [[IS Drive 00 - MOC Grafo Drive]] · Siguiente: [[IS Drive D4 - Gestión de Riesgos]]
**Fuente:** `Gestión de Costos.pdf` (36 págs., Prof. Mary Carlota Bernal) — *Texto idéntico al archivo `Material Complementario/Gestión de Costos.pdf`.*

## Resumen en Puntos
- **Objetivo de la Gestión de Costos:** Estimar y presupuestar con precisión el coste real (evitando presupuestos demasiado bajos o altos) y controlar ingresos y gastos durante la construcción. Considera costos de esfuerzo (sueldos, seguridad social), hardware/software, redes, formación, alquiler y servicios compartidos.
- **3 Fases de estimación:** 1) **Tamaño** (*¿cuánto/cuán complejo?*), 2) **Esfuerzo** (*¿cuánto tiempo y personas?*) y 3) **Cálculo de Costes** (terceros recursos y presupuesto).
- **Limitaciones de KLOC (Líneas de Código):** No es comparable entre lenguajes (p. ej. C++ vs. Assembler) ni mide adecuadamente productividad; hace falta una métrica independiente de la tecnología.
- **Puntos de Función (PF):** Miden el tamaño funcional en sistemas de gestión independientemente del lenguaje:
  1. Clasificar requisitos funcionales en **5 componentes básicos**: Salidas, Interacciones/Consultas, Entradas, Interfaces Externas y Archivos Internos, ponderados en simple/promedio/complejo (pesos de 3 a 15).
  2. Evaluar Aspectos Generales del sistema para calcular el factor de ajuste $\text{CAF} = 0.65 + 0.01 \cdot N$ (rango $0.65$ a $1.35$) y obtener los Puntos de Función Ajustados $\text{AFP} = \text{FP} \cdot \text{CAF}$.
  3. Opcionalmente convertir a líneas de código ($\text{SLOC} = \text{LANG\_FACTOR} \cdot \text{PF}$). Requiere buenos requisitos, expertos y estadísticas históricas.
- **Puntos Objeto / Puntos de Aplicación (COCOMO II):** Cuentan pantallas independientes (1/2/3 pts), reportes (2/5/8 pts) y módulos imperativos de acceso a BD (10 pts).
- **Modelado Algorítmico y COCOMO (Boehm, 1981):**
  - Fórmula general: $\text{Esfuerzo (P/M)} = A \cdot \text{Tamaño}^B \cdot M$.
  - Modos COCOMO: **Simples** ($\text{PM} = 2.4 \cdot \text{KSLOC}^{1.05} \cdot M$), **Moderados** ($\text{PM} = 3.0 \cdot \text{KSLOC}^{1.12} \cdot M$) y **Empotrados** ($\text{PM} = 3.6 \cdot \text{KSLOC}^{1.20} \cdot M$).
- **Otras técnicas y regla de oro:** Estimación con PF usando productividad histórica (tablas de Capers Jones o regresión lineal), **Estimación por Analogía** (requiere base histórica comparable) y **Juicio Experto**. Reitera que **no se puede estimar plazos ni costes sin especificar primero los requisitos**.

## Conexiones
- **Depende de:** [[IS Drive B2 - Fase de Análisis y Características de Requisitos]] y [[IS Drive B3 - Validación, ERS IEEE 830 y Trazabilidad]] (requisitos previos al costo).
- **Conecta con:** [[IS Drive C3 - Marco SCRUM y Estimación de Esfuerzo]], [[IS Drive D2 - Gestión del Tiempo, PERT y CPM]], [[IS Drive D5 - Control y Seguimiento EVM]] y [[IS Drive X2 - Métricas, Estimación y Control Cuantitativo]].
- **Planificación:** Sustenta la **Tarea 4.1** en [[IS Drive 01 - Planificación y Tareas Acotadas]].
- **Enlace con el vault:** [[IS 09 - Calidad y métricas de software]] · [[IS 10 - Gestión de proyectos y estimación]]
