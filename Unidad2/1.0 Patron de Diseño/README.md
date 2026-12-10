# 1.0 Patrones de diseño – AgendaMed Renacer / RenaBot (Grupo 4)

Documentación de los patrones de diseño aplicados en el Nivel 0 de **Solución 2 — Bot de Mensajería**, con trazabilidad al
[SRS original v3.1](../../Unidad1/1.%20ELICITACION/1.0%20Especificacion%20RS/SRS_PROPUESTA_2.pdf). Cada patrón está en su propia carpeta, separado, con su documento PDF, su código PlantUML y su diagrama.

> Esta entrega incluye **solo patrones de diseño**. La arquitectura (capas y componentes) queda para una entrega posterior, como indicó la docente.

## Resumen

| Patrón | Tipo | Caso de uso de Nivel 0 | Requisitos del SRS | Aplicación técnica | Jira | Carpeta |
|---|---|---|---|---|---|---|
| **State** | Comportamiento | CU-N0-01 Agendar cita en línea | RF-014, RF-015, RF-016, RF-013, RF-001 (+ RF-05 login por enlace) | `ContextoConversacion` delega cada mensaje en el estado actual (`EstadoBienvenida` … `EstadoConfirmacion`, `EstadoDerivacionHumano`), interfaz `EstadoConversacion`. | EPIC-02 · DIS-02 (por crear) | [AgendaMed_01_State](AgendaMed_01_State) |
| **Bridge** | Estructural | CU-N0-01 Agendar cita en línea | RNF-08, RNF-03, R-02, RF-001, RF-008, RF-017, RF-018, RF-019 | `MensajeBot` (abstracción) tiene una referencia a `ICanalMensajeria` (implementación: `CanalWhatsApp`, `CanalTelegram`, `CanalSMS`). | EPIC-02 · DIS-01 (SCRUM-40 a 46) | [AgendaMed_02_Bridge](AgendaMed_02_Bridge) |

## Cadena de trazabilidad

`Requisito del SRS v3.1` → `Caso de uso (CU-N0-01)` → `Patrón` → `Clases (PlantUML)` → `Historia de Jira (EPIC-02)` → `Carpeta de GitHub` → `Página de Confluence` → `Fuente del Cuaderno de Diseño (NotebookLM)`

## Estructura

```
1.0 Patron de Diseño/
├── README.md                       ← este resumen
├── AgendaMed_01_State/
│   ├── 1.0_Patron_State_AgendaMed.pdf
│   ├── DP_State_Clases.puml / .png
│   ├── DP_State_Transiciones.puml / .png
│   └── README.md
├── AgendaMed_02_Bridge/
│   ├── 1.0_Patron_Bridge_AgendaMed.pdf
│   ├── DP_Bridge_Clases.puml / .png
│   ├── DP_Bridge_Secuencia.puml / .png
│   └── README.md
└── CRUD_T1R/, CRUD_T2/, CRUD_T3/   ← talleres de clase (CRUD Estudiante)
```

## Fuentes para el Cuaderno de Diseño (NotebookLM)

Cargar cada archivo como una fuente separada:

1. `SRS_PROPUESTA_2.pdf` (SRS original v3.1)
2. `1.0_Patron_State_AgendaMed.pdf`
3. `1.0_Patron_Bridge_AgendaMed.pdf`

**Autores:** Grupo 4 (Mario Rosas, Jonathan Ampuero y Victor Ariel Guano) · **Fecha:** 09/12/2026

