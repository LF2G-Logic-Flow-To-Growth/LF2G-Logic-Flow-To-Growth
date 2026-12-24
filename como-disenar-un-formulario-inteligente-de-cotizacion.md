# Cómo diseñar un formulario inteligente de cotización

[Guía de LF2G con un ejemplo interactivo](https://lf2g.com/recursos/como-disenar-un-formulario-inteligente-de-cotizacion)

Para adaptar un formulario a cualquier flujo de cotización, reconstruye una solicitud reciente. ¿Qué tuvo que averiguar ventas antes de calcular el precio, consultar a ingeniería o derivar la solicitud a servicio? Convierte esas decisiones en reglas que puedas probar.

## Matriz de preguntas y decisiones

| Solicitud | Pregunta que abre la ruta | Si falta el dato | Responsable y siguiente paso |
| --- | --- | --- | --- |
| Transporte refrigerado | ¿En qué rango de temperatura debe viajar la mercancía? | Pedir la ficha de manejo o confirmar el rango. | Logística comprueba la disponibilidad de una unidad adecuada. |
| Reposición de una pieza | ¿Cuál es la referencia anterior y qué cambió? | Ofrecer una búsqueda del pedido anterior. | Ventas recupera la especificación y pide revisión técnica si cambió. |
| Instalación solar con respaldo | ¿Qué equipos deben funcionar durante un apagón y por cuánto tiempo? | Marcar las necesidades de respaldo por confirmar. | Ingeniería revisa el consumo y las cargas prioritarias. |
| Falla en una instalación solar | ¿Qué problema observas en el sistema? | Ofrecer contacto con servicio. | Soporte revisa el incidente antes de decidir si procede cotizar. |

Las reglas son ejemplos para adaptar con el equipo responsable. En el [prototipo solar de LF2G](https://lf2g.com/proyectos/prototipo-solar) se puede recorrer la captura y revisar el resumen. La confirmación es simulada. El prototipo no emite precios ni remite solicitudes reales a ventas.

## Del formulario a la bandeja de trabajo

1. Define qué datos son comunes y qué campos dependen de una respuesta. Distingue un dato pendiente de uno que no aplica.
2. Al cambiar una respuesta, vuelve a calcular la ruta. Excluye del resumen y del envío los valores que pertenecían únicamente a la ruta anterior.
3. Permite revisar y corregir las respuestas antes de enviar. Explica por qué necesitas cada documento y ofrece una alternativa cuando pueda entregarse después.
4. Valida en el servidor la ruta activa y sus campos obligatorios. Crea una referencia de solicitud y úsala para evitar duplicados al reintentar el envío al CRM.
5. Registra quién debe continuar, qué falta y cómo contactar al solicitante. Distingue la recepción de la solicitud de la aprobación de una cotización.

## Pruebas antes de publicar

- Cambia de carga refrigerada a seca. La temperatura deja de ser obligatoria y se excluye del resumen y del envío.
- Repite un pedido sin el folio. Comprueba que el equipo puede localizar la referencia por otra vía.
- Pasa de una instalación nueva a un reporte de falla. Verifica el destino y los campos que recibe servicio.
- Recorre el formulario con teclado y desde un teléfono. Corrige una respuesta y confirma que se conservan los datos que todavía aplican.
- Simula una respuesta tardía del CRM y repite la operación con la misma referencia. Comprueba que queda una sola solicitud.

Para evaluar el piloto, registra cuántas solicitudes requieren volver a contactar al cliente por un dato omitido y cuánto tarda el equipo en asignar el siguiente paso. Compara solicitudes similares antes y después del cambio.

## Referencias

- [W3C WAI: formularios de varios pasos](https://www.w3.org/WAI/tutorials/forms/multi-page/)
- [GOV.UK Design System: revisar las respuestas](https://design-system.service.gov.uk/patterns/check-answers/)
- [Integraciones y automatización en LF2G](https://lf2g.com/servicios/integraciones-y-automatizacion)
