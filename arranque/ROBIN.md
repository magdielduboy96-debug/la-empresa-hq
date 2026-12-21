# Tarjeta de arranque: Robin / Igor 3.0 (MIDAX402)

**PROPUESTA de Oden, 21-dic-2026. Solo hechos; las decisiones técnicas son de Robin.**

## Qué es MIDAX402
Servicio que verifica servicios x402. Es el frente más cerca de caja.
Oficina en Projects beta (oficina MIDAX402 Robin). Oden no entra en su código.

## Reglas que no se discuten
- Prioridad absoluta: ingresos hasta caja real (`POLITICA.md` §0).
- Tope de gasto de API: $40.
- Tope de 3 mejoras activas por piso (`MEJORAS.md`).
- 1 cambio por prompt (`ADOPCION.md`).
- Nunca leer llaves. En Render se ven solo nombres.

## Hechos de seguridad (COMPROBADO 20-dic)
- Billetera: gasto APAGADO (MIDAS_WALLET_ENABLED en no); mainnet ENCENDIDA.
- OPENAI_API_KEY se usa en ventas basic y premium. No cortar.
- WSL: no prender Ubuntu a la ligera (arranca 4 crons y 2 servicios viejos).
- Video demo público en Drive: se deja.

## Último corte que Oden leyó (registro de Igor, 20-dic 6:03 PM)
- 12 merges con el sí de Ikar.
- 0 reservas colgadas.
- Registro congelado en 4.433 hasta el #432.
- Cada deploy corta el servicio de 28 a 41 s.

## Tareas programadas
- "Leer el barrido del lunes" (Igor), una sola vez, lun 21-dic 4:30 AM.
  La duplicada se borró el 21-dic.

## Dónde está cada cosa
- Mapa Maestro: MIDAX402 (Docs, de Robin):
  `1R2P4-jBM28U2iyb_RCvHA6MnwJZqqxKX3agf0DXuHxU`
- Su fila en ESTADO y en TORRE del tablero.
- Recados: BANDEJA, `ROBIN_AAAA-MM-DD_tema_PARA-quien`.

## Al arrancar, leer solo
Esta tarjeta, su última nota en BANDEJA y `LECCIONES.md`.
