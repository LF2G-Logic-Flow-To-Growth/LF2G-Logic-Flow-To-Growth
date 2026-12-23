# EInvoice México — POS to CFDI 4.0 integration

Caso de desarrollo de una API puente en .NET para conectar un sistema de punto de venta con un proveedor externo de facturación electrónica en México.

![Flujo conceptual de EInvoice México, desde el punto de venta hasta el proveedor de facturación mediante una API REST](https://lf2g.com/images/og-einvoice-mexico.png)

## Problema de integración

El sistema de origen registra las transacciones con un modelo propio. El proveedor de facturación espera una estructura diferente, con convenciones y campos específicos de su interfaz. EInvoice México establece un contrato de entrada común y encapsula la adaptación al proveedor en una capa especializada.

## Arquitectura

```mermaid
flowchart LR
    POS["Sistema POS"] -->|"Solicitud de operación"| API["API ASP.NET Core"]
    API --> APP["Orquestación"]
    APP --> ADAPTER["Adaptador del proveedor"]
    ADAPTER -->|"Solicitud adaptada"| PROVIDER["Proveedor de facturación"]
    PROVIDER -->|"Respuesta"| ADAPTER
    ADAPTER -->|"Resultado común"| API
    API -->|"Respuesta al POS"| POS
```

La solución aplica una separación de responsabilidades inspirada en Clean Architecture, con capas de API, aplicación, infraestructura y dominio.

- **API REST versionada.** Recibe documentos de transacción y devuelve una respuesta normalizada.
- **Orquestación.** Selecciona el proveedor activo a través de una abstracción de servicio.
- **Adaptador de facturación.** Convierte los conceptos, cantidades, descuentos e importes al modelo requerido por el proveedor. Incluye campos configurables para las reglas de mapeo.
- **Cliente HTTP.** Gestiona autenticación hacia el proveedor, caché de tokens y mecanismos de resiliencia.
- **Observabilidad.** Incluye identificadores de correlación, registros estructurados, verificaciones de estado y soporte para OpenTelemetry.

## Estrategia de validación

| Modalidad | Alcance | Evidencia documentada |
|---|---|---|
| API con proveedor interno | Contrato y procesamiento local | 1, 5, 20 y 100 solicitudes con HTTP 200, en pruebas locales de agosto de 2026. |
| Simulador HTTP del proveedor | Flujo HTTP del adaptador, autenticación y envío de solicitudes | 1, 5, 20 y 100 solicitudes con HTTP 200, en simulación local de agosto de 2026. |
| Pruebas automatizadas | Servicios, API, herramientas de escenarios y simulador | 96 pruebas aprobadas, según el registro técnico del 28/08/2026. |
| Entorno real del proveedor | Confirmación operativa de la integración externa | Pendiente de validación controlada. |

La suite de escenarios integra generación de datos reproducibles, comprobaciones previas al envío, ejecución programable y reportes de resultados. Se implementó mediante una CLI y una interfaz web Blazor destinada a las pruebas del proyecto.

## Tecnologías

.NET 10, C#, ASP.NET Core, APIs REST, JSON, Clean Architecture, HttpClientFactory, OpenTelemetry, xUnit y Blazor para las herramientas de pruebas.

## Alcance y estado

La evidencia disponible corresponde al desarrollo y a pruebas locales. La confirmación de la aceptación de transacciones por el proveedor real, los acuerdos de mapeo fiscal para escenarios representativos y la preparación para producción requieren verificaciones adicionales.

Este caso documenta una experiencia de integración de sistemas, incluyendo el diseño del contrato, la adaptación al proveedor, la gestión de errores y la validación por escenarios.

[Conocer el caso en LF2G](https://lf2g.com/proyectos/einvoice-mexico) · [Integraciones y automatización](https://lf2g.com/servicios/integraciones-y-automatizacion)
