# Prototipo de captura guiada para proyectos de energía solar

Caso de diseño y desarrollo de una experiencia web para estructurar solicitudes iniciales de proyectos solares mediante preguntas condicionales, un resumen editable y validación de datos.

![Dos recorridos de la captura solar: ahorro con respaldo y servicio técnico de una instalación existente](https://lf2g.com/images/og-prototipo-solar.png)

## Problema de diseño

Un visitante puede buscar reducir su recibo, añadir respaldo durante apagones o revisar un sistema que ya existe. Cada objetivo requiere información diferente. El prototipo explora cómo preguntar por el inmueble, los objetivos, el consumo y las características de la instalación sin exigir todos los datos desde el inicio.

## Arquitectura del prototipo

```mermaid
flowchart LR
    A["Tipo de inmueble y objetivos"] --> B{"Situación"}
    B -->|"Ahorro"| C["Ubicación, consumo y área"]
    B -->|"Respaldo"| D["Datos de consumo y equipos críticos"]
    B -->|"Falla de sistema existente"| E["Sistema existente y ubicación"]
    C --> F["Resumen editable"]
    D --> F
    E --> F
    F --> G["Validación y confirmación simulada"]
```

La aplicación utiliza HTML, CSS y JavaScript. El motor de flujo mantiene las respuestas en memoria de la pestaña y determina qué preguntas aplican a cada combinación. La interfaz permite editar respuestas, recalcular el resumen, seleccionar localmente un recibo e indicar información pendiente.

Los módulos separan el estado, la navegación y las reglas de validación de la presentación. El diseño es adaptable a móvil y permite recorrer las preguntas con teclado.

## Validación

El 23 de diciembre de 2026 se ejecutaron 10 pruebas de lógica en Node.js, con 10 aprobadas y cero fallos. Las comprobaciones cubren:

- Rutas residenciales, objetivos combinados y selección de servicio técnico.
- Consistencia de las respuestas y eliminación de campos que dejaron de aplicar tras editar.
- Información de consumo desconocida, selección de recibo y validación de datos manuales.
- Validación de contacto, consentimiento y condiciones de ampliación del sistema.

La demostración pública respondió HTTP 200 el mismo día.

## Estado y alcance

El prototipo utiliza una identidad ilustrativa denominada Solia. Permite explorar y validar el recorrido; las respuestas y archivos permanecen en la memoria de la pestaña y se pierden al cerrar o recargar. La confirmación de envío es simulada. La versión comercial, la integración con sistemas de seguimiento de solicitudes y las evaluaciones técnicas de un proyecto solar requieren una definición posterior.

[Ver el caso completo en LF2G](https://lf2g.com/proyectos/prototipo-solar) · [Abrir demostración](https://solia-explorador-solar.foluis.chatgpt.site/) · [Diseño de landing pages](https://lf2g.com/servicios/diseno-de-landing-pages)

