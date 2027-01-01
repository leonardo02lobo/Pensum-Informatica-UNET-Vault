---
title: "X2 — Métricas, Estimación y Control Cuantitativo"
titulo: "X2 — Métricas, Estimación y Control Cuantitativo"
tipo: puente-conceptual
tags:
  - ingenieria-de-software
  - metricas
  - estimacion
  - pert
  - cpm
fecha: 2026-12-10
---

# X2 — Métricas, Estimación y Control Cuantitativo

**Navegación:** [[IS Drive 00 - MOC Grafo Drive]] · [[IS Drive 01 - Planificación y Tareas Acotadas]] · [[IS Drive X1 - Estándares y Marcos de Referencia]]

Nota puente que reúne todas las técnicas cuantitativas, fórmulas y métricas distribuidas entre los bloques B, C y D.

## Mapa de Técnicas por Propósito

| Propósito | Técnica / Métrica | Fórmula o Mecánica Clave | Nota Fuente |
|---|---|---|---|
| **Validar RNF** | Métricas de validación | Escalas numéricas para usabilidad, performance, seguridad, mantenibilidad | [[IS Drive B3 - Validación, ERS IEEE 830 y Trazabilidad]] |
| **Estimar en Ágil** | Story Points + Planning Poker | Escala relativa (Fibonacci: 1, 2, 3, 5, 8, 13…) + complejidad inherente/accidental | [[IS Drive C1 - Historias de Usuario y Mapas de Producto]], [[IS Drive C3 - Marco SCRUM y Estimación de Esfuerzo]] |
| **Priorizar Backlog** | Ratio Valor/Coste + Riesgo | Ordenar por $\text{Valor}/\text{Coste}$ y reajustar con matriz Valor vs. Riesgo | [[IS Drive C2 - Priorización de Historias de Usuario]] |
| **Estimar Duraciones** | Delphi / 3 Valores / Monte Carlo | PERT: $T_d = \frac{T_p + 4T_n + T_o}{6}$, $V = \frac{T_p - T_o}{6}$ | [[IS Drive D2 - Gestión del Tiempo, PERT y CPM]] |
| **Ruta Crítica** | PERT / CPM / Demoucron | $TE_j = \max[TE_i+T_{ij}]$, $TL_i = \min[TL_j-T_{ij}]$, holgura $H=0$ | [[IS Drive D2 - Gestión del Tiempo, PERT y CPM]] |
| **Comprimir Plazo** | Crashing / Fast Tracking | Coste lineal $CA_{ij}$ optimizado por programación lineal | [[IS Drive D2 - Gestión del Tiempo, PERT y CPM]] |
| **Medir Tamaño** | Puntos de Función (PF / AFP) | 5 componentes (pesos 3–15), $\text{CAF}=0.65+0.01\cdot N$, $\text{AFP}=\text{FP}\cdot\text{CAF}$ | [[IS Drive D3 - Gestión de Costos, Puntos de Función y COCOMO]] |
| **Estimar Esfuerzo** | COCOMO / Puntos Objeto | $\text{PM} = A \cdot \text{KSLOC}^B \cdot M$ ($A \in \{2.4, 3.0, 3.6\}$, $B \in \{1.05, 1.12, 1.20\}$) | [[IS Drive D3 - Gestión de Costos, Puntos de Función y COCOMO]] |
| **Medir Riesgos** | RBM y Matriz 5×5 | WBS $\times$ RBS; $\text{Riesgo} = \text{Probabilidad} \times \text{Impacto}$ (A–D / semáforo) | [[IS Drive D4 - Gestión de Riesgos]] |
| **Controlar Proyecto** | EVM (Valor Ganado) | $\text{CV}=\text{EV}-\text{AC}$, $\text{SV}=\text{EV}-\text{PV}$, $\text{CPI}=\text{EV}/\text{AC}$, $\text{SPI}=\text{EV}/\text{PV}$, $\text{EAC}=\text{BAC}/\text{CPI}$ | [[IS Drive D1 - Fundamentos de Gestión de Proyectos PMBOK]], [[IS Drive D5 - Control y Seguimiento EVM]] |

## Conexiones
- **Planificación de tareas:** [[IS Drive 01 - Planificación y Tareas Acotadas]] (Tareas 1.2, 2.2, 3.2, 4.1, 5.1 y 5.3).
- **Mapa central:** [[IS Drive 00 - MOC Grafo Drive]].
- **Enlace con el vault:** [[Ingeniería de Software]] · [[IS 08 - Pruebas de software]] · [[IS 09 - Calidad y métricas de software]] · [[IS 10 - Gestión de proyectos y estimación]]
