# Patrón State — Máquina de estados conversacional de RenaBot

**Tipo:** Comportamiento (GoF) · **Caso de uso:** CU-N0-01 Agendar cita en línea (CU-021 en el SRS)  
**Fuente:** [SRS v3.1](../../../Unidad1/1.%20ELICITACION/1.0%20Especificacion%20RS/SRS_PROPUESTA_2.pdf) · **Jira:** EPIC-02 Diseño con patrones (SCRUM-39) · DIS-02 State (por crear)  
**Autores:** Grupo 4 (Mario Rosas, Jonathan Ampuero y Victor Ariel Guano) · **Fecha:** 09/12/2026 · v1.0

## Archivos de esta carpeta

| Archivo | Contenido |
|---|---|
| 1.0_Patron_State_AgendaMed.pdf | Documento completo: trazabilidad, problema, solución, participantes, beneficios, alternativas, código PlantUML y diagramas |
| DP_State_Clases.puml | Código PlantUML: Diagrama de clases del patrón State |
| DP_State_Clases.png | Imagen: Diagrama de clases del patrón State |
| DP_State_Transiciones.puml | Código PlantUML: Diagrama de estados (transiciones de RF-014) |
| DP_State_Transiciones.png | Imagen: Diagrama de estados (transiciones de RF-014) |

## 1. Trazabilidad con el SRS v3.1

| Requisito | Nombre | Qué exige el SRS | Dónde se cumple |
|---|---|---|---|
| RF-014 | Máquina de Estados Conversacional (StateEngine) | START → WELCOME → GET_SUCURSAL → GET_SPECIALTY → GET_DOCTOR → GET_DATE → GET_TIME → CONFIRM → HUMAN_HANDOFF; evita saltos no permitidos; tras 5 intentos fallidos deriva a recepción. | Cada paso es una clase que implementa EstadoConversacion; ContextoConversacion guarda el estado actual y MAX_INTENTOS = 5. |
| RF-015 | Persistencia y TTL de Sesión en Redis | Datos parciales en Redis (session:{phone}) con TTL de 30 min; si expira, el próximo mensaje vuelve a la bienvenida. | SesionRedis guarda sucursal, especialidad, médico, fecha y hora; TTL_MINUTOS = 30. |
| RF-016 | Manejo de comandos (VOLVER, MENÚ, AYUDA) | VOLVER retrocede exactamente al nodo anterior; máximo 2 retrocesos consecutivos. | volverAtras() del contexto devuelve el estado anterior. |
| RF-013 | Derivación inteligente a recepcionista | Escala a humano si el paciente lo pide, tras errores o timeout; estado HUMAN_HANDOFF pausa al bot. | EstadoDerivacionHumano. |
| RF-001 | Inicio de conversación y menú de bienvenida | Todo mensaje inicial ingresa a la máquina de estados en menos de 1 s. | EstadoBienvenida es el estado inicial. |
| RF-05 (Jira SCRUM-35) | Iniciar sesión por enlace web | El bot envía un enlace seguro; el paciente se registra o inicia sesión en la web y vuelve a WhatsApp. | EstadoEsperandoAutenticacion (AUTH_PENDING) entre WELCOME y GET_SUCURSAL. |

## 2. Problema

RenaBot no responde siempre igual a un mismo mensaje: un "2" significa una sucursal en un paso, una especialidad en el siguiente y un horario más adelante. La respuesta depende del paso en el que está cada paciente.
El SRS exige además que no se salte ningún paso, que VOLVER regrese exactamente al paso anterior, que tras 5 errores se derive a recepción y que la sesión sobreviva 30 minutos en Redis.
Resolverlo con un switch o una cadena de if/else en el controlador mezcla todas las reglas en un solo método, difícil de probar y de extender (por ejemplo, para el nuevo paso de inicio de sesión por enlace web).

## 3. Solución

- Cada paso del flujo es una clase que implementa la interfaz EstadoConversacion (participante State).
- ContextoConversacion (participante Context) guarda el estado actual del paciente y le delega cada mensaje con procesar(); es el estado quien valida la opción y decide a qué estado pasar con cambiarEstado().
- ControlAgendamiento (clase de control de la Guía 2) solo obtiene el contexto por teléfono y le pasa el mensaje: ya no conoce las reglas de cada paso.
- Los datos parciales viven en SesionRedis, así el contexto se reconstruye en cualquier nodo (RNF-11).

## 4. Participantes

| Rol GoF | Clase(s) | Responsabilidad |
|---|---|---|
| Context | ContextoConversacion | Guarda el estado actual, los intentos fallidos y la sesión; delega cada mensaje. |
| State | EstadoConversacion | Interfaz común: manejar(ctx, msg) y getCodigo(). |
| ConcreteState | EstadoBienvenida, EstadoEsperandoAutenticacion, EstadoSucursal, EstadoEspecialidad, EstadoMedico, EstadoFecha, EstadoHora, EstadoConfirmacion, EstadoDerivacionHumano | Un estado por cada paso de RF-014, más AUTH_PENDING del inicio de sesión (RF-05). |
| Cliente | ControlAgendamiento | Recibe el mensaje del webhook y lo entrega al contexto. |

## 5. Beneficios

- Las transiciones de RF-014 quedan explícitas: un estado solo conoce a sus vecinos, así que no hay saltos no permitidos.
- Cada estado se prueba por separado con su caso válido y no válido (Gherkin de Jira).
- Agregar un paso nuevo, como EsperandoAutenticacion para el login por enlace web, no modifica los estados existentes (principio abierto/cerrado).
- VOLVER (RF-016) y la derivación a humano (RF-013) se resuelven en un solo lugar del contexto.

## 6. Alternativas evaluadas

| Alternativa | Decisión |
|---|---|
| switch / if-else en el controlador | Descartada: concentra todas las reglas en un método y rompe el principio abierto/cerrado. |
| Tabla de transiciones (enum + mapa) | Útil para flujos pequeños, pero no permite que cada paso tenga su propia validación y mensajes. |

## 7. Diagramas

### Diagrama de clases del patrón State

![Diagrama de clases del patrón State](DP_State_Clases.png)

### Diagrama de estados (transiciones de RF-014)

![Diagrama de estados (transiciones de RF-014)](DP_State_Transiciones.png)


