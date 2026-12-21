# MEJORAS: la cola viva

Espejo de la pestaña **MEJORAS** de TABLERO_MAESTRO_EMPRESA (carpeta `00_MAPAS_MAESTROS`). Si los dos difieren, manda la pestaña y se corrige este archivo.

Pedido de Ikar, 20-dic-2026, 10:39 PM (Chicago). Es la cola para cada video o idea nueva: entra aquí, pasa el filtro de triaje de `SENAL_Y_TRASPASO.md` y recién entonces se mueve.

**Estados permitidos:** triaje | lista | en curso | hecha | descartada.

Las 6 entradas iniciales las pasó Ikar, ya filtradas con Ben 10 el 20-dic. Oden las transcribe; no revisó las fuentes.

| ID | Qué hacer | Fuente | Asiento | Cajón | KPI (línea base -> meta) | Costo | Estado | Próximo paso |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M-01 | Correr prueba de V2 sobre tramo de 15 min de ArthurTV | BEN10 campanas-dos-frentes | Lazlow/Proteo | Más ingresos/vistas | V2 en GTA: 0 probados -> 1 tramo validado | $0 | lista | Al cerrar tanda actual en 01_FABRICA |
| M-02 | Bucle aprendizaje (nota juez vs vistas reales) + set dorado de 5 a 10 clips fijos | Dan Martell + Nate Herk #2 | Lazlow/Proteo | Más ingresos/vistas | Correlación nota/vistas (caso nota 9 = 205) -> set fijo de evaluación | $0 | lista | Al cerrar M-01 |
| M-03 | Formato corto de señal y convertir fallos repetidos en chequeos en código | BettaTech | Lazlow/Proteo | Menos costo/errores | Fallos en texto CLAUDE.md -> validaciones automáticas en script | $0 | lista | Adoptar de ADOPCION.md |
| M-04 | Regla determinista para cambios en render.yaml (evitar doble deploy) y cierre PR #452 | BettaTech + Auditoría | Igor (MIDAX402) | Menos costo/errores | 2 deploys por commit de render.yaml -> 1 o bloqueo explícito | $0 | triaje | Revisar tras auditoría 7 AM |
| M-05 | Cerrar seguridad y poda de Duet (2FA Zapier + token muerto, 2FA Anthropic, GitHub, Duet) | Auditoría #1 | Oden + Ikar | Menos costo/errores | Ítems NO CONSTA -> cerrados | $0 | en curso | Pendiente confirmación de Ikar |
| M-06 | Evaluar modo música GTA 6 (después de ritmo diario) y servicio futuro de auditoría de agentes IA | BEN10 + Nate Herk #2 | Futuro | Más ingresos | Sin fecha; solo tras caja/ritmo real en ambos frentes | Por definir | descartada | Por hoy; queda en radar. Revisar tras 2 semanas de publicación diaria |

**Descartadas hoy, 20-dic-2026 (no re-discutir):** Higgsfield MCP ($19/mes), Base44, Clay, Linear, PostHog, Orca, Apex.

## Cómo se agrega una entrada

1. ID siguiente (M-07, M-08...). Los ID no se reutilizan.
2. Nace en `triaje`, con el filtro de 4 datos lleno: cajón único, KPI exacto, línea base de hoy y meta estimada.
3. Solo Ikar la pasa a `lista` o a `descartada`.
4. El asiento dueño la mueve a `en curso` y a `hecha`. Oden actualiza la pestaña y este espejo.
5. Lo descartado no se borra: queda con su estado.
