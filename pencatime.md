# PencaTime — torneos de pronósticos y clasificación

Aplicación web para organizar torneos recreativos de pronósticos de fútbol, gestionar participantes, cerrar predicciones según reglas y calcular puntos a partir de resultados oficiales.

![Ejemplo hipotético de un pronóstico exacto y su puntuación predeterminada](https://lf2g.com/images/og-pencatime.png)

## Problema y solución

Un torneo requiere gestionar fases, grupos, equipos, partidos, participantes y reglas bajo las mismas condiciones. PencaTime concentra estos datos y automatiza el cierre de pronósticos, la evaluación de marcadores y la clasificación.

## Arquitectura

```mermaid
flowchart LR
    A["Configuración del torneo"] --> B["Participantes y pronósticos"]
    B --> C["Cierre de predicciones"]
    D["Resultado oficial"] --> E["Servicio de puntuación"]
    C --> E
    E --> F["Recálculo de clasificación"]
```

La solución utiliza .NET 10, C#, Blazor Server, Clean Architecture con CQRS, Entity Framework Core y SQL Server. Las reglas de negocio se separan de la presentación mediante servicios y manejadores de comandos y consultas.

- El servicio de cierre consulta la configuración y el horario del partido.
- El calculador compara los marcadores y aplica reglas de puntuación por prioridad.
- El recálculo agrega los puntos de los participantes.
- La autorización diferencia los organizadores responsables de un torneo y los participantes.

## Ejemplo de puntuación

| Resultado del pronóstico | Puntos predeterminados |
|---|---:|
| Marcador exacto | 10 |
| Ganador y un marcador exacto | 6 |
| Empate correcto con otro marcador | 4 |
| Ganador correcto sin marcador exacto | 4 |
| Un marcador exacto con resultado incorrecto | 1 |
| Pronóstico incorrecto | 0 |

Las reglas son configurables por torneo. Son ejemplos de lógica implementada, no datos de usuarios.

## Validación documentada

Una ejecución local del 23 de diciembre de 2026 aprobó 50 pruebas seleccionadas de cálculo de puntos, recálculo de clasificación, consultas de clasificación y transición del estado de partidos. La portada pública respondió HTTP 200 en la misma fecha. Estos resultados acreditan validación técnica y disponibilidad pública en el momento de la comprobación.

[Ver el caso completo en LF2G](https://lf2g.com/proyectos/pencatime) · [Abrir PencaTime](https://pencatime.premiumasp.net/) · [Software a la medida de LF2G](https://lf2g.com/servicios/software-a-la-medida)

