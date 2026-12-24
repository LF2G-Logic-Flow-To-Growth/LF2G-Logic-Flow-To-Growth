# Cómo sincronizar un pedido entre ventas y almacén

[Probar la demostración interactiva de LF2G](https://lf2g.com/recursos/demo-integracion-ventas-almacen)

El pedido PV-2846 tiene una etiqueta impresa. Ventas corrige el destino y almacén guarda la modificación. ¿Qué ocurre si la respuesta se pierde y ventas repite la solicitud?

Esta demostración educativa utiliza datos ficticios. Todo el recorrido se simula en el navegador. La impresión cambia la etiqueta en pantalla. El ejercicio no llama a una paquetería ni a un sistema de pedidos.

## Prueba manual

1. Abre el simulador y anota la dirección del local A.
2. Elige el local B. Activa la pérdida de confirmación y envía el cambio.
3. Comprueba que el almacén retiene el envío. La etiqueta A debe quedar cancelada.
4. Reintenta el mismo cambio y revisa el historial. Debe haber una sola modificación aplicada.
5. Imprime la etiqueta corregida. La dirección del local B debe coincidir con el registro del almacén.
6. Reinicia, elige la bodega, simula la pérdida de confirmación y consulta el resultado antes de reintentar. Verifica que se conserva el segundo destino.

## Qué representa cada identificador

| Dato | Qué identifica | Qué debe conservarse |
| --- | --- | --- |
| PV-2846 | Pedido | El mismo folio durante todo el recorrido. |
| CAM-17 | Corrección de dirección | La misma referencia al reintentar esa corrección. Una solicitud distinta necesita una clave nueva. |
| Etiquetas A y B | Versiones de la impresión | La anterior deja de ser válida al modificarse el destino. |

## Ejemplo ejecutable en Node.js

Copia este bloque en pedido.mjs y ejecuta node pedido.mjs. Usa únicamente la biblioteca estándar. El ejemplo representa un receptor en memoria, sin concurrencia ni persistencia.

~~~js
import assert from 'node:assert/strict';

const pedido = { folio: 'PV-2846', destino: 'Local A', etiqueta: 'A', cambios: 0 };
const operaciones = new Map();

function corregir(folio, referencia, destino) {
  if (folio !== pedido.folio) throw new Error('Pedido desconocido');
  const anterior = operaciones.get(referencia);
  if (anterior) {
    if (anterior.destino !== destino) throw new Error('Referencia reutilizada con otro destino');
    return anterior;
  }
  pedido.destino = destino;
  pedido.etiqueta = null;
  pedido.cambios += 1;
  const resultado = { folio, referencia, destino, version: pedido.cambios };
  operaciones.set(referencia, resultado);
  return resultado;
}

// El receptor guarda la corrección, pero ventas pierde la respuesta.
corregir('PV-2846', 'CAM-17', 'Local B');
assert.equal(pedido.etiqueta, null);
const respuesta = corregir('PV-2846', 'CAM-17', 'Local B');
assert.equal(respuesta.version, 1);
assert.equal(pedido.cambios, 1);
assert.throws(() => corregir('PV-2846', 'CAM-17', 'Bodega'), /reutilizada/);
assert.equal(pedido.destino, 'Local B');

// Una corrección posterior sí lleva una referencia diferente.
corregir('PV-2846', 'CAM-18', 'Bodega');
assert.equal(pedido.cambios, 2);
corregir('PV-2846', 'CAM-17', 'Local B');
assert.equal(pedido.destino, 'Bodega');
assert.equal(pedido.cambios, 2);
console.log('Prueba completada', pedido);
~~~

## Qué validar antes de usarlo en una empresa

- Verificar la identidad, el permiso por pedido y la sucursal antes de entregar cualquier respuesta, incluso una guardada.
- Registrar el cambio y la referencia en una transacción duradera. Acordar la vigencia de las referencias y tratar los intentos simultáneos.
- Comprobar la versión del pedido antes de aceptar cambios tardíos. Consultar el estado vigente antes de imprimir una etiqueta con una respuesta histórica.
- Revisar qué ocurre cuando una impresora se desconecta o cuando el transportista ya recibió el paquete. Acordar quién retira la etiqueta anterior y cómo autorizar un desvío.
- Si el proveedor no admite solicitudes repetidas de forma segura, conciliar el resultado antes de volver a enviar.

## Para profundizar

- [Comparador de costos de integración y desarrollo a la medida](https://lf2g.com/recursos/cuando-integrar-sistemas-o-desarrollar-una-aplicacion#costos)
- [EInvoice México y su validación local con un simulador](https://lf2g.com/proyectos/einvoice-mexico)
- [Microsoft sobre políticas de reintento](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry)
- [Ejemplo de idempotencia documentado por Stripe](https://docs.stripe.com/api/idempotent_requests)
- [Integración de sistemas en LF2G](https://lf2g.com/servicios/integraciones-y-automatizacion)
