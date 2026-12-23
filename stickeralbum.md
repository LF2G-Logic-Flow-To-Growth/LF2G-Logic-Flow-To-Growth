# StickerAlbum — gestión de colecciones e intercambios

StickerAlbum (anteriormente StickerBook) es una aplicación web para registrar el progreso de álbumes de estampas y encontrar coincidencias de intercambio entre coleccionistas.

![Ejemplo conceptual de coincidencias entre dos álbumes de estampas](https://lf2g.com/images/og-stickeralbum.png)

## Problema y solución

Cada coleccionista necesita saber qué estampas tiene, cuáles le faltan y cuántas copias repetidas puede ofrecer. La aplicación guarda estos datos por álbum y sección. Al seleccionar un contacto, compara las repetidas disponibles con las faltantes de la otra persona en ambos sentidos.

## Arquitectura

```mermaid
flowchart LR
    A["Coleccionista A"] --> B["Progreso por álbum"]
    C["Coleccionista B"] --> D["Progreso por álbum"]
    B --> E["Comparación de faltantes y repetidas"]
    D --> E
    E --> F["Coincidencias seleccionadas"]
    F --> G["Confirmación y actualización de registros"]
```

La solución se organiza en capas Domain, Application, Infrastructure y Web. Utiliza .NET 10, Blazor Server, C#, Entity Framework Core y SQL Server. El acceso se gestiona con ASP.NET Core Identity. El proyecto también incluye:

- Registro de estampas y cantidades de copias repetidas por sección.
- Gestión de conexiones e invitaciones, con comparación entre contactos.
- Confirmación de intercambios con validación de permisos, disponibilidad y actualización transaccional de ambos registros.
- Exportación de faltantes en PDF mediante QuestPDF y funcionalidades de respaldo de progreso.
- Catálogo público y páginas de álbum con metadatos específicos.

## Validación documentada

El registro técnico del 10 de septiembre de 2026 documenta una suite Release con 336 pruebas aprobadas, cero fallos y cero omisiones, incluidas pruebas HTTP, SQL Server LocalDB aislado y autenticación externa simulada. Ese resultado corresponde a la versión evaluada históricamente. La portada pública respondió HTTP 200 el 23 de diciembre de 2026.

El caso describe la arquitectura y funciones implementadas, sin publicar datos de coleccionistas ni cifras de adopción.

[Ver el caso completo en LF2G](https://lf2g.com/proyectos/stickeralbum) · [Abrir StickerAlbum](https://stickeralbum.net/) · [Software a la medida de LF2G](https://lf2g.com/servicios/software-a-la-medida)

