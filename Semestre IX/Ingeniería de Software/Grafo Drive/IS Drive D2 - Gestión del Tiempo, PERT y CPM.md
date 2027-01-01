---
title: "D2 — Gestión del Tiempo, PERT y CPM"
titulo: "D2 — Gestión del Tiempo, PERT y CPM"
tipo: nota-pdf
bloque: D
tags:
  - ingenieria-de-software
  - bloque-d
  - tiempo
  - pert
  - cpm
pdf_origen: "gestionTiempo.pdf"
paginas: 62
fecha: 2026-12-10
---

# D2 — Gestión del Tiempo, PERT y CPM

**Navegación:** Anterior: [[IS Drive D1 - Fundamentos de Gestión de Proyectos PMBOK]] · [[IS Drive 00 - MOC Grafo Drive]] · Siguiente: [[IS Drive D3 - Gestión de Costos, Puntos de Función y COCOMO]]
**Fuente:** `gestionTiempo.pdf` (62 págs., Tema 6: Gestión del Tiempo — UNET, ref. PMBOK 2004 Cap. 6, Piattini, Romero).

## Resumen en Puntos
- **1. Definición de Actividades:** Derivar la lista de actividades desde la WBS/EDT considerando *restricciones* (fechas impuestas, hitos clave) y *asunciones* (fuentes de riesgo).
- **2. Establecimiento de la Secuencia:**
  - Dependencias: *Obligatorias* (inherentes al trabajo), *Discrecionales* (buenas prácticas del equipo) y *Externas*.
  - Diagramas en red: **PDM** (nodos = actividades, arcos = dependencias; relaciones Fin-Comienzo, Comienzo-Comienzo, Fin-Fin, Comienzo-Fin), **ADM** (flechas = actividades, nodos = sucesos) y métodos condicionales (**CDM / GERT** con bucles y bifurcaciones).
- **3. Estimación de Recursos y Duración:**
  - Salidas de recursos: requisitos por actividad, Estructura de Desglose de Recursos (RBS) y calendarios; técnicas: juicio experto, análisis de alternativas y estimación ascendente.
  - Duración en software depende principalmente de volumen de trabajo, número/disponibilidad de ingenieros y productividad; técnicas: **Juicio de expertos (Técnica Delphi en 7 pasos)**, **Analogía**, **Paramétrica**, **3 valores** (optimista/más probable/pesimista), **Análisis de reserva** y **Simulación Monte Carlo**.
- **4. Desarrollo del Cronograma — PERT y CPM:** Recomendado para redes de $\ge 20$ actividades (herramientas software si $> 100$ sucesos).
  - **PERT:** Grafo ADM (con actividades ficticias si hay conflictos de precedencia), ordenación por niveles (algoritmo de **Demoucron**), tiempo ponderado $T_d = \frac{T_p + 4T_n + T_o}{6}$ y varianza $V = \frac{T_p - T_o}{6}$, tiempos *Early* ($TE_j = \max[TE_i + T_{ij}]$) y *Late* ($TL_i = \min[TL_j - T_{ij}]$), holguras (total, libre e independiente), **Camino Crítico** (holgura total $= 0$) y fechas relativas (FCE, FCL, FFE, FFL).
  - **CPM:** Construye matriz de caminos posibles y selecciona el camino crítico de mayor duración total.
- **5. Compresión y Nivelación del Cronograma:**
  - *De choque (Crashing):* reducir duración con el mínimo incremento lineal de coste (optimización por programación lineal / método simplex hasta llegar a tiempos mínimos $TM_{ij}$).
  - *De rastreo rápido (Fast Tracking):* paralelizar actividades secuenciales (p. ej. codificar antes de cerrar diseño), aumentando el riesgo.
  - *Nivelación heurística:* ajustar a disponibilidad real de recursos (p. ej. RCS).
- **6. Representación y Control:** Diagramas de Gantt e hitos; seguimiento mediante **Análisis de Variación** (comparar fechas línea base vs. reales en Gantt de seguimiento) dentro del control integrado de cambios.

## Conexiones
- **Relación con Costos, Riesgos y Control:** [[IS Drive D3 - Gestión de Costos, Puntos de Función y COCOMO]], [[IS Drive D4 - Gestión de Riesgos]] (camino crítico y fast tracking como fuentes de riesgo) y [[IS Drive D5 - Control y Seguimiento EVM]].
- **Puente cuantitativo:** [[IS Drive X2 - Métricas, Estimación y Control Cuantitativo]].
- **Planificación:** Base de las **Tareas 3.1 y 3.2** en [[IS Drive 01 - Planificación y Tareas Acotadas]].
- **Enlace con el vault:** [[IS 10 - Gestión de proyectos y estimación]] · [[Gerencia de Proyectos]]
