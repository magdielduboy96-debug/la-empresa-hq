# caja/: una sola hoja para los 2 números diarios

Hoja única para los 3 frentes: CORE, GTA 6 (01_FABRICA) y MIDAX402. No hay una hoja por frente.
- Molde: `envios_ingresos.csv`, con una fila por pieza.
- Protocolo de la Fábrica (columnas, chequeo M-15, revisión de los lunes): `../ENVIOS_E_INGRESOS.md`.

## Los 2 números diarios por frente

| Frente | Número 1 (esfuerzo) | Número 2 (caja) |
| --- | --- | --- |
| CORE / GTA 6 | Clips enviados hoy, con enlace en menos de 30 min y M-15 OK | Vistas aprobadas acumuladas del mes |
| MIDAX402 | Acciones de distribución hechas hoy: ficha, listado, post o mensaje (ver `../distribucion-midax402/`) | Pagos recibidos hoy (cantidad y USDC), según el registro público o el panel |

Cómo se llena una fila de MIDAX402:
- Frente = MIDAX402.
- Pieza = la acción (por ejemplo, "Show HN") o el pago (por ejemplo, "venta verify").
- Campaña o producto = el canal o el endpoint.
- Las columnas "¿Menos de 30 min?" y "Chequeo M-15" se dejan vacías, porque solo valen para clips.

Se reporta en la nota de las 7:00 PM con una línea por frente:
`CAJA [frente]: número 1 = N · número 2 = N · $ ganado mes N · $ cobrado mes N`

Nota: esta hoja amplía la de `ENVIOS_E_INGRESOS.md` a MIDAX402 por pedido de Ikar (21-dic, 1:13 AM). No es un formato nuevo, así que no rompe el congelamiento.
