---
title: "D5 — Control y Seguimiento EVM"
titulo: "D5 — Control y Seguimiento EVM"
tipo: nota-pdf
bloque: D
tags:
  - ingenieria-de-software
  - bloque-d
  - evm
  - valor-ganado
  - control
pdf_origen: "Material Complementario/Control y Seguimiento de Proyectos EVM.pdf"
paginas: 17
fecha: 2026-12-10
---

# D5 — Control y Seguimiento EVM

**Navegación:** Anterior: [[IS Drive D4 - Gestión de Riesgos]] · [[IS Drive 00 - MOC Grafo Drive]] · Siguiente: [[IS Drive X1 - Estándares y Marcos de Referencia]]
**Fuente:** `Material Complementario/Control y Seguimiento de Proyectos EVM.pdf` (17 págs., Prof. Mary Carlota Bernal).

## Resumen en Puntos
- **Qué es EVM (*Earned Value Management*):** Metodología objetiva de control que integra **alcance, cronograma y costos** comparando el trabajo realizado contra el planificado y el costo real, partiendo del presupuesto inicial (**BAC**).
- **Las 3 preguntas y métricas fundamentales:**
  - *¿Cuánto trabajo se planificó?* → **PV** (*Valor Planeado*): costo presupuestado de las tareas planificadas a esa fecha.
  - *¿Cuánto trabajo se completó realmente?* → **EV** (*Valor Ganado*): costo presupuestado del trabajo efectivamente ejecutado.
  - *¿Cuánto costó completar ese trabajo?* → **AC** (*Costo Actual*): costo real incurrido.
- **Varianzas (desviaciones absolutas):**
  - Varianza de Costo: $\text{CV} = \text{EV} - \text{AC}$ (negativa = sobrecosto).
  - Varianza de Cronograma: $\text{SV} = \text{EV} - \text{PV}$ (negativa = retraso).
- **Índices de Desempeño (salud relativa; objetivo $\ge 1.0$):**
  - Índice de Desempeño del Costo: $\text{CPI} = \text{EV} / \text{AC}$.
  - Índice de Desempeño del Cronograma: $\text{SPI} = \text{EV} / \text{PV}$.
- **Proyección al Cierre (EAC — *Estimate at Completion*):** $\text{EAC} = \text{BAC} / \text{CPI}$ (fórmula básica asumiendo que se mantiene la tendencia actual).
- **Caso numérico resuelto del PDF:** Proyecto de 4 semanas con $\text{BAC} = \$100{,}000$; al fin de semana 3 (75% planificado, 50% completado, costo real $\$90{,}000$):
  - $\text{PV} = \$75{,}000$, $\text{EV} = \$50{,}000$, $\text{AC} = \$90{,}000$.
  - $\text{CV} = -\$40{,}000$, $\text{SV} = -\$25{,}000$.
  - $\text{CPI} = 0.56$, $\text{SPI} = 0.67$ → retrasado y muy por encima del presupuesto.
  - $\text{EAC} = \$100{,}000 / 0.56 \approx \$180{,}000$ (requiere ampliar plazo y/o fondos).

## Conexiones
- **Base teórica previa:** [[IS Drive D1 - Fundamentos de Gestión de Proyectos PMBOK]].
- **Complementa a:** [[IS Drive D2 - Gestión del Tiempo, PERT y CPM]] y [[IS Drive D3 - Gestión de Costos, Puntos de Función y COCOMO]].
- **Puente cuantitativo:** [[IS Drive X2 - Métricas, Estimación y Control Cuantitativo]].
- **Planificación:** Base de la **Tarea 5.3** en [[IS Drive 01 - Planificación y Tareas Acotadas]].
- **Enlace con el vault:** [[IS 09 - Calidad y métricas de software]] · [[IS 10 - Gestión de proyectos y estimación]] · [[Gerencia de Proyectos]]
