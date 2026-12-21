# SEÑAL Y TRASPASO: un solo formato

Pedido de Ikar, 20-dic-2026, 10:23 PM (Chicago). Costo: 0 USD.

## Para qué sirve

Que BANDEJA sea la única puerta de entrada entre asientos, y que Ikar solo apruebe en el triaje, sin volver a explicar el contexto de un asiento a otro.

## El formato

Toda señal que pasa de un asiento a otro lleva estos 6 campos, siempre en este orden:

```
SEÑAL
Origen:        (asiento que la levanta, fecha y hora de Chicago)
Tipo:          bug / mejora / campaña / seguridad
Estado:        triaje / aceptada / en curso / hecha / descartada
Evidencia:     (enlace o nombre exacto del archivo; COMPROBADO o NO CONSTA)
Asiento dueño: (quién la resuelve)
Próximo paso:  (una sola acción, con quién la hace)
```

## Reglas

1. **Una señal, un tema.** Si hay dos temas, son dos señales.
2. **Entra por BANDEJA.** Nombre del archivo: `ASIENTO_AAAA-MM-DD_tema-corto_PARA-Destino` (ver `plantilla-oficina/NOMBRES_BANDEJA.md`).
3. **Toda señal nace en `triaje`.** Solo Ikar la pasa a `aceptada` o a `descartada`. Ese es su único clic.
4. **Después del triaje, el dueño la mueve:** `en curso` y luego `hecha`. No vuelve a pasar por Ikar, salvo que toque publicar, pagar, desplegar o enviar.
5. **Sin evidencia no hay señal.** Si no hay enlace ni archivo, el campo dice NO CONSTA y el próximo paso es conseguirla.
6. **Sin secretos.** Una señal de tipo `seguridad` dice solo el nombre y el estado (ENCENDIDO o APAGADO), nunca el valor.
7. **El traspaso se entiende solo.** Quien la recibe no debería tener que preguntar nada para empezar.
8. **El cambio de estado se anota encima,** en el mismo archivo, con fecha y hora. No se abre un archivo nuevo por cada cambio.

## Qué significa cada tipo

| Tipo | Cuándo se usa |
| --- | --- |
| bug | Algo que funcionaba y dejó de funcionar, o da un resultado equivocado. |
| mejora | Algo que funciona y puede funcionar mejor, más barato o con menos trabajo. |
| campaña | Algo que acerca caja: un lanzamiento, una publicación, una venta. |
| seguridad | Cuentas, permisos, llaves, accesos y respaldos. |

## Orden de atención

Sigue la regla rectora de `POLITICA.md`: primero lo que protege o acerca un circuito de ingreso. Una señal de `seguridad` en rojo (ver `ALARMAS.md`) pasa delante de todo.

## Ejemplo

```
SEÑAL
Origen:        Oden, 2026-12-20 10:30 PM
Tipo:          seguridad
Estado:        triaje
Evidencia:     pestaña ESTADO del tablero, fila Seguridad y Soporte. Doble factor de Zapier: NO CONSTA.
Asiento dueño: Ikar
Próximo paso:  Ikar pone el doble factor en Zapier y avisa a Oden.
```
