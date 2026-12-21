# MEJORAS: la cola viva

Espejo de la pestaña **MEJORAS** de TABLERO_MAESTRO_EMPRESA (carpeta `00_MAPAS_MAESTROS`). Si los dos difieren, manda la pestaña y se corrige este archivo.

Pedido de Ikar, 20-dic-2026, 10:39 PM (Chicago). Es la cola para cada video o idea nueva: entra aquí, pasa el filtro de triaje de `SENAL_Y_TRASPASO.md` y recién entonces se mueve.

**Estados permitidos:** triaje | lista | en curso | hecha | descartada.

M-01 a M-06 las pasó Ikar, ya filtradas con Ben 10 el 20-dic. M-07 a M-14 se copiaron tal como estaban en la pestaña el 20-dic a las 11:55 PM. Oden las transcribe; no revisó las fuentes.

| ID | Qué hacer | Fuente | Asiento | Cajón | KPI (línea base -> meta) | Costo | Estado | Próximo paso |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M-01 | Correr prueba de V2 sobre tramo de 15 min de ArthurTV | BEN10 campanas-dos-frentes | Lazlow/Proteo | Más ingresos/vistas | V2 en GTA: 0 probados -> 1 tramo validado | $0 | lista | Al cerrar tanda actual en 01_FABRICA |
| M-02 | Bucle aprendizaje (nota juez vs vistas reales) + set dorado de 5 a 10 clips fijos | Dan Martell + Nate Herk #2 | Lazlow/Proteo | Más ingresos/vistas | Correlación nota/vistas (caso nota 9 = 205) -> set fijo de evaluación | $0 | lista | Al cerrar M-01 |
| M-03 | Formato corto de señal y convertir fallos repetidos en chequeos en código | BettaTech | Lazlow/Proteo | Menos costo/errores | Fallos en texto CLAUDE.md -> validaciones automáticas en script | $0 | lista | Adoptar de ADOPCION.md |
| M-04 | Regla determinista para cambios en render.yaml (evitar doble deploy) y cierre PR #452 | BettaTech + Auditoría | Igor (MIDAX402) | Menos costo/errores | 2 deploys por commit de render.yaml -> 1 o bloqueo explícito | $0 | triaje | Revisar tras auditoría 7 AM |
| M-05 | Cerrar seguridad y poda de Duet (2FA Zapier + token muerto, 2FA Anthropic, GitHub, Duet) | Auditoría #1 | Oden + Ikar | Menos costo/errores | Ítems NO CONSTA -> cerrados | $0 | en curso | Pendiente confirmación de Ikar |
| M-06 | Evaluar modo música GTA 6 (después de ritmo diario) y servicio futuro de auditoría de agentes IA | BEN10 + Nate Herk #2 | Futuro | Más ingresos | Sin fecha; solo tras caja/ritmo real en ambos frentes | Por definir | descartada | Por hoy; queda en radar. Revisar tras 2 semanas de publicación diaria |
| M-07 | Guía de estilo fija + hoja de referencia de canal y audio unido antes de marcas de tiempo (Latitud Estudio) | Mari Fuentes (KGtDKN6vbVY) | Lazlow/Proteo | Más ingresos/vistas | 0 guías fijas / sin chequeo de audio único -> 1 guía + regla de pista de audio unida | $0 | triaje | Al cerrar M-01; anotar truco CapCut Desktop cerrado solo si se edita a mano |
| M-08 | Bucle de feedback explicando el "por qué" + panel de jueces de audiencia + pasada "más simple y mejor" | Greg Isenberg & Kenshi Arasaki (oYPrhYiPaMY) | Lazlow/Proteo | Más ingresos/vistas | Notas sin justificación comparada -> rúbrica iterada con por qué y panel sobre set M-02 | $0 | triaje | Aplicar al evaluar el set dorado de M-02 |
| M-09 | Regla de 1 cambio por prompt ("no spaghetti") para constructores Claude Code | Nathan Nazareth (Mt2GP3JL7Zw) | Oden + Lazlow/Igor | Menos costo/errores | Regla implícita -> regla explícita en ADOPCION.md / CLAUDE.md (0 cambios mezclados) | $0 | triaje | Incluir en próxima actualización de ADOPCION.md |
| M-10 | Separar memoria Git en 3 cubetas (hechos / bitácora / lecciones) en la-empresa-hq | Greg Isenberg & Kenshi Arasaki (oYPrhYiPaMY) | Oden | Menos costo/errores | Archivos mezclados -> 3 cubetas claras (facts / logbook / lessons) | $0 | triaje | Revisar tras cierre de M-05 |
| M-11 | Detector de formato ganador por ratio vistas/seguidores (buscar en TikTok/IG cuentas pequeñas con videos que tengan muchas más vistas que seguidores para modelar ganchos/formatos que ganan por idea, no por tamaño de cuenta) | Richard Yu (M3GYgA_HNpo) | Lazlow/Proteo | Más ingresos/vistas | @lacyron.clips (5 seg) y @mac.playing (1 seg) sin lista de formatos ganadores -> 5 formatos/ganchos validados por ratio para CORE y GTA 6 | $0 | triaje | Re-analizar al construir M-02 / M-07 |
| M-12 | Visibilidad GEO en IA para MIDAX402: publicar llms.txt + página /ai-info con hechos reales y fecha, enviar URL a Bing y Brave Search (ChatGPT usa Bing, Claude usa Brave), y 1–2 páginas honestas de comparación/Q&A | Chris Koerner (m2ULmUqOALQ, caso Tally) | Robin/Igor (MIDAX402) | Más ingresos/clientes | Sin llms.txt ni /ai-info verificados; medir si IA nombra MIDAX402 en 5 preguntas reales -> publicado y enviado a Bing/Brave | $0 | triaje | Re-analizar con Robin/Igor al cerrar barrido y PRs actuales |
| M-13 | Reglas tácticas de arranque para 01_FABRICA: (1) auditar/replicar exacto el opener (primeros 10 s: visual, texto y audio) de referencias con 1M+ vistas lado a lado, (2) iteración diaria (no lotes semanales al inicio) con 3 videos/día, (3) cazar solo outliers 10x sobre la línea base (no micro-métricas del 20%), (4) responder comentarios con preguntas solo en clips que siguen subiendo tras 2 h | Sabrina Ramonov (TePQevG_Dgc) | Lazlow/Proteo | Más ingresos/vistas | Sin regla de outliers 10x ni revisión lado a lado de openers 10s -> aplicar en el ciclo diario de @lacyron.clips y @mac.playing | $0 | triaje | Re-analizar junto con M-02, M-07 y M-11 al cerrar tanda actual |
| M-14 | Estudiar repo gratis free-claude-video-skills (sin instalar a ciegas ni pagar Pro): portar a V2 puntaje híbrido 50/50 (señales del stream: picos de audio/facecam/movimiento + criterio editor hook/remate), filtro de falsos positivos (pantallas de carga, alertas, mapa, anuncios), rango de tiempo en streams >3h para ahorrar cuota, y señal futura de clips reales de espectadores + perfil por streamer. Sumar ideas de Eddie \| AI (sin pagar AI Builders Club): (1) "archivo de reglas por campaña" (campaign file) validado antes de publicar/enviar para evitar rechazos en Content Rewards (tag #ad, streamer en foco, ventana de 30 min para enviar link), y (2) atajo de "top clips de espectadores" de la semana (Twitch/Kick) en lugar de escanear 20h de VOD desde cero | Money Mastery Hub — "I Used Claude to Clip GTA 6 Streams LIVE" (https://youtu.be/RvkrEcJF8d8 \| https://github.com/MoneyMasteryHub/free-claude-video-skills) \| Eddie \| AI — Automate GTA 6 Clipping (https://youtu.be/i1i1UNnNzKo, embudo de pago, solo ideas) | Lazlow / Proteo | 01_FABRICA (V2 / M-02) | Sin filtro de falsos positivos ni puntaje híbrido en GTA -> ≥1 clip de prueba V2 filtrado con puntaje 50/50 sin gastar cuota en escenas vacías | $0 (repo gratis; NO comprar versión Pro) | triaje | Al construir, auditar seguridad del repo primero y reevaluar si conviene portar patrones a V2 en vez de instalar la skill externa |

**Descartadas hoy, 20-dic-2026 (no re-discutir):** Higgsfield MCP ($19/mes), Base44, Clay, Linear, PostHog, Orca, Apex.

## Notas de fusión (20-dic-2026, pedido de Ikar)

Son notas, no cambios: las filas de arriba quedan como están hasta que Ikar apruebe.

| Entradas | Conviene | Nota |
| --- | --- | --- |
| M-07 y M-14 | Fusionar con M-01 | Se hacen al correr o después de correr la prueba de V2. |
| M-08, M-11 y M-13 | Fusionar con M-02 | Todas alimentan el bucle de aprendizaje y el set dorado. |
| M-09 | Fusionar con M-03 | Las dos son disciplina para constructores. |
| M-06 | Descartada | Por hoy; queda en radar. |
| M-10 y M-12 | Pospuestas | M-10 tras cerrar M-05. M-12 al cerrar el barrido y los cambios actuales de MIDAX402. |

Reparos de Oden a estas fusiones: ver en BANDEJA `ODEN_2026-12-20_orden-memoria-y-poda-duet_PARA-Ben10`.

## Cómo se agrega una entrada

1. ID siguiente (M-07, M-08...). Los ID no se reutilizan.
2. Nace en `triaje`, con el filtro de 4 datos lleno: cajón único, KPI exacto, línea base de hoy y meta estimada.
3. Solo Ikar la pasa a `lista` o a `descartada`.
4. El asiento dueño la mueve a `en curso` y a `hecha`. Oden actualiza la pestaña y este espejo.
5. Lo descartado no se borra: queda con su estado.
