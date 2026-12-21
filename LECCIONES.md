# LECCIONES compartidas

Registro único de lecciones para todos los asientos. Se agrega encima; no se borra.

Las tres primeras las trajo Ikar el 20-dic-2026, 10:23 PM (Chicago), de su investigación del día (Mari Fuentes, Dan Martell, BettaTech). Oden las transcribe; no revisó las fuentes originales (NO CONSTA para Oden).

## Las reglas

### a) Regla determinista sobre texto

Cada fallo repetido de un agente se evalúa para convertirlo en un chequeo o una prueba automática en el código. No basta con agregar una línea más a CLAUDE.md.

- Por qué: una línea de texto se puede olvidar o leer mal; una prueba falla siempre igual.
- Cómo se reconoce: el mismo error aparece dos veces. Va de la mano con la ALARMA DE RETRABAJO.

### b) Bucle de aprendizaje real

Se compara la predicción o la nota interna contra el resultado real en producción, y el criterio se ajusta con datos.

- Ejemplo de Ikar: la nota que la fábrica le pone a un clip contra las vistas reales de ese clip en TikTok.
- Por qué: sin el resultado real, el criterio solo se confirma a sí mismo.

### c) Un solo traspaso antes de escalar

Primero se cierra el ciclo resultados → guía y prioridad. Recién después se agregan herramientas nuevas.

- Por ahora NO se adoptan: Linear, PostHog, Apex ni Orca.
- Va con la regla rectora: ninguna infraestructura sustituye ingresos.

### d) Cuatro datos antes de aceptar

Regla de Ikar, 20-dic-2026, 10:29 PM (tomada de Nate Herk). Oden la transcribe; no revisó la fuente original.

Antes de aceptar en triaje cualquier mejora o construcción, se llenan 4 datos: (1) cajón único: más ingresos o vistas, más valor por cliente o clip, o menos costo, horas o errores; (2) KPI exacto; (3) línea base de hoy; (4) meta estimada. Si no se pueden llenar, se descarta o queda en espera.

- Por qué: obliga a decir qué número se mueve antes de gastar tiempo. Va con la regla rectora.
- Dónde vive el formato: `SENAL_Y_TRASPASO.md`, sección "Filtro de triaje".

## Qué aplica ahora (0 USD)

| Regla | Qué se hace ya, sin gastar |
| --- | --- |
| a | Cuando un fallo se repite, el reporte del asiento lleva una línea: "¿se puede convertir en chequeo automático? sí / no / por qué". Decide el dueño del piso. |
| b | Cada piso anota, junto a su predicción, el campo "resultado real" aunque hoy quede vacío. Lo vacío se marca NO CONSTA, no se inventa. |
| c | Todo pasa por el formato de `SENAL_Y_TRASPASO.md` y por BANDEJA. No se abre ninguna herramienta nueva. |
| d | Toda mejora llega a triaje con sus 4 datos llenos. Sin ellos, no se acepta. |

## Qué queda para después

| Regla | Qué espera | Qué lo destraba |
| --- | --- | --- |
| a | Escribir los chequeos automáticos dentro del código de cada piso. | Lo decide y lo hace el dueño del piso, al cerrar su tanda actual. Oden no entra en ese código. |
| b | Comparar notas contra vistas o ventas reales. | Que haya resultados reales: clips publicados en la Fábrica, ventas con fuente comprobada en MIDAX402. Hoy: NO CONSTA. |
| c | Evaluar herramientas nuevas (Linear, PostHog, Apex, Orca u otras). | Que el ciclo resultados → guía esté cerrado y entre caja real. Con el sí de Ikar. |
| d | Nada. Aplica completa desde hoy. | |

## Cómo se agrega una lección

```
### (letra) Nombre corto
Fecha y quién la trae:
La regla, en una frase:
Por qué:
Aplica ahora (0 USD):
Queda para después:
```
