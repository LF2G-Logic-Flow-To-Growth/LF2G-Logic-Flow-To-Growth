# Cómo publicar una página web hecha con IA

[Guía de LF2G para publicar tu página y comprobar qué solicitudes llegan a tu negocio](https://lf2g.com/recursos/como-publicar-una-pagina-web-hecha-con-ia)

¿Quién recibe una cotización cuando el visitante toca Enviar? Usa esta lista para revisar el recorrido con tu equipo antes de anunciar el sitio.

## ¿Dónde conviene alojar la página?

| Lo que tienes | Qué debes revisar | Prueba de aceptación |
| --- | --- | --- |
| Un diseño en un constructor web | Dominio, renovación del plan y acceso a los contactos. | Exporta una solicitud de prueba desde una cuenta del negocio. |
| HTML, CSS y JavaScript | Alojamiento estático y un servicio que procese el formulario. | Abre la dirección pública en tu celular y confirma la recepción en el buzón. |
| Un portal conectado a pedidos o pagos | Servidor, permisos, credenciales, copias de respaldo y registro de errores. | Usa dos cuentas de prueba y confirma que cada una ve solo sus pedidos. |

## Lista de verificación antes de publicar

- [ ] El negocio controla el dominio, la renovación y la recuperación de acceso.
- [ ] Se guardó la configuración DNS y se verificó que el correo sigue funcionando tras el cambio.
- [ ] Con y sin www se llega a la dirección preferida por HTTPS. Los enlaces anteriores llevan a su destino.
- [ ] Se puede recuperar una versión anterior y restaurar los datos necesarios.
- [ ] El formulario funciona con teclado y en móvil. El servidor valida los datos, limita abusos y mantiene las claves fuera del navegador.
- [ ] El responsable sabe qué hacer si falla la entrega y cómo identificar una solicitud duplicada.
- [ ] Se revisaron los datos solicitados, el aviso de privacidad y las opciones de consentimiento.

## Prueba de extremo a extremo

Al renovar LF2G enviamos una solicitud técnica, revisamos el registro de envío del servidor y abrimos el buzón de destino. Para repetir la prueba, usa datos ficticios y una referencia que el equipo pueda excluir del seguimiento comercial.

| Acción | Evidencia | Qué permite afirmar |
| --- | --- | --- |
| Enviar una consulta válida | Confirmación del servidor y registro de la prueba | La aplicación aceptó esa solicitud. |
| Abrir el buzón de destino | Contenido, hora y datos de prueba | La persona responsable recibió el mensaje. |
| Pulsar el botón de WhatsApp | Evento de clic con consentimiento y apertura del canal | El visitante abrió el enlace. Revisa aparte si escribió. |
| Revisar el caso con ventas | Datos disponibles, responsable y siguiente paso | El equipo puede decidir si prepara una cotización. |

El [prototipo solar de LF2G](https://lf2g.com/proyectos/prototipo-solar) permite recorrer un ejemplo con confirmación simulada. También puedes [probar preguntas condicionales para tres sectores](https://lf2g.com/recursos/como-disenar-un-formulario-inteligente-de-cotizacion).

## Seguimiento de SEO, analítica y búsqueda con IA

- [ ] Verifica título, URL canónica, encabezado, enlaces internos y sitemap.
- [ ] Inspecciona la URL en Search Console y revisa Bing Webmaster Tools. Registra por separado descubrimiento, rastreo e indexación.
- [ ] Comprueba que el alojamiento y sus filtros permitan el acceso de los buscadores previstos. En LF2G encontramos respuestas 403 del alojamiento aunque robots.txt permitía el rastreo.
- [ ] Revisa si las respuestas de IA citan la URL correcta. Registra la pregunta, fecha, herramienta y enlace citado.
- [ ] En Analytics distingue el clic de contacto del envío confirmado. Evita enviar datos personales y texto libre del formulario a la analítica.
- [ ] Al mes, compara consultas de búsqueda, visitas y solicitudes que el equipo pudo cotizar. Excluye pruebas y duplicados. Con poco volumen, revisa cada caso antes de interpretar porcentajes.

## Referencias

- [Google Search Central sobre Search Console y Analytics](https://developers.google.com/search/docs/monitor-debug/google-analytics-search-console/)
- [Rastreadores de OpenAI](https://developers.openai.com/api/docs/bots)
- [Formularios accesibles de W3C](https://www.w3.org/WAI/tutorials/forms/)
- [Diseño y desarrollo de sitios web en LF2G](https://lf2g.com/servicios#sitios-web)
