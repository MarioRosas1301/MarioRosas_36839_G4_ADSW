# Patrón Bridge — Mensajes del bot separados de los canales de mensajería

**Tipo:** Estructural (GoF) · **Caso de uso:** CU-N0-01 Agendar cita en línea (mensajes de bienvenida, confirmación y recordatorios)  
**Fuente:** [SRS v3.1](../../../Unidad1/1.%20ELICITACION/1.0%20Especificacion%20RS/SRS_PROPUESTA_2.pdf) · **Jira:** EPIC-02 Diseño con patrones (SCRUM-39) · DIS-01 Bridge (SCRUM-40) y tareas SCRUM-41 a SCRUM-46  
**Autores:** Grupo 4 (Mario Rosas, Jonathan Ampuero y Victor Ariel Guano) · **Fecha:** 09/12/2026 · v1.0

## Archivos de esta carpeta

| Archivo | Contenido |
|---|---|
| 1.0_Patron_Bridge_AgendaMed.pdf | Documento completo: trazabilidad, problema, solución, participantes, beneficios, alternativas, código PlantUML y diagramas |
| DP_Bridge_Clases.puml | Código PlantUML: Diagrama de clases del patrón Bridge |
| DP_Bridge_Clases.png | Imagen: Diagrama de clases del patrón Bridge |
| DP_Bridge_Secuencia.puml | Código PlantUML: Diagrama de secuencia: envío del recordatorio de 24 h |
| DP_Bridge_Secuencia.png | Imagen: Diagrama de secuencia: envío del recordatorio de 24 h |

## 1. Trazabilidad con el SRS v3.1

| Requisito | Nombre | Qué exige el SRS | Dónde se cumple |
|---|---|---|---|
| RNF-08 | Independencia de Plataforma de Mensajería | El backend opera sobre una capa que traduce cualquier plataforma (WhatsApp, Telegram, SMS futuro) a una estructura común, sin cambios en la lógica de negocio. | ICanalMensajeria con CanalWhatsApp, CanalTelegram y CanalSMS. |
| R-02 | Penalización o bloqueo de la cuenta por la plataforma | Mitigación: canal alterno (SMS) como contingencia. | Cambiar de canal = cambiar la instancia de ICanalMensajeria. |
| RNF-03 | Quality Rating de la cuenta | Si llega a ROJO se restringen los envíos y se activa el canal alterno (SMS). | SelectorCanal elige el canal según el Quality Rating. |
| RF-001 | Inicio de conversación y menú de bienvenida | Menú agnóstico de la plataforma de mensajería. | MenuBienvenida. |
| RF-008 | Resumen de la cita | Confirmación con el resumen y el estado PENDIENTE_PAGO. | ConfirmacionCita. |
| RF-017 / RF-018 | Recordatorios 24 h y 4 h | Plantillas con botones de confirmación, reprogramación y cancelación. | Recordatorio24h y Recordatorio4h. |
| RF-019 | Procesamiento de botones interactivos | Agnóstico de la plataforma mediante la capa adaptadora. | enviarBotones() en ICanalMensajeria. |

## 2. Problema

RenaBot envía varios tipos de mensaje (bienvenida, confirmación, recordatorio de 24 h, recordatorio de 4 h) y el SRS exige que funcionen por varios canales: WhatsApp hoy, Telegram y SMS como canal alterno si Meta bloquea la cuenta (R-02, RNF-03).
Si cada mensaje llamara directamente a la API de WhatsApp, habría que duplicar el código por canal: 4 mensajes × 3 canales = 12 clases, y cada mensaje o canal nuevo multiplica el trabajo.

## 3. Solución

- Se separan dos jerarquías que cambian de forma independiente y se unen con un puente (agregación):
- Abstracción: MensajeBot y sus subclases MenuBienvenida, ConfirmacionCita, Recordatorio24h y Recordatorio4h. Saben QUÉ decir.
- Implementación: la interfaz ICanalMensajeria con CanalWhatsApp (Evolution API), CanalTelegram (Bot API) y CanalSMS (fase futura). Saben CÓMO enviarlo.
- MensajeBot guarda una referencia a ICanalMensajeria; con 4 mensajes + 3 canales = 7 clases en lugar de 12.

## 4. Participantes

| Rol GoF | Clase(s) | Responsabilidad |
|---|---|---|
| Abstraction | MensajeBot | Clase abstracta con la referencia al canal (el puente). |
| RefinedAbstraction | MenuBienvenida, ConfirmacionCita, Recordatorio24h, Recordatorio4h | Arman el texto y los botones de cada mensaje. |
| Implementor | ICanalMensajeria | enviarTexto() y enviarBotones(). |
| ConcreteImplementor | CanalWhatsApp, CanalTelegram, CanalSMS | Llaman a la API real de cada plataforma. |

## 5. Beneficios

- Ningún mensaje del bot llama directamente a la API de WhatsApp (criterio 1 de DIS-01).
- Cambiar de canal ante un bloqueo solo cambia la instancia de ICanalMensajeria (R-02).
- Un canal nuevo se agrega creando una sola clase; un mensaje nuevo, también.
- Los botones de RF-019 se envían igual en todos los canales.

## 6. Alternativas evaluadas

| Alternativa | Decisión |
|---|---|
| Adapter | El SRS (RF-001, RF-019) habla de una "capa adaptadora" para traducir los eventos que ENTRAN desde cada plataforma. Adapter sirve para esa entrada, pero no resuelve que los mensajes que SALEN varíen junto con los canales; para eso se elige Bridge. |
| Proxy | Alternativa secundaria para controlar el acceso (RF-020, RNF-07); no separa mensajes de canales. |
| Flyweight | Descartado: el volumen de objetos es bajo (3 sucursales, 15 médicos) y no hay estado compartido que ahorrar. |

## 7. Diagramas

### Diagrama de clases del patrón Bridge

![Diagrama de clases del patrón Bridge](DP_Bridge_Clases.png)

### Diagrama de secuencia: envío del recordatorio de 24 h

![Diagrama de secuencia: envío del recordatorio de 24 h](DP_Bridge_Secuencia.png)


