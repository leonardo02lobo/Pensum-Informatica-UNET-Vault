---
title: "B3 — Validación, ERS IEEE 830 y Trazabilidad"
titulo: "B3 — Validación, ERS IEEE 830 y Trazabilidad"
tipo: nota-pdf
bloque: B
tags:
  - ingenieria-de-software
  - bloque-b
  - validacion
  - ieee-830
  - ieee-1028
pdf_origen: "Material Complementario/Fase de Análisis. Validación de Requisitos de Software.pdf"
paginas: 34
fecha: 2026-12-10
---

# B3 — Validación, ERS IEEE 830 y Trazabilidad

**Navegación:** Anterior: [[IS Drive B2 - Fase de Análisis y Características de Requisitos]] · [[IS Drive 00 - MOC Grafo Drive]] · Siguiente: [[IS Drive C1 - Historias de Usuario y Mapas de Producto]]
**Fuente:** `Material Complementario/Fase de Análisis. Validación de Requisitos de Software.pdf` (34 págs., Prof. Mary Carlota Bernal).

## Resumen en Puntos
- **Subtipos de Requisitos No Funcionales (RNF):**
  - *De Producto:* comportamiento técnico (rendimiento, fiabilidad, interfaz HTML sin applets).
  - *Organizacionales:* políticas y estándares internos (p. ej., conformidad con MÉTRICA v3).
  - *Externos:* interoperabilidad y marco legal (p. ej., LOPD sobre datos de clientes).
- **Análisis de Requisitos:** Checklists (evitar diseño prematuro, requisitos combinados, innecesarios, HW no estándar, ambigüedad, inviabilidad), matriz de interacción, clasificación por criterios (funcional/RNF, origen, producto/proceso, prioridad, alcance, volátil/estable), **modelado conceptual** (DFDs, máquinas de estados, diagramas de eventos, interacción, objetos/datos), **localización** en componentes arquitectónicos y **negociación** de conflictos.
- **Especificación de Requisitos Software (ERS / SRS — IEEE 830):**
  - Documento contractual base entre cliente y desarrolladores (*"las palabras se las lleva el viento"*). Precede o acompaña a Definición del Sistema y Especificación del Sistema.
  - Debe describir *todos* los requisitos sin incluir detalles de diseño; características IEEE 830: no ambigua, completa, verificable, consistente, clasificada por importancia/estabilidad, modificable, trazable y usable en fases posteriores.
- **Validación de Requisitos:** Asegurar que la ERS define el *software adecuado* (lo que espera el usuario) comprobando **Validez, Consistencia, Completitud, Realismo y Verificabilidad** mediante:
  - *Revisiones / Inspecciones* (formales o informales, con cliente y usuarios; norma **IEEE Std 1028-1997** y checklists de unicidad, comprensibilidad, trazabilidad, adaptabilidad).
  - *Prototipado*, *Validación de Modelos* y *Pruebas de Aceptación*.
- **Criterios y métricas de validación:** Metas numéricas que permiten verificar RNF en escalas concretas (apariencia, usabilidad, performance, operabilidad, mantenibilidad, seguridad, políticas y opinión legal).
- **Trazabilidad de Requisitos:**
  - *Hacia atrás* (origen/interesados) y *hacia adelante* (diseño, código, pruebas).
  - *Vertical:* entre fases del ciclo de vida (garantiza que todo requisito se diseñe, codifique y pruebe, y facilita control de cambios en riesgos/manuales).
  - *Horizontal:* relaciones y dependencias entre elementos de una *misma fase* (obligatoria como mínimo en Requisitos y Diseño a Alto Nivel).

## Conexiones
- **Cierra el Bloque B y abre:** [[IS Drive C1 - Historias de Usuario y Mapas de Producto]] (traducción a historias y criterios de aceptación) y [[IS Drive D1 - Fundamentos de Gestión de Proyectos PMBOK]] (gestión del alcance).
- **Nodos puente:** [[IS Drive X1 - Estándares y Marcos de Referencia]] (IEEE 830, IEEE 1028, MÉTRICA v3, LOPD) y [[IS Drive X2 - Métricas, Estimación y Control Cuantitativo]] (métricas de RNF).
- **Planificación:** Sustenta la **Tarea 1.2** en [[IS Drive 01 - Planificación y Tareas Acotadas]].
- **Enlace con el vault:** [[IS 02 - Ingeniería de requisitos]] · [[IS 08 - Pruebas de software]] · [[IS 09 - Calidad y métricas de software]]
