---
title: "MOC — Grafo Ingeniería de Software (Drive UNET)"
titulo: "MOC — Grafo Ingeniería de Software (Drive UNET)"
tipo: mapa-de-contenido
tags:
  - ingenieria-de-software
  - moc
  - drive-unet
  - planificacion
  - grafo
fecha: 2026-12-10
fuente: "https://drive.google.com/drive/folders/16bMin_8Ko6K897Zwu3N_ycO2AwcuJZG2"
---

# MOC — Grafo Ingeniería de Software (Drive UNET)

Mapa central de conocimiento y planificación construido a partir de la carpeta de Google Drive ([ver carpeta](https://drive.google.com/drive/folders/16bMin_8Ko6K897Zwu3N_ycO2AwcuJZG2)), correspondiente al material de **Ingeniería de Software** (UNET — Prof. Mary Carlota Bernal).

- **Total en Drive:** 19 archivos PDF (16 documentos únicos + 3 duplicados entre la raíz y `Material Complementario`).
- **Plan de ejecución:** [[IS Drive 01 - Planificación y Tareas Acotadas]] (6 fases, 12 tareas acotadas).
- **Relación con el vault:** [[Ingeniería de Software]] · [[Recursos Drive UNET]]
- **Notas de clase existentes:** [[IS 01 - Ciclo de vida y modelos de proceso]] · [[IS 02 - Ingeniería de requisitos]] · [[IS 03 - Casos de uso e historias de usuario]] · [[IS 08 - Pruebas de software]] · [[IS 09 - Calidad y métricas de software]] · [[IS 10 - Gestión de proyectos y estimación]] · [[Gerencia de Proyectos]]

---

## Arquitectura del Grafo (Hilo Conductor)

```mermaid
flowchart TD
    MOC["00 - MOC Grafo"] --> PLAN["01 - Planificación y Tareas"]

    subgraph A["Bloque A · Fundamentos y Roles"]
        A1["A1 Presentación"] --> A2["A2 Situación Actual"]
        A2 --> A3["A3 Futuro IS (MDA)"]
        A2 --> A4["A4 Introducción y Procesos"]
        A4 --> A5["A5 Roles y Equipos"]
    end

    subgraph B["Bloque B · Ingeniería de Requisitos"]
        B1["B1 Elicitación y Factibilidad"] --> B2["B2 Análisis y Características"]
        B2 --> B3["B3 Validación, ERS IEEE 830 y Trazabilidad"]
    end

    subgraph C["Bloque C · Ágil y SCRUM"]
        C1["C1 Historias de Usuario y Mapas"] --> C2["C2 Priorización (Valor/Coste/Riesgo)"]
        C2 --> C3["C3 SCRUM y Esfuerzo (Story Points)"]
    end

    subgraph D["Bloque D · Gestión Predictiva PMBOK"]
        D1["D1 Fundamentos PMBOK"] --> D2["D2 Tiempo (PERT/CPM)"]
        D1 --> D3["D3 Costos (PF y COCOMO)"]
        D1 --> D4["D4 Riesgos (RBM 5x5)"]
        D2 & D3 & D4 --> D5["D5 Control EVM"]
    end

    A4 & A5 --> B1
    B3 --> C1
    B3 --> D1
    C3 <--> D2
    C3 <--> D3
    C2 <--> D4

    X1["X1 Estándares y Marcos"] --- A4 & B3 & C3 & D1
    X2["X2 Métricas y Estimación"] --- B3 & C1 & C3 & D2 & D3 & D5
```

---

## Índice de Notas por Bloque

### Planificación y Ejecución
- [[IS Drive 01 - Planificación y Tareas Acotadas]] — Desglose operativo en **6 fases y 12 tareas acotadas** con entregables y criterios de terminado.

### Bloque A — Fundamentos, Contexto y Roles
- [[IS Drive A1 - Presentación de la Asignatura]] — Programa, metodología, evaluación en 3 cortes y bibliografía base.
- [[IS Drive A2 - Situación Actual y el Problema del Software]] — Crisis del software, evolución histórica, MDD/SOA/BPM, currículos ACM y profesión.
- [[IS Drive A3 - El Futuro de la Ingeniería del Software]] — Artículo de Aleksandar Orlic sobre abstracción y MDA/UML.
- [[IS Drive A4 - Introducción y Procesos de Software]] — Elementos del proceso (Pressman), 8 actividades protectoras, ciclos de vida, estructuradas vs. ágiles.
- [[IS Drive A5 - Roles de la Ingeniería de Software]] — 12 roles del desarrollo, conflictos típicos, reuniones y retos de equipos nuevos.

### Bloque B — Ingeniería de Requisitos
- [[IS Drive B1 - Ingeniería de Requisitos y Elicitación]] — Investigación preliminar, factibilidad (técnica/económica/operacional), elicitación (entrevistas, JAD, brainstorming) y CASE.
- [[IS Drive B2 - Fase de Análisis y Características de Requisitos]] — Atributos de un buen requisito, técnicas ampliadas y taller *Escaleras y Serpientes*. *(Incluye duplicado de `Material Complementario`).*
- [[IS Drive B3 - Validación, ERS IEEE 830 y Trazabilidad]] — Subtipos RNF, modelado conceptual, ERS (IEEE 830), inspecciones (IEEE 1028), métricas de validación y trazabilidad bidireccional.

### Bloque C — Ágil, Historias de Usuario y SCRUM
- [[IS Drive C1 - Historias de Usuario y Mapas de Producto]] — 3 C, INVEST, *Como/Quiero/Para*, *Given-When-Then*, Temas/Épicas/HU/Tareas, Story Points, Mapas y Walking Skeleton/MVP.
- [[IS Drive C2 - Priorización de Historias de Usuario]] — Equilibrio Valor, Coste y Riesgo mitigado; metodología de 4 pasos y matriz Valor vs. Riesgo.
- [[IS Drive C3 - Marco SCRUM y Estimación de Esfuerzo]] — Roles, artefactos (Product/Sprint Backlog, Burndown), ceremonias con timebox y Fibonacci/complejidad.

### Bloque D — Gestión Predictiva (PMBOK y EVM)
- [[IS Drive D1 - Fundamentos de Gestión de Proyectos PMBOK]] — Proyecto vs. operación, fases, 9 áreas de conocimiento PMI e introducción a EVM.
- [[IS Drive D2 - Gestión del Tiempo, PERT y CPM]] — WBS, PDM/ADM, Delphi, Monte Carlo, Demoucron, PERT, CPM, compresión (*crashing/fast tracking*) y control.
- [[IS Drive D3 - Gestión de Costos, Puntos de Función y COCOMO]] — KLOC vs. Puntos de Función (PF/CAF/AFP), Puntos Objeto, COCOMO, analogía y juicio experto. *(Incluye duplicado).*
- [[IS Drive D4 - Gestión de Riesgos]] — Valoración y control, escala A–D, WBS+RBS→RBM, matriz 5×5, top 10 riesgos y problemas comunes en equipos. *(Incluye duplicado).*
- [[IS Drive D5 - Control y Seguimiento EVM]] — Valor Ganado (PV, EV, AC, CV, SV, CPI, SPI, EAC) con caso práctico numérico completo.

### Nodos Puente (Conceptos Transversales)
- [[IS Drive X1 - Estándares y Marcos de Referencia]] — IEEE 830, IEEE Std 1028-1997, PMBOK, MÉTRICA v3, LOPD, ACM, MDA/UML, SCRUM y Chaos Report.
- [[IS Drive X2 - Métricas, Estimación y Control Cuantitativo]] — Mapa comparativo de todas las métricas y fórmulas del Drive.

---

## Inventario de Duplicados Detectados en el Drive

| Archivo en Raíz | Archivo en `Material Complementario` | Verificación | Nota en el Grafo |
|---|---|---|---|
| `Fase de Análisis. Ing de Requísitos_compressed.pdf` (25 págs.) | `Fase de Análisis. Ing de Requísitos.pdf` (25 págs.) | Texto idéntico (solo cambia compresión) | [[IS Drive B2 - Fase de Análisis y Características de Requisitos]] |
| `Gestión de Costos.pdf` (36 págs.) | `Gestión de Costos.pdf` (36 págs.) | Texto idéntico (solo cambia compresión) | [[IS Drive D3 - Gestión de Costos, Puntos de Función y COCOMO]] |
| `Gestión de Riesgos I.pdf` (15 págs.) | `Gestión de Riesgos I.pdf` (15 págs.) | Archivo binario idéntico | [[IS Drive D4 - Gestión de Riesgos]] |
