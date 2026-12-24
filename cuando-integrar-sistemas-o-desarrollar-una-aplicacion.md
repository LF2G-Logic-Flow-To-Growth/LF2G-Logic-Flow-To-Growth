# ¿Integrar sistemas o desarrollar una aplicación a la medida?

[Guía completa y comparador de costos de LF2G](https://lf2g.com/recursos/cuando-integrar-sistemas-o-desarrollar-una-aplicacion#costos)

Usa un pedido de prueba para decidir si basta con configurar una herramienta, si hace falta conectar dos sistemas o si tu equipo necesita una función propia. Este ejemplo de distribución es ilustrativo.

## Ejercicio para ventas y almacén

El cliente modifica la dirección del pedido. Ventas confirma el cambio y almacén tiene una etiqueta anterior. Pide al equipo que reconstruya el último cambio con datos ficticios y complete estas preguntas.

| Pregunta | Ejemplo de respuesta | Decisión que permite tomar |
| --- | --- | --- |
| ¿Quién controla el dato? | Ventas guarda la dirección de entrega de ese pedido. | Distinguirla de la dirección general del cliente. |
| ¿En qué momento se cierra la edición? | Al entregar el paquete al transportista. | Determinar hasta cuándo se puede modificar directamente. |
| ¿Qué permite el sistema receptor? | Consulta del envío y actualización antes de la salida. | Probar la escritura autorizada y la lectura posterior. |
| ¿Qué decisión queda fuera de ambos sistemas? | Autorizar el sobrecosto de una entrega ya despachada. | Delimitar la función que falta y quién la operará. |

## Criterios de aceptación para la prueba

- [ ] El vendedor autorizado puede corregir la dirección de un pedido abierto y la impresión refleja el cambio.
- [ ] Cambiar un pedido conserva las direcciones de las entregas anteriores.
- [ ] Después de imprimir la etiqueta, el responsable puede identificar cuál debe invalidar y comprobar la reimpresión.
- [ ] El mismo intento repetido mantiene un solo efecto comercial, incluso si el receptor guardó el cambio y la respuesta se perdió.
- [ ] Si llegan dos versiones fuera de orden, la versión anterior no sobrescribe la vigente.
- [ ] Una cuenta de otra sucursal no puede cambiar la dirección, aunque conozca el folio.
- [ ] Una entrega despachada sigue la ruta de autorización y queda registro de la resolución.
- [ ] Si falla el proveedor, el equipo puede identificar los casos pendientes y conciliarlos antes de reintentar.

## ¿Qué pasa cuando se pierde la respuesta?

1. Identifica el pedido y la operación de cambio por separado. Un pedido puede tener varias correcciones válidas.
2. Al repetir la misma operación conserva el identificador previsto por el proveedor. Una corrección posterior requiere una referencia nueva.
3. Consulta el resultado cuando el servicio lo permita. Si no puedes confirmar qué sucedió y el proveedor carece de protección contra duplicados, deja la operación pendiente de conciliación antes de repetir un envío o un cobro.
4. Verifica el resultado en el sistema de destino. Revisa la etiqueta o el comprobante además del código de respuesta.

## Comparación de costos

Multiplica el gasto mensual por el número de meses. Suma la inversión inicial y los cambios adicionales de todo el periodo. Usa la misma moneda y alcance para ambas alternativas.

| Concepto | Integración | Aplicación propia |
| --- | --- | --- |
| Inversión inicial | Accesos, conector, mapeo y pruebas | Diseño, desarrollo, migración, pruebas y capacitación |
| Gasto mensual | API, consumo, soporte y conciliación | Infraestructura, licencias, respaldos y soporte |
| Cambios del periodo | Adaptaciones a nuevas versiones del proveedor | Mantenimiento, reglas e integraciones que siguen activas |

Incluye el costo interno de corregir fallas y las licencias que conservarás. Compara qué sucede con un plazo corto y uno largo. Registra aparte las obligaciones que ninguna de las dos propuestas cubre.

## Registro de la decisión

- Proceso y responsable del pedido de prueba
- Función existente que se puede configurar
- Datos que deben viajar entre sistemas y plazo máximo
- Regla que requiere una aprobación y quién decide
- Evidencia del resultado y errores pendientes
- Costo por alternativa, alcance y supuestos
- Procedimiento para recuperar cambios y detener la prueba

## Referencias

- [EInvoice México de LF2G](https://lf2g.com/proyectos/einvoice-mexico). La API intermedia se validó localmente con un simulador. La aceptación del proveedor real requiere una prueba adicional.
- [Microsoft sobre reintentos de operaciones](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry)
- [Stripe sobre solicitudes idempotentes](https://docs.stripe.com/api/idempotent_requests)
- [OWASP sobre permisos por registro en una API](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)
- [Integraciones y automatización en LF2G](https://lf2g.com/servicios/integraciones-y-automatizacion)
