---
title: "01 — Planificación y Tareas Acotadas"
titulo: "Planificación y Tareas Acotadas del Drive"
tipo: planificacion
tags:
  - ingenieria-de-software
  - planificacion
  - tareas
  - roadmap
fecha: 2026-12-10
---

# 01 — Planificación y Tareas Acotadas

Volver al mapa principal: [[IS Drive 00 - MOC Grafo Drive]]

Esta planificación acota todo el contenido de los 16 PDFs únicos del Drive en **6 fases y 12 tareas ejecutables**, con entradas, entregables concretos y criterios de terminado (*Definition of Done*).

```mermaid
flowchart LR
    F0["Fase 0: Marco y Roles<br/>(T0.1 - T0.2)"] --> F1["Fase 1: Requisitos<br/>(T1.1 - T1.2)"]
    F1 --> F2["Fase 2: Backlog Ágil<br/>(T2.1 - T2.2)"]
    F1 --> F3["Fase 3: Tiempo PERT/CPM<br/>(T3.1 - T3.2)"]
    F1 --> F4["Fase 4: Costos PF/COCOMO<br/>(T4.1)"]
    F2 & F3 & F4 --> F5["Fase 5: Riesgos, Scrum y EVM<br/>(T5.1 - T5.3)"]
```

---

## Fase 0 — Marco Metodológico y Equipo

- [ ] **Tarea 0.1 — Definir problema, contexto y metodología**
  - **Objetivo:** Comprender el problema antes de diseñar la solución y elegir el enfoque de proceso (Estructurado/Iterativo/RUP o Ágil/Scrum) según complejidad, costo-beneficio, robustez y conocimiento disponible.
  - **Entregable:** Ficha de definición del problema + justificación metodológica + lista de las 8 actividades protectoras a aplicar.
  - **Criterio de terminado:** Metodología seleccionada con criterios explícitos y actividades de QA/configuración/riesgos asignadas.
  - **Fuentes:** [[IS Drive A1 - Presentación de la Asignatura]], [[IS Drive A2 - Situación Actual y el Problema del Software]], [[IS Drive A3 - El Futuro de la Ingeniería del Software]], [[IS Drive A4 - Introducción y Procesos de Software]], [[IS Drive X1 - Estándares y Marcos de Referencia]].

- [ ] **Tarea 0.2 — Estructurar roles y reglas de coordinación**
  - **Objetivo:** Asignar los roles necesarios del proyecto y prevenir conflictos de responsabilidades, trabajo duplicado o reuniones improductivas.
  - **Entregable:** Matriz de roles y participantes + protocolo de reuniones (puntualidad, agenda, toma de notas y asignación explícita de acciones).
  - **Criterio de terminado:** Cada rol clave tiene dueño y mecanismo claro de comunicación/seguimiento.
  - **Fuentes:** [[IS Drive A5 - Roles de la Ingeniería de Software]], [[IS Drive C3 - Marco SCRUM y Estimación de Esfuerzo]].

---

## Fase 1 — Investigación Preliminar e Ingeniería de Requisitos

- [ ] **Tarea 1.1 — Estudio de factibilidad y elicitación**
  - **Objetivo:** Aclarar la solicitud inicial, evaluar factibilidad técnica, económica y operacional, y capturar necesidades reales evitando *falsos requisitos*.
  - **Entregable:** Informe de investigación preliminar y factibilidad + minutas/resultados de entrevistas, sesiones JAD, brainstorming o prototipos.
  - **Criterio de terminado:** Factibilidad aprobada y requisitos iniciales recopilados con participación de cliente y usuarios finales.
  - **Fuentes:** [[IS Drive B1 - Ingeniería de Requisitos y Elicitación]], [[IS Drive B2 - Fase de Análisis y Características de Requisitos]].

- [ ] **Tarea 1.2 — Análisis, especificación (ERS) y validación**
  - **Objetivo:** Clasificar y modelar los requisitos, redactar la Especificación de Requisitos Software (ERS) y validar su calidad y trazabilidad antes del diseño.
  - **Entregable:** Documento **ERS (IEEE 830)** + modelos conceptuales (DFDs, estados, eventos, objetos) + métricas cuantitativas de validación para RNF + matriz de trazabilidad bidireccional (vertical y horizontal).
  - **Criterio de terminado:** ERS inspeccionada (IEEE Std 1028-1997), sin ambigüedades ni conflictos, verificable y trazable.
  - **Fuentes:** [[IS Drive B2 - Fase de Análisis y Características de Requisitos]], [[IS Drive B3 - Validación, ERS IEEE 830 y Trazabilidad]], [[IS Drive X1 - Estándares y Marcos de Referencia]].

---

## Fase 2 — Backlog Ágil, Historias de Usuario y Priorización

- [ ] **Tarea 2.1 — Descomponer alcance en Historias de Usuario y Mapas**
  - **Objetivo:** Traducir los requisitos a un backlog ágil (*Temas → Épicas → Historias de Usuario → Tareas*) y construir una visión compartida del producto.
  - **Entregable:** Tarjetas HU (*Como / Quiero / Para*, modelo **INVEST**, criterios *Given-When-Then*) + Mapas de Producto, Arquitectura e Información + definición de *Walking Skeleton / MVP*.
  - **Criterio de terminado:** Todas las HU del primer release cumplen INVEST y tienen criterios de aceptación verificables.
  - **Fuentes:** [[IS Drive C1 - Historias de Usuario y Mapas de Producto]], [[IS Drive C3 - Marco SCRUM y Estimación de Esfuerzo]].

- [ ] **Tarea 2.2 — Estimar esfuerzo relativo y priorizar el Backlog**
  - **Objetivo:** Cuantificar esfuerzo relativo y ordenar el Product Backlog para entregar máximo valor temprano mitigando riesgos críticos.
  - **Entregable:** Product Backlog estimado en **Story Points** (Fibonacci / Planning Poker) y priorizado por Valor (PO), Coste (Equipo) y Riesgo (matriz Valor vs. Riesgo).
  - **Criterio de terminado:** Backlog ordenado por ratio valor/coste y reajustado por riesgo antes del Sprint Planning.
  - **Fuentes:** [[IS Drive C2 - Priorización de Historias de Usuario]], [[IS Drive C3 - Marco SCRUM y Estimación de Esfuerzo]], [[IS Drive X2 - Métricas, Estimación y Control Cuantitativo]].

---

## Fase 3 — Planificación de Tiempo y Cronograma

- [ ] **Tarea 3.1 — Desglose WBS/EDT y diagrama de red**
  - **Objetivo:** Derivar la lista de actividades desde el alcance (WBS/EDT), documentar restricciones/asunciones y modelar precedencias.
  - **Entregable:** WBS/EDT + lista de actividades + dependencias (obligatorias, discrecionales, externas) + diagrama de red **PDM** o **ADM**.
  - **Criterio de terminado:** Red acíclica completa con todas las relaciones de precedencia validadas.
  - **Fuentes:** [[IS Drive D1 - Fundamentos de Gestión de Proyectos PMBOK]], [[IS Drive D2 - Gestión del Tiempo, PERT y CPM]].

- [ ] **Tarea 3.2 — Calcular duraciones, camino crítico (PERT/CPM) y cronograma**
  - **Objetivo:** Estimar recursos y duraciones, identificar actividades críticas sin holgura y producir el calendario realista (o comprimido si hay fecha impuesta).
  - **Entregable:** Tabla de estimaciones (Delphi / 3 valores / Monte Carlo) + cálculo PERT/CPM ($T_d$, $TE$, $TL$, holguras, camino crítico) + análisis de compresión (*crashing / fast tracking*) + **Diagrama de Gantt e hitos**.
  - **Criterio de terminado:** Duración total del proyecto calculada, camino crítico identificado y línea base de cronograma aprobada.
  - **Fuentes:** [[IS Drive D2 - Gestión del Tiempo, PERT y CPM]], [[IS Drive X2 - Métricas, Estimación y Control Cuantitativo]].

---

## Fase 4 — Estimación y Presupuesto de Costos

- [ ] **Tarea 4.1 — Estimar tamaño funcional, esfuerzo y presupuesto**
  - **Objetivo:** Presupuestar el sistema a partir de requisitos estables usando métricas independientes de la tecnología.
  - **Entregable:** Conteo de **Puntos de Función** (5 componentes + CAF → AFP) o Puntos Objeto + estimación de esfuerzo en Personas/Mes (**COCOMO** o productividad histórica) + presupuesto con costos directos e indirectos.
  - **Criterio de terminado:** Presupuesto base (**BAC**) justificado y vinculado a los requisitos de la Fase 1.
  - **Fuentes:** [[IS Drive D3 - Gestión de Costos, Puntos de Función y COCOMO]], [[IS Drive D1 - Fundamentos de Gestión de Proyectos PMBOK]], [[IS Drive X2 - Métricas, Estimación y Control Cuantitativo]].

---

## Fase 5 — Gestión de Riesgos, Ejecución Scrum y Control EVM

- [ ] **Tarea 5.1 — Matriz y plan de mitigación de riesgos**
  - **Objetivo:** Identificar, clasificar y preparar respuestas para riesgos técnicos, de estimación, alcance y equipo antes de que impacten el proyecto.
  - **Entregable:** Inventario causa-efecto + **RBM** (WBS × RBS) + matriz cualitativa A–D / 5×5 + plan de contingencia y disparadores de alarma para los **10 riesgos principales**.
  - **Criterio de terminado:** Top 10 riesgos con responsable, acción de mitigación y umbral de alarma definidos.
  - **Fuentes:** [[IS Drive D4 - Gestión de Riesgos]], [[IS Drive C2 - Priorización de Historias de Usuario]].

- [ ] **Tarea 5.2 — Ejecutar iteraciones bajo marco SCRUM**
  - **Objetivo:** Entregar incrementos funcionales de producto con inspección y adaptación continua en cada Sprint.
  - **Entregable:** Actas/resultados de *Sprint Planning*, *Sprint Backlog* con *Burndown Chart* diario, *Daily Scrums* (15 min), incremento demostrado en *Sprint Review* y acciones de mejora de la *Sprint Retrospective*.
  - **Criterio de terminado:** Incremento "Done" validado por el PO al cierre de cada Sprint y backlog repriorizado.
  - **Fuentes:** [[IS Drive C3 - Marco SCRUM y Estimación de Esfuerzo]], [[IS Drive C1 - Historias de Usuario y Mapas de Producto]].

- [ ] **Tarea 5.3 — Seguimiento y control objetivo con EVM**
  - **Objetivo:** Monitorear desempeño de costo y cronograma contra la línea base y proyectar el costo final del proyecto.
  - **Entregable:** Reporte periódico de **EVM** (PV, EV, AC, CV, SV, CPI, SPI, EAC) + Gantt de seguimiento comparativo + plan de acciones correctivas si $\text{CPI} < 1$ o $\text{SPI} < 1$.
  - **Criterio de terminado:** Desviaciones cuantificadas objetivamente y decisiones de reajuste documentadas.
  - **Fuentes:** [[IS Drive D5 - Control y Seguimiento EVM]], [[IS Drive D1 - Fundamentos de Gestión de Proyectos PMBOK]], [[IS Drive D2 - Gestión del Tiempo, PERT y CPM]], [[IS Drive X2 - Métricas, Estimación y Control Cuantitativo]].

---

## Orden de Lectura Recomendado por Bloques
1. **Bloque A (Contexto):** [[IS Drive A1 - Presentación de la Asignatura]] → [[IS Drive A2 - Situación Actual y el Problema del Software]] → [[IS Drive A3 - El Futuro de la Ingeniería del Software]] → [[IS Drive A4 - Introducción y Procesos de Software]] → [[IS Drive A5 - Roles de la Ingeniería de Software]]
2. **Bloque B (Requisitos):** [[IS Drive B1 - Ingeniería de Requisitos y Elicitación]] → [[IS Drive B2 - Fase de Análisis y Características de Requisitos]] → [[IS Drive B3 - Validación, ERS IEEE 830 y Trazabilidad]]
3. **Bloque C (Ágil):** [[IS Drive C1 - Historias de Usuario y Mapas de Producto]] → [[IS Drive C2 - Priorización de Historias de Usuario]] → [[IS Drive C3 - Marco SCRUM y Estimación de Esfuerzo]]
4. **Bloque D (Gestión PMBOK y Control):** [[IS Drive D1 - Fundamentos de Gestión de Proyectos PMBOK]] → [[IS Drive D2 - Gestión del Tiempo, PERT y CPM]] → [[IS Drive D3 - Gestión de Costos, Puntos de Función y COCOMO]] → [[IS Drive D4 - Gestión de Riesgos]] → [[IS Drive D5 - Control y Seguimiento EVM]]
