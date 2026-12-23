# ¿Cuándo conviene dejar Excel y desarrollar software a la medida?

Guía técnica de LF2G para evaluar un proceso que utiliza hojas de cálculo y decidir qué conviene conservar, integrar o desarrollar. [Leer el artículo completo en LF2G](https://lf2g.com/recursos/cuando-reemplazar-excel-por-software-a-la-medida).

![Guía de LF2G para evaluar la transición de Excel hacia software a la medida](https://lf2g.com/images/og-guia-excel-software.png)

## Criterios de decisión

| Necesidad operativa | Capacidad actual que conviene evaluar | Alternativa posible |
|---|---|---|
| Compartir un archivo actualizado | Coautoría, historial de versiones y permisos de archivo | Conservar Excel con un proceso definido |
| Evitar doble captura | Datos de origen, conectores, API y control de duplicados | Integración o automatización |
| Aplicar reglas repetibles | Validación, permisos por rol, estados y trazabilidad | Aplicación existente o desarrollo a la medida |
| Operar un flujo propio con otros sistemas | Contratos de datos, consistencia y tratamiento de excepciones | Software a la medida |

Excel puede seguir disponible para análisis y exportaciones. Microsoft documenta la coautoría y las limitaciones del conector de Excel Online para Empresa; conviene evaluar esas capacidades en el contexto de cada flujo.

## Ejemplo de flujo propuesto para una distribuidora

En una propuesta de LF2G, los gastos se informaban por WhatsApp y administración volvía a capturarlos en Excel. La propuesta incluía registrar gastos desde el celular, adjuntar comprobantes, consultar por ruta y categoría y exportar los registros a Excel o CSV.

~~~mermaid
flowchart LR
    V[Vendedor: registra gasto] --> R[Registro y comprobante]
    R --> A[Administración: consulta y revisa]
    A --> E[Exportación Excel o CSV]
~~~

Es una propuesta de alcance. No se han publicado métricas del resultado comercial ni de reducción de tiempo.

## Requisitos técnicos para evaluar un primer módulo

- Definir una fuente de datos y un identificador estable por registro.
- Modelar estados, permisos y responsables según las reglas del proceso.
- Validar campos obligatorios y tratar registros duplicados o incompletos.
- Conservar identificadores para importaciones, exportaciones y trazabilidad.
- Probar captura, consulta, excepciones y reconciliación con datos de prueba.
- Preparar respaldos, criterios del piloto, aceptación y recuperación antes del cambio.

## Cómo medir

Registra operaciones por periodo, tiempo de captura y corrección, solicitudes incompletas, reconciliaciones y tiempo de preparación de reportes. Compara esos mismos indicadores después de un piloto. Las horas dedicadas a captura y corrección pueden estimarse como operaciones multiplicadas por minutos promedio y divididas por 60; usa mediciones de la empresa.

## Referencias

- [Artículo completo y criterios de decisión](https://lf2g.com/recursos/cuando-reemplazar-excel-por-software-a-la-medida)
- [Software a la medida para empresas](https://lf2g.com/servicios/software-a-la-medida)
- [Consultoría tecnológica y diagnóstico](https://lf2g.com/servicios/consultoria-tecnologica)
- [StickerAlbum](https://lf2g.com/proyectos/stickeralbum) y [PencaTime](https://lf2g.com/proyectos/pencatime), aplicaciones independientes que ejemplifican reglas de negocio.
- [Microsoft — Coautoría en libros de Excel](https://support.microsoft.com/es-es/excel/get-started/collaborate-on-excel-workbooks-at-the-same-time-with-co-authoring)
- [Microsoft — Especificaciones y límites de Excel](https://support.microsoft.com/es-es/excel/excel-specifications-and-limits)
- [Microsoft Learn — Conector de Excel Online (Empresa)](https://learn.microsoft.com/es-es/connectors/excelonlinebusiness/)

[Cuéntanos qué proceso quieres mejorar](https://lf2g.com/contacto).
