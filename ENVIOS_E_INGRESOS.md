# ENVÍOS + INGRESOS: el último tramo hasta la caja (01_FABRICA)

**Aprobado para construir por Ikar, 21-dic-2026, 12:55 AM (Chicago). Primera versión.**
Por qué existe: la auditoría 360° encontró que nadie es dueño del tramo publicar → enviar → cobrar. Esta hoja es ese tramo.
Reglas congeladas hasta el primer pago real (Ikar, 21-dic): no se agregan columnas ni formatos nuevos a esta hoja sin su sí.

## Dónde vive
Molde en `caja/envios_ingresos.csv` (sirve también para MIDAX402, ver `caja/README.md`). Una sola hoja de cálculo en Drive, con una fila por clip enviado. La crea Ikar o el dueño de la caja con las columnas de abajo; esta página es el molde. Este archivo no guarda datos reales: los datos van en la hoja.

## Columnas (en este orden)

| # | Columna | Qué se escribe | Ejemplo |
| --- | --- | --- | --- |
| A | Fecha | Día de la subida (Chicago). | 21-dic-2026 |
| B | Frente | CORE o GTA 6. | GTA 6 |
| C | Cuenta | La cuenta donde se publicó. | @mac.playing |
| D | Clip | Nombre o id interno del clip. | gta6_arthur_0142 |
| E | Campaña | Nombre exacto de la campaña en Content Rewards. **Una sola.** | ArthurTV |
| F | Hora de subida | Hora en que el post quedó público. | 10:05 AM |
| G | Hora de envío del enlace | Hora en que el enlace se mandó a la campaña. | 10:21 AM |
| H | ¿Menos de 30 min? | SÍ o NO (G menos F). | SÍ |
| I | Chequeo M-15 | OK o FALLA (ver lista abajo). Si falla, no se envía. | OK |
| J | Estado | Enviado / Aprobado / Rechazado / Cobrado. | Aprobado |
| K | Vistas aprobadas | Las que cuenta la campaña, no las de TikTok. | 14.300 |
| L | $ ganado | Lo que la campaña muestra para ese clip. | $19.31 |
| M | $ cobrado | Lo que de verdad llegó, y cuándo. | $19.31 (8-ene) |
| N | Motivo de rechazo | Texto corto si J = Rechazado. | Falta #ad |

## Chequeo M-15 antes de cada envío (5 preguntas, todas SÍ)
1. ¿La campaña sigue abierta y con saldo hoy?
2. ¿Este clip va a una sola campaña y nunca se mandó a otra?
3. ¿Lleva el aviso pedido por la campaña (#ad o el que diga su brief), dentro del video o en el texto, y el interruptor de contenido comercial de TikTok?
4. ¿Sin música comercial añadida y sin cinemáticas sueltas de GTA ni filtraciones?
5. ¿Cumple el brief de la campaña: duración, formato y mínimo de vistas?

## Los 2 números diarios de caja
Se reportan cada día en la nota de las 7:00 PM, una sola línea por frente:
1. **Clips enviados hoy** (filas con fecha de hoy y H = SÍ).
2. **Vistas aprobadas acumuladas del mes** (suma de K del mes).

Formato: `CAJA [frente]: enviados hoy N · aprobadas mes N · $ ganado mes N · $ cobrado mes N`

## Revisión semanal (lunes)
Cada lunes, antes de producir, el dueño de la caja revisa cada campaña activa:

| Campaña | ¿Abierta? | ¿Con saldo? | Tarifa por 1.000 | Mínimo de vistas por clip | Decisión (seguir / pausar) |
| --- | --- | --- | --- | --- | --- |

Si una campaña está pausada o sin saldo, esa semana no se produce para ella.

## Dueño
**Por decidir (Ikar).** Hasta que lo nombre, la hoja la llena quien da el clic de publicar.
Oden lee la hoja y copia los 2 números al tablero. No la edita.
