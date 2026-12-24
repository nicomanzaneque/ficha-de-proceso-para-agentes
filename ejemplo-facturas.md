# Ejemplo: facturas recibidas de proveedores

> Es un proceso de NMC, contado con lo que ya tenemos publicado. Donde pone **(recomendación)** es lo que yo añadiría si empiezas de cero, no una descripción de lo que hacemos. No hay datos de proveedores ni importes.

Teníamos un flujo automático que recogía las facturas del correo, las apuntaba y avisaba a la gestoría. Había dos copias del mismo flujo. Acabamos con filas duplicadas y correos repetidos, y lo eliminamos. Esta ficha es lo que escribimos después.

- **Proceso:** facturas recibidas de proveedores, del correo a la gestoría
- **Responsable:** aquí va un puesto, nunca «el equipo» **(recomendación)**

## 1. Principio y final

- **Qué lo pone en marcha:** llega un correo con una factura en PDF.
- **Qué existe cuando ha terminado:** la factura está registrada una sola vez y la gestoría tiene el original.
- **Cómo se comprueba:** se mira el correo enviado y su adjunto. Que esté registrada no demuestra que la gestoría la tenga.

## 2. Qué dato manda

| Dato | Dónde está el bueno | Si otro sistema dice otra cosa |
|---|---|---|
| Registro de facturas | Un solo registro | El anterior queda como histórico y no recibe altas |
| Documento | El PDF original | Un recibo o un aviso de cobro del banco no son una factura |
| Si está pagada | El banco | Manda el banco, aunque el correo diga otra cosa |

- **Dos facturas son la misma** cuando coinciden número, total y moneda. Si el número es muy corto, también se mira el proveedor.

## 3. Decisiones

| Decisión | Quién decide | Con qué dato | Hasta dónde | A quién sube |
|---|---|---|---|---|
| Con qué pago se relaciona | Una regla | El movimiento del banco que coincide | Solo si hay uno | Con varios posibles, a una persona |
| Pagar | Una persona, siempre | La factura y el banco | El agente no mueve dinero | No se delega |

## 4. Pasos

| Paso | Regla fija, agente o persona | Por qué |
|---|---|---|
| Leer el PDF y proponer los datos | Agente | Cada proveedor tiene su formato |
| Buscar duplicados | Regla fija | No queremos interpretación |
| Apuntar en el registro | Regla fija | No queremos interpretación |
| Enviar a la gestoría | Regla fija | El destinatario es siempre el mismo y ese envío se aprobó |
| Pagar | Persona | No se puede deshacer |

## 5. Cuándo se para

| Si pasa esto | Qué hace | A quién avisa |
|---|---|---|
| Falta un dato **(recomendación)** | Lo deja vacío, no lo completa | Al responsable |
| Mismo número con otro total **(recomendación)** | Guarda los dos y pregunta cuál vale | Al responsable |
| Llega la misma factura otra vez | No la apunta ni la envía de nuevo | No hace falta |
| No se sabe si un envío llegó a salir | Primero lo comprueba y después se decide si se repite | Al responsable **(recomendación)** |

## 6. Permisos del agente

- **Lo hace solo:** leer el correo y etiquetarlo. Archiva, nunca borra.
- **Excepción aprobada:** enviar facturas recibidas a la gestoría. No le autoriza a escribir a nadie más.
- **No lo hace nunca:** pagar o mover dinero. En el banco solo puede consultar.

## 7. Prueba **(recomendación)**

Los diez casos de [casos-de-prueba.csv](casos-de-prueba.csv). Al principio una persona revisa todos los documentos, también los que parecen correctos.

## Cambios

| Fecha | Qué cambió | Por qué |
|---|---|---|
| 22-dic-2026 | La comprobación acepta la marca del proveedor además de la razón social | Se retuvo una factura válida que llevaba la marca arriba y la razón social solo en el pie |
