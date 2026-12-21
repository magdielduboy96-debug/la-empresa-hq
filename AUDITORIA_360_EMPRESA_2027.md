# AUDITORÍA 360° DE LA EMPRESA

**PROPUESTA, sin valor hasta el sí de Ikar.** Corte: 21-dic-2026, madrugada (Chicago), antes del reset de las 3:00 AM.
Método: 5 auditores en paralelo, todos en solo lectura, y después 1 verificador adversarial. Nadie tocó cuentas ni servicios, y nadie leyó secretos.
Etiquetas: VERIFICADO / NO CONSTA / TEÓRICO, más EXAGERADO y OBSOLETO, que puso el verificador.
Resumen ejecutivo de 1 página en BANDEJA: `ODEN_2026-12-21_auditoria-360_PARA-Ben10`.

Orden de lectura: primero la Parte 1 (verificador: lo que queda en pie). Los anexos A1-A5 son los informes de cada auditor tal como llegaron. Si un anexo choca con la Parte 1, manda la Parte 1.

---

# PARTE 1: VERIFICADOR ADVERSARIAL (lo que queda en pie)


Solo lectura. No se tocó ninguna cuenta ni servicio, y no se leyó ningún secreto. Se leyeron EXPEDIENTE, A1-A5, el repo (git log incluido), la memoria de Oden (solo hechos, sin correos) y las fuentes públicas que se enlazan al final. Todas se reabrieron el 21-dic-2026.
Etiquetas: **VERIFICADO** = sale del expediente, del repo, de la memoria o de una fuente pública que el verificador reabrió hoy · **NO CONSTA** = es plausible, pero nadie lo comprobó · **TEÓRICO** = puede pasar, pero no hay ningún indicio concreto · **EXAGERADO** = el impacto o la cifra se inflaron · **OBSOLETO** = ya lo resolvió una decisión de Ikar.

## 1. Etiqueta final de los ~25 hallazgos principales
| # | Hallazgo (auditor) | Etiqueta final | Ataque o corrección |
|---|---|---|---|
| 1 | La cuenta de Claude no tiene 2FA y es la "llave maestra" (A1-H1) | VERIFICADO que está pendiente. La gravedad, NO CONSTA. "Llave maestra": EXAGERADO | Claude no usa contraseña. Si Ikar entra con Google y esa cuenta ya tiene 2FA (COMPROBADO), el hueco es mucho menor. Falta saber cómo entra. |
| 2 | Todos los asientos, y hasta un subagente, pueden enviar, publicar y desplegar (A1-H2) | La exposición está VERIFICADA (el verificador ve las mismas herramientas en su sesión). El daño es TEÓRICO | El freno existe, pero está en *Organization settings > Connectors > Tools*, solo para el Owner: Always allow / Always ask / Blocked. A1 dio otra ruta. Si ese freno vale en sesiones de Claude Code: NO CONSTA. |
| 3 | El interruptor de mainnet es una variable de Render que el conector puede cambiar (A1-H3) | VERIFICADO (la doc de Render dice que el MCP actualiza variables y despliega, y lo marca "potencialmente destructivo"). El ataque es TEÓRICO | El saldo de la billetera es NO CONSTA. Si es ~0, el costo es el corte del servicio y nada más. |
| 4 | El correo como puerta de inyección y "Claude busca códigos" (A1-H4) | La función está VERIFICADA (changelog del 18-dic). El ataque es TEÓRICO. **EXAGERADO** en 2 puntos | Busca el código solo en tareas de navegador y lo llena "con tu OK". El caso de Antigravity fue una **demostración de investigadores** (PromptArmor), no un ataque real. Para Lina, que corre en Antigravity, sigue siendo pertinente. |
| 5 | TikTok y Content Rewards (CR): 2FA, accesos y cookies (A1-H5, A5) | NO CONSTA | Es pregunta, no hallazgo. DUPLICADO entre A1 y A5. |
| 6 | El repo de reglas podría ser público (A1-H12) | Pasa a VERIFICADO que es **privado**: la memoria de Oden dice "repo privado la-empresa-hq creado" el 20-dic | Baja de prioridad. Solo queda que Ikar lo confirme de un vistazo. |
| 7 | Nadie tiene el carril de caja (A2 §5) | VERIFICADO (POLITICA §1; 0 ingresos constatados) | Es el hallazgo más sólido de la auditoría. |
| 8 | Proceso por encima de producción: 13 commits, 802 líneas, "0 líneas sobre publicar o vender" (A2-D2) | Las cifras están VERIFICADAS con git. "0 líneas": EXAGERADO | Existen M-12 (demanda de MIDAX) y M-15 (chequeo antes de publicar). Lo exacto: no hay procedimiento ni dueño para publicar o vender. |
| 9 | Duet gasta el 13 % para vigilar el correo (A2-D1) | El 13 % está VERIFICADO (dato de Ikar). Qué cubre: NO CONSTA. El ahorro: EXAGERADO | Para la memoria de Oden, "Duet" es todo el trabajo de Claude en canales y Projects, no solo el vigía de correo. Los 13 puntos son un techo, no un ahorro. |
| 10 | Reportes y auditorías en 4 capas (A2-B3/B7) | Diseño VERIFICADO; en parte OBSOLETO | Ikar ya aprobó "una sola nota por corte" y los cortes de 7/7 (commit e35d080, 12:17 AM). No hay que reabrirlo. |
| 11 | MIDAX: 12 merges, 12 cortes (A2-A2) | VERIFICADO. La cuenta de 5,6 a 8,2 min de caída está bien | Las 2 ventanas de despliegue son buena idea, pero el ahorro es ESTIMADO. |
| 12 | "Ningún clip cobra si no pasa ~10.000 vistas" (A3) | **EXAGERADO** como regla general | El mínimo lo fija cada campaña (doc de Whop). Las 10.000 vistas salen de ArthurTV ($15 a $1.50) y de CORE Gaming ($10 a $1.00), y **CORE Gaming está PAUSADA, sin presupuesto** (21-dic). |
| 13 | Pozos de todo o nada (A3) | VERIFICADO con fotos públicas de noviembre (página del 15-dic) | Mínimo por creador: Silky 250.000 y Jason 700.000. CORE $30k: el mínimo no está publicado. Si Jason sigue abierto: NO CONSTA. |
| 14 | Un solo intermediario y una sola red (A3, A4, A5) | VERIFICADO (términos de CR 11.1, 13.1-13.4; CORE Gaming lanzada el 6-dic y sin saldo el 21-dic) | DUPLICADO en A3, A4 y A5. |
| 15 | MIDAX sin precio, sin margen y sin embudo (A3) | NO CONSTA | Bien planteado como 7 preguntas para Robin. |
| 16 | Comisión del 10 % "en todos los modelos" (A3) | VERIFICADO para el pago por vistas (CPM) y los pozos (términos 5.1) | "Todos" no es exacto: las campañas por post o retainer de $5.000 o más pagan 0 %. A nosotros no nos cambia nada. |
| 17 | Ban permanente en CR (A4-1) | Las reglas están VERIFICADAS (12.2, 13.2, 13.3). Que nosotros demos motivo: TEÓRICO | No hay indicio de compra de vistas ni de automatización. |
| 18 | GTA 6 con fines comerciales, cinemáticas y música (A4-2) | La política está VERIFICADA. Que Rockstar actúe contra clippers: NO CONSTA | Rockstar: "no comercial = no ganas dinero con el metraje"; quita cinemáticas aisladas y filtraciones, y puede bajar videos "en cualquier momento". El permiso del streamer no cubre lo de Rockstar. La fecha de salida de GTA 6 viene de una fuente secundaria que nadie revisó. |
| 19 | Clips sin #ad ni toggle (A4-3) | Reglas VERIFICADAS (FTC, CR, TikTok). Nuestro cumplimiento: NO CONSTA | El costo real es el clip rechazado. La multa de la FTC queda de fondo. |
| 20 | Responsabilidad personal sin entidad (A4-4) | VERIFICADO (CR §32.1, indemnización). La exposición es TEÓRICA | La LLC en Illinois cuesta $150 y $75 al año: VERIFICADO (805 ILCS 180/50-10). |
| 21 | Impuestos sin registro (A4-5) | TEÓRICO hoy (0 ingresos) | El 1099-K se corrige en la §2. |
| 22 | Skills, instrucciones y memoria viven solo en Anthropic (A5) | VERIFICADO que existen. Una copia fuera: NO CONSTA | Se arregla barato y de verdad. |
| 23 | BANDEJA y el tablero tienen una sola copia (A5) | VERIFICADO (MEMORIA.md: "no se duplica") | La exportación programada de Takeout existe: cada 2 meses durante 1 año (ayuda de Google, revisada). |
| 24 | Las llaves de firma y de billetera de MIDAX están solo en Render (A5) | Los nombres de las variables están VERIFICADOS (memoria de Oden). Una copia fuera: NO CONSTA | Sin la llave de firma se rompe justo lo que vende MIDAX. Es lo único irreemplazable de verdad. |
| 25 | Persona clave y fallas silenciosas (A5) | VERIFICADO | Los 30 min para enviar el enlace valen para **todo** envío (guía de rechazos de CR, 9-dic), así que Ikar tiene que estar cuando se publica. La vigilancia diaria de cobros de MIDAX ya no está encendida, y hubo cobros rechazados en diciembre (memoria de Oden). |

## 2. Puntos pedidos, revisados en la fuente
- **Content Rewards:** comisión del 10 % en pago por vistas y pozos (términos 5.1). Retiro mínimo de $1. Rondas de 7 días más 3 de espera. Un clip gana durante 30 días. El enlace se envía en los 30 min después de publicar (guía de rechazos). CR **no** pone un mínimo de vistas: el mínimo por clip lo fija cada marca (Whop). A4 dice que "borrar el post = rechazo", pero la guía del 9-dic dice que borrarlo o hacerlo privado no causa un rechazo por sí solo. EXAGERADO.
- **2FA por SMS en claude.ai:** existe en Free, Pro, Max, Ultra y Team. No existe en Enterprise ni con SSO. Se activa en Settings > Account, solo en la web. Soporte **no puede** quitarlo ni dejarte entrar sin el código: si se pierde el teléfono, se puede perder la cuenta.
- **"Claude busca códigos" (18-dic):** VERIFICADO, pero con matices. Solo pasa en tareas de navegador, el código se llena con tu OK, viene encendido por defecto y en Team el admin lo apaga en Organization settings.
- **Zernio, 7-mar-2027:** VERIFICADO. La dirección `/mcp` pasa sola a v2, cambian los nombres de las herramientas (`posts_create` pasa a `create_post`) y quien entra con OAuth tiene que volver a entrar. La v1 "sigue funcionando" después de esa fecha. Quién usa Zernio es NO CONSTA, así que el impacto es bajo.
- **Rockstar:** VERIFICADO (política del 10-ene-2025, ver fila 18).
- **FTC:** VERIFICADO que el aviso va dentro del video, por voz y por texto, y que la herramienta de la plataforma no basta. "sp", "spon", "collab" y "thanks" no sirven. La multa de $53,088 está VERIFICADA (FR del 17-ene-2025), pero es para quien viola **a sabiendas** reglas u órdenes, no las guías solas. "Sin cambio en 2026": el verificador no lo revisó. TikTok: si detecta el contenido sin aviso, da 24 h y después lo saca del Para ti; el toggle no reduce el alcance. VERIFICADO.
- **LLC en Illinois:** $150 al abrirla y $75 al año, VERIFICADO. La licencia de Chicago para negocio en casa cuesta $250 por 2 años (VERIFICADO). Si aplica a un negocio solo en línea: NO CONSTA.
- **Choque del 1099-K, resuelto con el IRS:** el umbral federal es **más de $20,000 y más de 200 transacciones**. Lo restableció la ley OBBB con efecto retroactivo (FAQ del IRS, 24-nov-2026). La tabla de Whop ($600 en 2026) es vieja frente a la ley, pero el IRS dice que una plataforma **puede** mandar el 1099-K por menos. Además, **Illinois exige reportar desde más de $1,000 y más de 3 transacciones** (35 ILCS 5/703A). Ningún auditor lo vio, y Ikar vive en Illinois. Igual da: **todo ingreso se declara**, llegue o no el formulario. El 1099-NEC de $2,000 viene de una fuente secundaria: NO CONSTA. Además, si CR paga por Whop, el formulario que toca es el 1099-K, no el 1099-NEC.

## 3. Lo duplicado (se cuenta una sola vez abajo)
2FA de Anthropic: A1-H1, A2-A6 y A5. TikTok y CR: A1-H5 y A5. Zapier y la alarma de cobros: A1-H7, A2-B4 y A5. Zernio: A1-H13 y A5. Registro de envíos e ingresos: A2 §3.4, A3 §2, A4 4.4/4.8 y A5 (#6). Chequeo M-15 y #ad: A2 y A4. PC, Lina y WSL: A1-H6, A2-D7 y A5. Mezcla personal y empresa: A1-H12, A4-4.4 y A5. Ban o dependencia de una plataforma: A3, A4 y A5. Llaves de MIDAX: A1-H3 y A5.

## 4. Los 5 puntos ciegos más caros que hoy no se cubren (consolidado)
1. **Nadie es dueño del último metro hasta la caja**, y no hay registro de envíos, vistas aprobadas ni cobros. Cada mes así cuesta entre $128.17 y $168.17 sin nada que lo cubra. Además, el envío tiene que ir en los 30 min después de publicar, y eso ata a Ikar a cada publicación. **VERIFICADO** (A2, A3, A5).
2. **Se produce sin mirar si la campaña paga.** CORE de pago por vistas está pausada y sin presupuesto. Los pozos son todo o nada, con mínimos de 250.000 a 700.000 vistas, y el mínimo de CORE $30k no está publicado. Nadie revisa el estado ni el saldo antes de producir. **VERIFICADO** (público, 21-dic). Que nuestras campañas sean esas: NO CONSTA.
3. **No hay un chequeo de cumplimiento en cada clip:** #ad como primera palabra y en pantalla, el toggle, un clip para una sola campaña, el enlace en 30 min, nada de música comercial ni de cinemáticas aisladas. Un rechazo es un clip a $0. Un patrón de rechazos lleva al ban y al bloqueo de las cuentas conectadas. Las reglas están **VERIFICADAS**; nuestro cumplimiento, **NO CONSTA**.
4. **La regla "nada sin el clic de Ikar" no tiene freno técnico.** Los agentes pueden enviar, publicar, desplegar y cambiar variables, entre ellas el interruptor de mainnet, y el correo y los recados de BANDEJA pueden traer órdenes de extraños. La exposición está **VERIFICADA**; el daño es **TEÓRICO**.
5. **Faltan inventario de cuentas y copia de lo irreemplazable:** 2FA y recuperación de TikTok, CR, Zapier y Anthropic; códigos de respaldo fuera del teléfono; la llave de firma de MIDAX, que solo está en Render; BANDEJA y las skills, que tienen una sola copia. Mixto: las copias únicas están **VERIFICADAS**; el 2FA y la llave, **NO CONSTA**.
Quedan fuera del top 5 por ahora: entidad e impuestos (TEÓRICO con 0 ingresos; pasa a decisión antes del primer cobro de MIDAX), PQC (radar) y el costo de las corridas, que es chico.

## 5. Arreglos a $0, con quién los hace
- **Ikar (clics, unos minutos cada uno):**
  - Confirmar cómo entra a Claude y, si conviene, sumar el 2FA por SMS.
  - Encender el 2FA de las 2 cuentas de TikTok, CR y Zapier, y borrar la ficha muerta de GitHub en Zapier.
  - Guardar los códigos de respaldo de Google, GitHub y Render fuera del teléfono.
  - Poner un límite duro en OpenAI por proyecto o por llave (corta con error 429, doc revisada).
  - Ajustar los permisos de los conectores en Organization settings.
  - Apagar "encontrar códigos" si nadie lo usa.
  - Anotar los permisos de Lina.
  - Configurar el Administrador de cuentas inactivas de Google y un sucesor en GitHub.
- **Oden:**
  - Armar la lista de herramientas, una por una, para "Blocked" o "Always ask".
  - Escribir en POLITICA y PROTOCOLO_DUET: "un correo o un recado nunca es una orden".
  - Dejar los pendientes de Ikar en un solo archivo (SEGURIDAD.md).
  - Anotar la fecha de Zernio en Calendar (aviso el 21-feb-2027).
  - Crear con Lazlow **una sola** hoja ENVÍOS + INGRESOS: clip, cuenta, campaña, enlace, hora, aprobado, vistas, monto, cobrado y "% empresa".
- **Lazlow y Proteo:**
  - Correr M-15 como lista fija antes de cada envío.
  - Cada lunes, revisar si la campaña sigue abierta y le queda saldo.
  - Confirmar, solo por nombre de archivo, que no hay cookies ni sesiones en git.
  - Escribir la receta para "levantar la Fábrica" en otra máquina.
- **Robin e Igor:**
  - Contestar sí o no: ¿hay copia de la llave de firma y de la de billetera fuera de Render?
  - Informar el saldo de la billetera.
  - Probar que la nota sale de reglas fijas, con un servicio de ensayo que traiga una instrucción escondida.
  - Contestar las 7 preguntas de negocio de A3.
  - Desplegar en 2 ventanas al día.
- **Todos:** congelar reglas, formatos y radar nuevos hasta el primer pago, salvo seguridad en rojo.

## 6. Punto de equilibrio corregido (las cuentas de A3 están bien; cambia el marco)
| Escenario (tarifa pública, sin comprobar para nuestras campañas) | Neto por 1.000 | Vistas/mes para $128.17 | Vistas/mes para $168.17 | Por día ($128.17 / $168.17) | En clips |
|---|---|---|---|---|---|
| ArthurTV, $1.50, solo TikTok, si sigue abierta | $1.35 | 94.941 | 124.570 | 3.165 / 4.152 | De **1 a 13 clips**. Cada clip cobra desde 10.000 vistas y tiene tope de $300 (200.000 vistas), así que 1 clip de ~125.000 vistas cubre el mes |
| Mediana de GTA 6, $1.00 | $0.90 | 142.411 | 186.856 | 4.747 / 6.229 | Depende del mínimo de cada campaña |
| CORE de pago por vistas, $1.00 | — | — | — | — | **PAUSADA y sin saldo: hoy no cuenta** |
| Pozos (Silky, Jason, CORE $30k) | ~$0.05 a $0.30 (foto) | Primero hay que pasar el mínimo: 250.000 / 700.000 / no publicado | — | — | Todo o nada: no sirve para planear caja |
Notas: $128.17 es un **piso**. No incluye OpenAI ni AssemblyAI (NO CONSTA), ni X Premium si es de la empresa (NO CONSTA), ni lo que cueste de verdad Anthropic después de 2 cobros rechazados en diciembre (NO CONSTA). $168.17 suma el tope de API de $40 por si los créditos no lo cubren. El costo de API no es el problema: una corrida de $0.27 se paga con 200 vistas a $1.50. El problema son las vistas aprobadas. El primer dólar llega unas 2 a 3 semanas después del primer clip aprobado. MIDAX: ventas al mes = $168.17 ÷ (precio − costo de API por venta). Precio y costo: NO CONSTA.

## 7. Lo que pide decisión de Ikar
1. ¿Quién es el dueño del carril de caja en la Fábrica y en MIDAX? Con 2 números al día: clips enviados y vistas aprobadas, o conversaciones y pagos.
2. ¿Hay una ventana diaria fija para "publicar y enviar en menos de 30 min", con M-15 antes? (sí/no)
3. ¿Se congelan las reglas, los formatos y el radar nuevos hasta el primer pago? (sí/no)
4. Con la lista de Oden: ¿"Blocked" para lo que nadie usa y "Always ask" para lo demás? (sí/no)
5. ¿A qué campaña van los clips esta semana: ArthurTV (si sigue abierta) o el pozo CORE $30k (mínimo desconocido)?
6. ¿Qué fecha para una consulta con un contador, o una asesoría gratis de SBDC o SCORE (opción conocida, sin verificar para Illinois), antes del primer cobro de MIDAX?

## 8. Objeciones o mejor opción
- **A1-H2, todo en "pedir aprobación":** genera fatiga de clics, y Ikar termina aprobando sin leer. Mejor: "Blocked" para lo que ningún asiento usa (enviar o borrar correo, compartir en Drive, borrar en Zapier, variables y suspensión en Render, generar con créditos) y "Always ask" solo para 2 o 3 acciones reales.
- **A1-H1, 2FA por SMS:** es el factor más débil, y soporte no rescata la cuenta. Primero hay que saber cómo entra Ikar y guardar los códigos de respaldo de Google. El SMS solo si el número es estable.
- **A2-D6, publicar clips de menos de 8:** sí, pero solo los que pasen M-15, a campañas abiertas, y 1 o 2 por cuenta al día (el daño a la cuenta es TEÓRICO).
- **A2, Ben 10 a 1 corte al día:** Ikar decidió 7/7 hace horas. No reabrir.
- **A4, LLC antes del primer cobro:** son $150, más $75 al año, más quizá $250 de Chicago, antes de vender. Mejor: asesoría gratis primero y la LLC cuando haya un cliente con nombre y fecha.
- **A5, Takeout + USB:** un Takeout de todo Drive arrastra archivos personales y el video de 388 MB. Que deje elegir carpetas: NO CONSTA. Alternativa a $0: descargar a mano 00_MAPAS_MAESTROS y BANDEJA una vez al mes.
- **A3, otras redes:** es la mejor diversificación a $0, pero hay que confirmarlo en el brief de cada campaña. La regla interna no lo prohíbe.

## 9. Bloque final
- **VERIFICADO:**
  - Nadie es dueño de la caja; 0 ingresos constatados.
  - CORE de pago por vistas está pausada; los pozos tienen mínimos de 250.000 a 700.000 vistas.
  - Comisión del 10 %, enlace en 30 min, #ad dentro del video.
  - Política de Rockstar; LLC de $150 + $75 en Illinois; 1099-K: $20,000 y 200 (federal) y $1,000 y 3 (Illinois).
  - Zernio pasa a v2 el 7-mar-2027; la función de códigos salió el 18-dic.
  - Los agentes tienen herramientas de escritura; BANDEJA tiene una sola copia; la vigilancia de MIDAX está apagada.
- **NO CONSTA:**
  - 2FA de TikTok, CR, Zapier y Anthropic; dónde viven las cookies; permisos de Lina.
  - Copia de las llaves de MIDAX; saldo de la billetera.
  - Vistas aprobadas reales; si nuestras campañas son las públicas.
  - Gasto de OpenAI y AssemblyAI; qué cubre el 13 % de Duet.
  - Precio y clientes de MIDAX.
- **OBJECIONES O MEJOR OPCIÓN:** "Blocked" antes que "pedir aprobación". Los códigos de respaldo antes que el SMS. Asesoría gratis antes que la LLC. Una sola hoja de envíos e ingresos, no cuatro.
- **PRÓXIMO PASO ÚNICO:** hoy, Ikar nombra al dueño del carril de caja de la Fábrica y fija una ventana diaria para publicar y enviar, en menos de 30 min, los clips que pasen M-15, a una campaña que siga abierta y pague por vistas. El primer número que se reporta es "clips enviados hoy".

## 10. Plantilla "IT for Agents" (anonimizable)
1. Mapa de agentes: quién lee, escribe, publica o envía y gasta, y con qué conector.
2. Freno técnico frente a regla escrita: qué acción irreversible está bloqueada o pide aprobación.
3. Entradas no confiables: correo, web, repos y skills de afuera, recados entre agentes.
4. Secretos: dónde viven, quién puede cambiarlos y si hay copia fuera de la nube (nunca en chat ni en repo).
5. Cuentas: inventario, 2FA, recuperación, códigos de respaldo y sucesor.
6. Gasto: tope duro por proveedor y por llave, y alarmas que no dependan de un plan gratis.
7. Circuito de ingreso: dueño, número diario y último metro (publicar, enviar, cobrar) medido.
8. Economía por unidad: costo por corrida frente a pago por unidad; umbrales y "todo o nada".
9. Dependencias: proveedor de IA, plataforma de venta, red social, intermediario de pago.
10. Cumplimiento: avisos de publicidad, derechos de terceros, reglas de cada plataforma.
11. Finanzas y entidad: registro de ingresos y gastos, % empresa e impuestos, con un profesional.
12. Continuidad: qué se pierde si cae cada pieza; 2 copias de lo irreemplazable, 1 fuera de la nube; restaurar una vez para probar.
13. Persona clave: qué pasa si el dueño falta una semana.
14. Fallas silenciosas: tareas apagadas, APIs que cambian de versión, cobros rechazados, vencimientos.
15. Cuota y tokens: quién consume, qué devuelve y qué se congela mientras no haya ingresos.
16. Lo que NO se construye todavía.
17. Cierre: cada hallazgo con VERIFICADO / NO CONSTA / TEÓRICO, dueño, costo y fecha.

Fuentes reabiertas el 21-dic-2026: contentrewards.com (faqs.md, terms, articles/gta-6-clipping.md, clipping-pool-campaigns.md, why-clips-get-rejected.md, do-clippers-need-to-disclose-paid-posts.md, campañas 229a8097 y f61f31ed) · docs.whop.com (content-rewards, taxes) · support.claude.com (18927075, 13189465, 11176164) · claude.com/changelog/claude-finds-verification-codes · docs.zernio.com (migrate-sdk-and-mcp-to-v2) · render.com/docs/mcp-server · developers.openai.com (spend-limits) · support.rockstargames.com (política, 10-ene-2025) · ftc.gov (Disclosures 101) · govinfo.gov (FR 2025-01361) · irs.gov (Form 1099-K FAQs, FS-2026-07) · ilga.gov (805 ILCS 180/50-10; 35 ILCS 5/703A) · chicago.gov (negocio en casa) · ads.tiktok.com (content disclosure) · support.google.com (Takeout 3024190) · promptarmor.com · snyk.io (ToxicSkills, 5-feb-2026: 3,984 skills, 13.4 %, 76 maliciosas, VERIFICADO).

---

# ANEXO A1_seguridad

# A1 · Seguridad y permisos de agentes (corte 21-dic-2026, madrugada, Chicago)

Auditor 1. Solo lectura: no se tocó ninguna cuenta, servicio ni conector, y no se leyó ningún valor secreto.
Etiquetas: **COMPROBADO** = está en el expediente o en el repo · **VISTO A1** = lo vio este auditor hoy en la lista de herramientas de su propia sesión (no las usó ni las probó) · **NO CONSTA** = nadie lo ha comprobado · **TEÓRICO** = puede pasar, no hay evidencia de que haya pasado.

**Lo que ya está bien (COMPROBADO):** 2FA en GitHub, Google principal y Render; 5 apps OAuth revocadas; Drive con 0 compartidos externos; gasto de la billetera APAGADO; regla de "nunca leer llaves"; Ikar aprueba cada merge.

## 1. Mapa: quién LEE / ESCRIBE / PUBLICA-ENVÍA / GASTA

| Quién | Lee | Escribe | Publica / envía (lo que *puede* hacer, no lo que hace) | Gasta | Etiqueta |
| --- | --- | --- | --- | --- | --- |
| Ikar | Todo | Todo | Único que debe dar el clic | Paga $128.17/mes fijos | COMPROBADO |
| Oden (+ Talos) | Gmail ×3, Calendar, Drive, Sheets, Docs, Notion, Render, vidIQ, Zapier, Zernio | Drive (mapas, BANDEJA), repo la-empresa-hq | Puede enviar correo (Gmail, Zapier), publicar y mandar DMs (Zernio), desplegar y cambiar variables (Render). La regla dice que no lo hace sin Ikar | Cuota Claude; créditos vidIQ y tareas Zapier: NO CONSTA | Conectores COMPROBADO; uso real NO CONSTA |
| Duet | Correos y alertas (qué buzones: NO CONSTA) | Partes a Oden | Conectores "heredados", poda pendiente | 13 % de la cuota semanal | COMPROBADO / desglose NO CONSTA |
| Lazlow + Proteo | Streams, transcripción (AssemblyAI), juez visual | Repo privado de la Fábrica, BANDEJA | Subida a TikTok y envío a Content Rewards: quién da el clic y con qué sesión, NO CONSTA | ~$0.27/15 min; $1.55 Jason; $1.05 calibración; AssemblyAI NO CONSTA | Mixto |
| Robin + Igor | Servicios x402 de terceros (contenido de extraños) | Repo privado MIDAX → Render | Veredictos firmados públicos; 12 merges el 20-dic | Llaves de OpenAI y Anthropic (solo nombres); billetera mainnet ENCENDIDA, gasto APAGADO | COMPROBADO; gasto OpenAI NO CONSTA |
| Ben 10 (Gemini) | BANDEJA (y quizá todo Drive/Gmail de esa cuenta Google: NO CONSTA) | NO CONSTA | No | Google AI Pro $19.99 | Mixto |
| Lina (Antigravity, PC) | NO CONSTA | NO CONSTA (tarea cada hora) | NO CONSTA | NO CONSTA | NO CONSTA |
| Sesiones hijas (ej. este auditor) | Heredan todos los conectores | Igual | Igual: correo, Drive, Render, Zapier, Zernio, Chrome con sesiones reales, control de la PC | vidIQ y Kling (generación con créditos) | VISTO A1 |
| Render | Oden por conector | 2 servicios; 64 variables en midax402 | El conector puede desplegar y reemplazar todas las variables ([doc Render](https://render.com/docs/mcp-server)) | $7.25/mes (variable) | COMPROBADO |
| Zapier | 2 Zaps (Gmail→Calendar, Gmail→Sheet) | Hoja de cobros | El conector puede enviar correo, borrar archivos para siempre, tocar GitHub | Plan gratis, tareas casi agotadas en nov | 2FA NO CONSTA |
| Zernio | Analíticas, bandeja de DMs | Posts | Publicar ya, borrar posts, DMs. Quién lo usa: NO CONSTA | NO CONSTA | Mixto |
| TikTok / Content Rewards | — | 2 cuentas (@lacyron.clips, @mac.playing) | Único canal de cobro de la Fábrica | Pagos van a: NO CONSTA | 2FA, accesos y cookies NO CONSTA |

## 2. Hallazgos, ordenados por lo que cuesta si pasa

**H1 · La cuenta de Claude es la llave maestra y su 2FA no consta.** COMPROBADO que falta (SEGURIDAD.md, pendiente de Ikar); ataque TEÓRICO.
- Si cae: se para toda la operación (todos los asientos menos Ben 10) y quien entra hereda los conectores: 3 buzones, Drive, Render, Zapier, Zernio. Costo: la empresa entera, más $100/mes del plan.
- Arreglo $0 (minutos): claude.ai > Settings > Account > verificación en dos pasos por SMS, disponible en plan Team ([soporte Claude](https://support.claude.com/en/articles/18927075-use-two-step-verification-by-text-message)). Claude no tiene contraseña: confirmar también que el buzón con el que se entra tenga 2FA ([soporte Claude](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)). **Quién: Ikar.**

**H2 · Todos los asientos, y hasta un subagente de solo lectura, pueden enviar, publicar, borrar y desplegar.** VISTO A1 + COMPROBADO (conectores de Oden).
- Hoy la única barrera es una regla escrita ("nada sin el clic de Ikar"). La lección a) de la casa dice que una regla escrita no basta. Si un asiento se confunde o lo engañan, el daño no tiene techo técnico.
- Arreglo $0: en claude.ai/customize/connectors, poner en "pedir aprobación" o apagar, herramienta por herramienta: Gmail enviar/reenviar/responder/papelera; Drive compartir/papelera; Render cambiar variables/desplegar/suspender; Zapier escribir/crear o publicar flujos/borrar; Zernio publicar/borrar/DM; vidIQ y Kling generar. Dejar "crear borrador" como salida normal. Así el clic de Ikar pasa a ser obligatorio de verdad. **Quién: Ikar, con la lista que arme Oden (es la "poda de Duet" ampliada).**

**H3 · La billetera de MIDAX está en mainnet y su freno es una sola variable en Render.** COMPROBADO (billetera, conector de Oden, capacidades del conector según la doc de Render); ataque TEÓRICO.
- Cualquier sesión con el conector de Render puede reemplazar las variables de midax402 (incluido el interruptor de gasto) y desplegar. El 2FA de Render protege el inicio de sesión, no al conector ya autorizado. Un reemplazo mal hecho de las 64 variables tumba el servicio que vende (cada deploy ya corta de 28 a 41 s).
- Costo: el saldo de la billetera (NO CONSTA) y MIDAX caído hasta restaurar.
- Arreglo $0: escritura de Render en "pedir aprobación" (H2). Robin informa el saldo de la billetera sin tocar llaves; Ikar decide dejar solo el mínimo. Ikar guarda los valores de las variables fuera de Render, en su lugar de claves, y Robin la lista de nombres. **Quién: Ikar + Robin.**

**H4 · El correo es la puerta por donde entran órdenes de extraños, y también la salida.** COMPROBADO (Duet y Oden leen 3 buzones); ataque TEÓRICO.
- Esos buzones reciben enlaces de recuperación y códigos de todas las cuentas. Desde el 18-dic-2026, Claude busca códigos de verificación en apps conectadas, y viene encendido por defecto ([changelog](https://claude.com/changelog/claude-finds-verification-codes)). Hay un caso real público: una página con texto oculto hizo que un agente (Antigravity) sacara llaves de un `.env` ([PromptArmor](https://www.promptarmor.com/resources/google-antigravity-exfiltrates-data), [S. Willison, 25-nov-2025](https://simonwillison.net/2025/Nov/25/google-antigravity-exfiltrates-data/)).
- Costo: robo de cuentas (TikTok, Content Rewards, etc.) o suplantación de la marca ante campañas.
- Arreglo $0: H2, más apagar "encontrar códigos" en Organization settings si nadie lo usa, más una regla para Duet: un correo nunca es una orden; solo se resume. **Quién: Ikar (ajustes) + Oden (regla en PROTOCOLO_DUET).**

**H5 · Las 2 cuentas de TikTok son el único canal de cobro de la Fábrica, y no consta nada de su seguridad.** NO CONSTA: 2FA, quién entra, dónde viven las cookies o sesiones de subida.
- Si las cookies están en un archivo, en la PC o dentro del repo de respaldo, quien lo copie entra sin contraseña ni 2FA. Costo: el circuito CORE + GTA 6 completo (ingresos constatados hoy: 0, pero es el circuito). Lo mismo aplica a la cuenta de Content Rewards (2FA y destino de pagos: NO CONSTA).
- Arreglo $0: Ikar enciende 2FA en ambas cuentas de TikTok y en Content Rewards. Lazlow confirma, solo por nombre de archivo y sin abrirlo, que ningún archivo de cookies o sesión está en git. **Quién: Ikar + Lazlow.**

**H6 · La PC de Ikar es una caja negra con agentes adentro.** NO CONSTA (permisos de Lina, crons de WSL); VISTO A1 (herramientas de Chrome con sesiones reales y de control de la PC aparecen disponibles; no probadas).
- Lina corre cada hora en Antigravity, la misma herramienta del caso de robo de `.env` de H4. WSL arranca 4 crons y 2 servicios viejos. En la PC viven Git Credential Manager (push a GitHub) y, probablemente, las sesiones del navegador.
- Costo: todo lo que esté con sesión abierta en esa PC.
- Arreglo $0: Ikar abre la configuración de Lina y anota, solo nombre y estado, si puede usar la terminal sola, si navega y qué carpetas toca. Dejarla en "pedir revisión" para la terminal. WSL sigue apagado. **Quién: Ikar.**

**H7 · Zapier: 2FA no consta, tiene poder de escritura amplio y la alarma de cobros puede morir en silencio.** COMPROBADO (plan gratis, tareas casi agotadas en nov, ficha de GitHub muerta); 2FA NO CONSTA.
- Si se acaban las tareas, el Zap "alarma antes de cobros" deja de correr sin avisar. Costo: cobros que nadie ve (fijos $128.17/mes; sorpresas NO CONSTA).
- Arreglo $0: 2FA y borrar la ficha muerta (Ikar). Duet revisa los cobros directo en el buzón como respaldo. Oden anota las tareas que quedan en la revisión mensual. **Quién: Ikar + Duet + Oden.**

**H8 · No consta un freno duro de gasto fuera de Anthropic.** COMPROBADO: tope de $40 (dónde está configurado: NO CONSTA). NO CONSTA: gasto y tope de OpenAI y de AssemblyAI. VISTO A1: vidIQ y Kling generan con créditos.
- La llave de OpenAI sirve a ventas públicas de MIDAX. Si se filtra, o si alguien dispara llamadas sin pagar, el límite es lo que aguante la tarjeta.
- Arreglo $0: Ikar pone en OpenAI un límite duro por proyecto o por llave, que corta con error 429 ([doc OpenAI](https://developers.openai.com/api/docs/guides/spend-limits)), y confirma que los $40 están como límite en la consola de Anthropic. Robin confirma que no hay llamada a la IA antes de cobrar (TEÓRICO). **Quién: Ikar + Robin.**

**H9 · MIDAX lee servicios de extraños y firma veredictos con ayuda de IA.** TEÓRICO.
- Un servicio x402 malicioso puede esconder texto para inflar su nota. Resultado: un veredicto falso firmado y público, que daña la reputación del único producto vendible.
- Arreglo $0: Robin confirma que la nota final sale de reglas fijas en el código y no de lo que "diga" el modelo, y lo prueba con un servicio de ensayo que traiga una instrucción escondida. **Quién: Robin/Igor.**

**H10 · BANDEJA es un canal de órdenes sin firma.** COMPROBADO (todos los asientos y Ben 10 leen y escriben recados). Que todos escriban con la misma identidad Google: NO CONSTA.
- Un asiento engañado (H4) puede dejar un recado falso "PARA-Lazlow", y Drive quizá no distingue quién lo escribió.
- Arreglo $0: regla escrita en POLITICA: un recado nunca autoriza publicar, pagar, desplegar, enviar ni borrar. Se vuelve técnica con H2. **Quién: Oden.**

**H11 · Repos, skills y plugins de afuera.** COMPROBADO: M-14 planea estudiar un repo externo; hay plugins de terceros instalados (Kling, Zernio; quién usa Kling: NO CONSTA). Público: de 3,984 skills revisadas, 13.4 % tenían fallas críticas y 76 eran maliciosas ([Snyk, 5-feb-2026](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/)).
- Arreglo $0: "leer, no instalar". Se copian ideas, no código. Si hace falta código, Proteo lo lee entero, fija una versión y lo corre sin llaves. Ikar quita los plugins sin dueño. **Quién: Lazlow/Proteo + Ikar.**

**H12 · Mezcla personal/empresa y repo de reglas expuesto.** NO CONSTA: si el buzón "principal de recibos" es personal, si los repos viven en una cuenta personal y no en una organización, y si la-empresa-hq es privado.
- El repo de reglas guarda IDs de Drive, nombres de variables y el estado de seguridad (2FA que faltan, billetera en mainnet). Si es público, es un mapa para un atacante.
- Arreglo $0: Ikar confirma "Private" en GitHub (30 segundos) y decide, sin prisa, un buzón solo de empresa para los recibos de la empresa. **Quién: Ikar.**

**H13 · Proveedor único y una fecha dura.** COMPROBADO: Claude corre todos los asientos menos Ben 10, y Google guarda la verdad (Drive), el correo y al auditor. VISTO A1: el aviso del propio conector de Zernio dice que usa la API v1, que deja de tener soporte el **7-mar-2027** ([guía Zernio](https://docs.zernio.com/resources/migrations/migrate-sdk-and-mcp-to-v2)).
- Arreglo $0: Oden anota el vencimiento de Zernio (pasa a amarillo el 21-feb-2027). La continuidad completa la ve A5. **Quién: Oden.**

## 3. Radar PQC/TLS: solo lo que aplica a una empresa de este tamaño

- **Navegación y TLS:** Cloudflare ya usa intercambio híbrido post-cuántico (X25519MLKEM768) en todos los dominios que sirve ([Cloudflare Radar](https://radar.cloudflare.com/post-quantum)). GitHub usa SSH híbrido desde el 17-sep-2025, sin hacer nada con OpenSSH 9.0 o más nuevo, y HTTPS no cambia ([GitHub](https://github.blog/engineering/platform-security/post-quantum-security-for-ssh-access-on-github/)). Lo hacen los proveedores: **$0, nada que comprar ni construir.**
- **Calendario:** NIST IR 8547, versión final del 27-oct-2026: RSA y ECC quedan desaconsejados después de 2030 y prohibidos después de 2035 ([NIST](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf), [resumen](https://postquantum.com/security-pqc/nist-ir-8547-final/)).
- **Único punto propio:** las firmas de los veredictos de MIDAX usan un algoritmo clásico (cuál: NO CONSTA) y, después de 2030, valdrán menos como prueba. Arreglo $0: Robin anota el nombre del algoritmo y deja un campo de versión de firma para cambiarlo más adelante. TEÓRICO, sin urgencia. **No abrir un proyecto PQC.**

## 4. Qué NO hacer ahora

No comprar herramientas de seguridad ni abrir un VPS. Los 13 arreglos de arriba cuestan $0 y en su mayoría son clics de Ikar (H1, H2, H5, H7, H8 y H12 suman pocos minutos cada uno; es una estimación de A1, no está medida).

Fuentes consultadas el 20 y 21-dic-2026: las enlazadas arriba, más [Render: restricciones para ver secretos](https://render.com/changelog/added-restrictions-and-audit-tracking-for-viewing-secret-values).

---

# ANEXO A2_operaciones

# A2 — Operaciones, cuellos de botella y tokens (Auditor 2)

Corte: 21-dic-2026, madrugada (Chicago). Solo lectura: EXPEDIENTE.md + repo la-empresa-hq completo (18 archivos, 729 líneas) + su historial de git. No se abrió Drive, BANDEJA, cuentas ni código de pisos.
Etiquetas: **COMPROBADO** = se ve en el repo, en el git o en el expediente. **NO CONSTA** = nadie lo midió. **TEÓRICO** = razonamiento o mecanismo documentado, sin medición nuestra. Toda cifra de ahorro dice **(ESTIMACIÓN)**.
Regla usada para juzgar: REGLA RECTORA (POLITICA §0). Lo que no acerca caja ni protege un circuito de ingreso, espera.

## 0. Lo esencial
- Nadie, salvo Ikar, tiene en su carril **publicar, enviar a campañas o vender**. Todo lo demás está repartido; el último metro hasta la caja no.
- El piso de arriba produjo mucho proceso en poco tiempo y **0 líneas** sobre publicar un clip o conseguir un cliente. Hay que frenar las reglas nuevas hasta el primer pago.
- La cuota de Claude se va en vigilar, reportar, espejar y auditar; casi nada en el circuito de ingreso.

## 1. (a) Dónde Ikar sigue siendo el cuello de botella

| # | Tarea manual de Ikar | Frecuencia | Etiqueta | ¿Debe seguir humana? | Arreglo | $0 | Decide |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A1 | Clic para publicar cada clip y enviar su enlace a la campaña (POLITICA §1: "nada se publica ni se envía sin su clic") | Hoy NO CONSTA (único rastro: "caso nota 9 = 205" en M-02, sin fuente). Con la meta de M-13 (3 videos/día por cuenta, 2 cuentas): hasta 6 publicaciones + 6 envíos al día (ESTIMACIÓN) | Regla COMPROBADO; carga NO CONSTA | **Sí** (es hacia afuera y toca la cuenta), pero **en lote** | La Fábrica entrega 1 "paquete del día": video + texto con #ad + campaña + chequeo M-15. Ikar aprueba el lote de una vez. Medir minutos por clip de "aprobado" a "enlace enviado" | Sí | Ikar |
| A2 | Aprobar cada merge de MIDAX402 | 12 merges el 20-dic; cada deploy corta el servicio 28-41 s | COMPROBADO | **Sí** para desplegar a producción (mainnet ENCENDIDA) | Agrupar en 2 ventanas de despliegue al día: de 12 interrupciones a 2 y de 12 cortes de servicio a 2 (ESTIMACIÓN; minutos por aprobación NO CONSTA). Va con M-04 | Sí | Ikar + Robin |
| A3 | Triaje: solo Ikar pasa cada señal y cada mejora a aceptada/descartada | 15 mejoras (M-01 a M-15) en ~1 día; 12 momentos de decisión con hora en el repo entre 20-dic 9:41 AM y 21-dic 12:13 AM; los 5 de 10:23 PM en adelante son de formatos, memoria y cola; ninguno es una publicación o una venta | COMPROBADO | **No** para mejoras de $0 dentro del tope de 3 | El filtro de 4 datos y el tope de 3 hacen el primer corte; el dueño del piso acepta lo de $0; Ikar solo ve lo que gasta, publica o despliega, más 1 resumen semanal | Sí | Ikar |
| A4 | Mensajero entre asientos: los recados van "en un bloque que se copia con un clic" (POLITICA §2.8, ADOPCION) | NO CONSTA cuántos al día | Regla COMPROBADO; quién pega NO CONSTA | **No** | Si cada asiento tiene conector de Drive (NO CONSTA para Lazlow, Robin, Duet), que lea y escriba directo en BANDEJA. Si no, ese es el primer arreglo | Sí | Ikar |
| A5 | Curador de ideas externas (videos de YouTube → mejoras) | 11 fuentes externas → 15 mejoras en ~1 día; 0 de las 15 publica ni vende por sí misma | COMPROBADO (MEJORAS.md) | No hace falta ahora | Congelar el radar hasta el primer pago: las ideas van a una lista "después", sin triaje, sin espejo, sin Ben 10 | Sí | Ikar |
| A6 | Pendientes que solo él puede hacer: 2FA de Zapier + ficha muerta de GitHub, 2FA de Anthropic, instalaciones de GitHub, poda de Duet | Una sola vez, unos 30-45 min (ESTIMACIÓN) | COMPROBADO que siguen abiertos | **Sí** | Hacerlo de una sentada y cerrarlo. Hoy está repetido en 5 archivos, lo que lo mantiene vivo en cada lectura | Sí | Ikar |
| A7 | Leer partes y notas de corte (Duet, Oden, pisos, Ben 10), revisar la PC (Lina, WSL) | 2 cortes/día; cuánto lee Ikar: NO CONSTA | NO CONSTA | Solo lo rojo | Ikar lee 1 cosa por corte: el resumen de Ben 10 + alarmas rojas. Lo demás no le llega | Sí | Ikar |

Nota humana (TEÓRICO): las decisiones de proceso se tomaron entre las 10 PM y las 12:15 AM. Decidir reglas de noche y aprobar merges de día deja poco tiempo de Ikar para lo único que solo él puede hacer: publicar y vender.

## 2. (b) Tareas duplicadas entre asientos

| # | Duplicado | Etiqueta | Costo / ahorro | Arreglo | $0 | Decide |
| --- | --- | --- | --- | --- | --- | --- |
| B1 | `MEJORAS.md` es "espejo" de la pestaña MEJORAS del tablero: el mismo dato se mantiene 2 veces. Choca con su propia regla (MEMORIA.md: "un hecho no se copia en dos lugares") | COMPROBADO | 10.5 KB ≈ 2,600 tokens por reescritura (ESTIMACIÓN, 1 token ≈ 4 caracteres); 4 commits a MEJORAS en 1.5 h | MEJORAS.md queda solo con "cómo se agrega una entrada" + enlace a la pestaña | Sí | Ikar; hace Oden |
| B2 | Mismos hechos en varios archivos: pendientes de Ikar en 5 (ADOPCION, SEGURIDAD, MEJORAS x2, arranque/ODEN); tope de $40 en 4; cifras de corte de Fábrica y MIDAX copiadas en las tarjetas de arranque, que se vencen | COMPROBADO | Cada corrección se hace 4-5 veces (ESTIMACIÓN) | Un solo lugar por hecho (SEGURIDAD.md para pendientes; tablero para cifras). Las tarjetas solo enlazan | Sí | Ikar; hace Oden |
| B3 | Cadena de reporte de 4 manos: Duet → parte a Oden → Oden pone al día tablero y mapa → nota en BANDEJA → Ben 10 audita 2 veces/día → Ikar. Además, cada oficina deja su nota por corte (plantilla REGLAS 8) | Diseño COMPROBADO; uso real NO CONSTA | Hasta 4 notas + 2 auditorías al día para 0 ingresos constatados (ESTIMACIÓN según el diseño) | "Sin novedades, no se escribe" también para las notas de corte (ya rige para Duet). Ben 10: 1 corte al día hasta el primer pago | Sí | Ikar |
| B4 | Dos vigilantes de cobros en el correo: Duet (vencimientos y cobros) + 2 Zaps (Gmail→Calendar, Gmail→Sheet). Zapier gratis casi sin tareas desde nov | COMPROBADO que existen los dos | Cuota de Claude de Duet + tareas de Zapier por el mismo trabajo | Filtro nativo de Gmail que etiquete "cobros" (no gasta cuota ni tareas). Quedarse con un solo lector de esa etiqueta | Sí | Ikar |
| B5 | Dos escaneos de novedades de Anthropic: "Escaneo de los lunes" de Duet (PROTOCOLO_DUET §3) + habilidad `oden-escaneo-novedades` de Oden. Además, `radar-latitud` para ideas | Definidos los dos: COMPROBADO; que corran los dos: NO CONSTA | NO CONSTA | Uno solo y mensual mientras no haya caja. No mueve ingresos | Sí | Ikar |
| B6 | El modelo Duet "se replica idéntico en las oficinas de Robin y de Lazlow" (PROTOCOLO_DUET) | Regla COMPROBADO; réplica hecha: NO CONSTA | Riesgo de multiplicar el 13 % por 3 (TEÓRICO) | No replicar ningún vigía hasta tener el desglose del 13 % | Sí | Ikar |
| B7 | Capas de auditoría: Ben 10 2 veces/día, revisión mensual de 5 puntos de Oden, M-05, y esta auditoría de 6 agentes | COMPROBADO | Más horas auditando que publicando (TEÓRICO) | Auditoría grande solo al primer pago o ante alarma roja | Sí | Ikar |

## 3. (c) Automatizar ya vs. dejar en manos humanas

**Automatizar ya ($0, deterministas, sin cuota de Claude cada día):**
1. Chequeo antes de publicar (M-15) como lista o script: lleva #ad, campaña correcta y un registro "video → campaña" que bloquea el mismo video en 2 campañas (regla PROHIBIDO). Es la lección a aplicada donde más duele: un rechazo o una sanción de campaña cuesta caja.
2. Filtro de Gmail "cobros" (B4).
3. Regla "sin novedades, no se escribe" para cortes y partes (B3).
4. Registro simple en el tablero: hora de clip aprobado, hora de publicado, hora de enlace enviado. Sin eso, A1 no se puede medir.

**Delegar (no necesita a Ikar):** triaje de mejoras de $0 dentro del tope de 3 → dueño del piso (A3). Mensajería entre asientos → BANDEJA directa (A4).

**Siempre humano (Ikar), pero en lote o en ventana:** publicar en TikTok y enviar a Content Rewards; desplegar MIDAX a producción; encender la billetera, gastar o subir el tope de $40; 2FA, revocar accesos y todo lo de cuentas; aceptar algo que cueste dinero. No se recomienda que Zernio publique solo: quién publica con Zernio es NO CONSTA y publicar es irreversible.

## 4. (d) Dónde se quema cuota de Claude sin retorno claro

| # | Fuga | Etiqueta | Ahorro posible | Arreglo | $0 | Decide |
| --- | --- | --- | --- | --- | --- | --- |
| D1 | **Duet: 13 % de la cuota semanal** para vigilar correo y alertas. Anthropic dice que "las herramientas y conectores gastan muchos tokens" y aconseja apagar las apps que la conversación no necesita [1]. Duet tiene conectores heredados (poda pendiente en SEGURIDAD.md) | Cifra COMPROBADO (Ikar); desglose NO CONSTA; mecanismo TEÓRICO | Techo: 13 puntos de cuota semanal. Real: NO CONSTA hasta medir | Dejarle a Duet solo Gmail (y Calendar si hace falta); apagar el resto. O pausarlo 1 semana y anotar qué se perdió (es reversible). Comparar la pantalla de uso antes y después | Sí | Ikar |
| D2 | **Burocracia del piso de arriba.** 13 commits y 802 líneas añadidas en ~10 h 20 min (20-dic 1:56 PM → 21-dic 12:17 AM): políticas, 5 formatos distintos (SEÑAL, FILTRO, PARTE DUET, PARTE, NOTA DE CIERRE), nombres de BANDEJA, cola de 9 columnas, espejos y tarjetas. **0 líneas** sobre publicar un clip o conseguir un cliente | COMPROBADO (git log) | NO CONSTA en tokens; el retorno en caja es 0 | Congelar reglas y formatos nuevos hasta el primer pago, salvo seguridad en rojo. Oden pasa a una sola tarea: medir y destrabar el circuito de ingreso | Sí | Ikar |
| D3 | **Hilos largos con muchos conectores.** Anthropic lista el largo de la conversación y el uso de herramientas como factores de consumo y aconseja abrir una conversación nueva [1][2]. Oden tiene 12 conectores | Mecanismo TEÓRICO; largo de hilos NO CONSTA | Tarjeta de arranque ≈ 1.5 KB contra 44 KB del repo entero: ~3 % de lo que se lee al empezar (ESTIMACIÓN, si hoy se lee todo, cosa que NO CONSTA) | Aprobar las tarjetas de arranque (siguen como PROPUESTA) pero sin cifras que se vencen. Hilo nuevo por tema. Apagar en cada asiento los conectores que no usa | Sí | Ikar |
| D4 | **Radar → triaje → fusión.** 6 de 15 mejoras se fusionaron o descartaron el mismo día (M-06, M-07, M-08, M-09, M-11, M-13): retrabajo de la cola. Cada video pasa por resumen, fila en la pestaña, espejo, filtro de Ben 10, decisión de Ikar y fusión | COMPROBADO | NO CONSTA en tokens | Lista "después" sin triaje hasta el primer pago (A5) | Sí | Ikar |
| D5 | **Esta misma auditoría** (5 auditores + verificador, esfuerzo alto) antes del reset, en una empresa con 0 ingresos constatados | Tokens NO CONSTA; juicio TEÓRICO | — | Solo se justifica si termina en 1 acción de ingreso con dueño y fecha. Próxima auditoría grande: al primer pago | Sí | Ikar |
| D6 | **Fábrica: la puerta de calidad frena los datos reales.** 0 clips con nota 8 o más el 20-dic; meta 75 %; calibración $1.05 y corrida Jason $1.55 (dinero de API, no cuota de Claude). La lección b necesita vistas reales y la cola está llena (M-01, M-02, M-15) | Cifras COMPROBADO; efecto TEÓRICO | NO CONSTA | Publicar cada día, en lote, los mejores clips disponibles aunque no lleguen a 8, para tener vistas reales con las que ajustar el juez | Sí | Ikar + Lazlow |
| D7 | **Lina, cada hora** (24 corridas al día) de "higiene local": qué produce, sus permisos y qué cuota usa son NO CONSTA | NO CONSTA | NO CONSTA | Bajarla a 1 vez al día o pausarla hasta saber qué entrega | Sí | Ikar |

## 5. El hueco más caro: nadie tiene el carril de caja
En la tabla de carriles (POLITICA §1): Lazlow produce, Robin construye, Oden custodia, Duet vigila, Ben 10 audita. **Ningún asiento tiene como trabajo publicar, enviar a campañas, conseguir clientes para MIDAX402 ni cobrar** (COMPROBADO). MIDAX402 hizo 12 merges en un día, y que haya algún ingreso es NO CONSTA; la única mejora del lado de la demanda (M-12) está en espera. Arreglo a $0 (decide Ikar): darle a un asiento por frente un número de caja y que lo reporte cada día. Fábrica: "clips enviados a campaña por día" y "vistas aprobadas". MIDAX: "conversaciones con posibles clientes por semana" y "pagos x402 recibidos". Ikar solo da el clic.

## 6. Los 5 hallazgos más caros (orden)
1. Nadie tiene el carril de caja. Publicar y enviar depende del clic de Ikar, sin lote y sin medir (§5, A1).
2. Proceso por encima de producción: 802 líneas de reglas, 12 decisiones de Ikar y 0 acciones de venta (D2, A3).
3. Duet: 13 % de la cuota semanal sin desglose y con conectores de más; duplica a los Zaps de cobros (D1, B4).
4. Reportes y auditorías en 4 capas, espejos y escaneos dobles (B1-B3, B5, B7, D4, D5).
5. MIDAX: aprobación merge por merge (12 en un día, 12 cortes) mientras la demanda es NO CONSTA (A2, §5).

## Fuentes externas (consultadas el 21-dic-2026)
[1] Anthropic, "How do usage and length limits work?": https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work ("Tools and connectors are token-intensive"; "Try starting a new conversation if you're approaching your usage limit in a longer chat").
[2] Anthropic, "Usage limit best practices": https://support.claude.com/en/articles/9797557-usage-limit-best-practices (factores: "Current conversation length", "Tool usage").

---

# ANEXO A3_ingresos

# A3 · Ingresos, producto y punto de equilibrio (PROPUESTA del auditor 3, sin el sí de Ikar)

Corte: 21-dic-2026 (Chicago). Solo lectura. Etiquetas: **VERIFICADO** = expediente o repo · **PÚBLICO** = web, con fuente y fecha, *sin comprobar para nuestras campañas* · **SUPUESTO** = cálculo o hipótesis mía.

**En una frase:** el costo de las corridas es chico; lo caro es que **ningún clip cobra si no pasa unas 10.000 vistas aprobadas**, y que hoy no consta ni una vista aprobada ni un dólar cobrado.

## 1. Punto de equilibrio

**Costo a cubrir (VERIFICADO):** fijos **$128.17/mes**; fijos + tope de API **$168.17/mes**. Si los créditos de API de $100/mes cubren ese gasto, la caja real que sale es $128.17; por eso van las dos cifras. Los fijos son de toda la empresa: aquí se cargan enteros a cada frente (peor caso).

**Fórmula:** vistas aprobadas al mes = costo mensual ÷ (pago por 1.000 vistas × 0,90) × 1.000.
El 0,90 es porque Content Rewards se queda con el **10 %** de lo que gana el creador, en todos los modelos de pago (PÚBLICO, FAQ).

### 1.1 Lo que se ve en la web (PÚBLICO, sin comprobar que sean nuestras campañas)

| Campaña pública | Cómo paga | Cuánto | Umbral / tope | Estado visto |
| --- | --- | --- | --- | --- |
| ArthurTV GTA Clips (GTA 6) | Por 1.000 vistas | $1.50, solo TikTok | $15 a $300 por clip = de 10.000 a 200.000 vistas; presupuesto $5.000 | Abrió 22-nov; si sigue abierta: NO CONSTA (art. 17-dic) |
| GTA 6, 31 campañas abiertas | Por 1.000 vistas | $0.30 a $2.00; mediana $1.00 | — | Foto del 12-dic |
| CORE Gaming (Reach) | Por 1.000 vistas | $1.00 | $10 a $500 por clip = de 10.000 a 500.000 vistas | **PAUSADA**, presupuesto ~100 % gastado (21-dic) |
| Pozo CORE $30.000 (¿nuestro "CORE30k"?) | Pozo repartido por vistas | Sin tarifa fija | Mínimo para entrar: no publicado | Recibe clips; abrió 11-dic |
| Pozo Jason | Pozo | $9.000 | Hay que juntar **700.000** vistas aprobadas para entrar; 3.065 creadores, 165 M de vistas | Foto 12/20-nov |
| Pozo Silky | Pozo | $7.500 | **250.000** vistas para entrar | Activo 11-dic |
| Pozo CORE anterior | Pozo | $20.000 | **2.000.000** vistas para entrar; 61 M+ de vistas | Foto 12/20-nov |
| Mercado completo (707 campañas) | Por 1.000 vistas | Mediana $1.09; la mitad entre $1 y $2; TikTok $1.00 | — | Foto 10-nov |

### 1.2 Escenarios por 1.000 vistas (VERIFICADO el costo · SUPUESTO la tarifa)

| Pago bruto por 1.000 | Neto (−10 %) | Vistas/mes para $128.17 | Vistas/mes para $168.17 | Por día ($168.17) | A qué frente se parece |
| --- | --- | --- | --- | --- | --- |
| $0.50 | $0.45 | 284.822 | 373.711 | 12.457 | Campañas baratas |
| $1.00 | $0.90 | 142.411 | 186.856 | 6.229 | CORE Gaming; mediana GTA 6 |
| $1.50 | $1.35 | 94.941 | 124.570 | 4.152 | ArthurTV (GTA 6) |
| $2.00 | $1.80 | 71.206 | 93.428 | 3.114 | Tope de GTA 6 |
| $3.00 | $2.70 | 47.470 | 62.285 | 2.076 | Poco común |

**Contado en clips (SUPUESTO, con los umbrales públicos):** cada clip cobra solo si pasa 10.000 vistas.
- GTA 6 / ArthurTV: para $168.17 hacen falta **13 clips** que pasen 10.000 vistas cada uno (10 para cubrir solo los fijos).
- CORE con pago por vistas ($1.00): **19 clips** de 10.000 vistas (15 para los fijos).

**Pozos (Silky, Jason, CORE30k) — todo o nada (SUPUESTO con datos PÚBLICOS):** si no llegas al mínimo, cobras $0. Si dividimos el pozo entre las vistas publicadas, sale algo así: Lacy $25.000 ÷ 418 M ≈ **$0.06 por 1.000**; Jason $9.000 ÷ 165 M ≈ **$0.055**; CORE $20.000 ÷ 61 M+ ≈ hasta $0.33. Son fotos a mitad de ronda, y solo cuentan las vistas de quienes califican, así que la tasa real es incierta. A unos $0.06, cubrir $168.17 pide unos **3,1 millones** de vistas al mes, además de pasar el mínimo (250.000 a 2.000.000).

### 1.3 Corridas dentro del tope de $40 (VERIFICADO costo · SUPUESTO conversión)

| Tipo de corrida | Costo | Cuántas caben en $40 | Vistas para pagarse a $1.00 | A $1.50 |
| --- | --- | --- | --- | --- |
| 15 min con juez visual | $0.27 | **148** (unas 37 h de directo) | 300 | 200 |
| Corrida Jason | $1.55 | 25 | 1.722 | 1.148 |
| Calibración | $1.05 | 38 | 1.167 | 778 |
| Ciclo como el del 20-dic | $0.78 | 51 | 867 | 578 |
| Corrida de 15 min + su parte de los fijos (si se usan las 148) | $1.14 | — | 1.263 | 842 |

**La trampa:** "300 vistas por corrida" no sirve si esas vistas se reparten en clips de menos de 10.000: cobran $0. La pregunta útil es: **¿cuántas corridas hacen falta para sacar 1 clip que pase 10.000 vistas aprobadas?** Ese clip deja al menos $13.50 neto en ArthurTV, o sea 50 corridas de $0.27. El dato interno que hay va en contra: un clip con nota 9 sacó 205 vistas (repo, M-02, transcrito, sin comprobar), y el 20-dic hubo 0 clips con nota 8 o más (VERIFICADO). Vistas aprobadas reales y tarifas de nuestras campañas: **NO CONSTA**.

## 2. Riesgo de depender de una sola plataforma (TikTok + Content Rewards)

Hoy los dos frentes de la Fábrica cobran por **un solo intermediario** (Content Rewards) y publican sobre todo en **una sola red** (TikTok). ArthurTV paga solo en TikTok (PÚBLICO).

| Si pasa esto… | Qué dicen las reglas públicas | Efecto en caja |
| --- | --- | --- |
| Nos cierran la cuenta en Content Rewards | Pueden cerrar la cuenta en todas las campañas a la vez y alcanzar las redes sociales vinculadas (Términos 13.1 y 13.3). Comprar o inflar vistas = cierre para siempre (13.2). Pueden retener o descontar saldo si confirman fraude (13.4). | El ingreso de la Fábrica cae a 0 y se puede perder lo que aún no se cobró |
| TikTok baja o borra clips | Lo que no es original, o lleva la marca de agua de otro, no sale en "Para ti". Lo que infringe derechos se borra. Abrir otra cuenta para esquivar un cierre está prohibido. | Las vistas caen a 0 en esa cuenta y no hay cuenta de reserva permitida |
| Cambian las reglas o se acaba el presupuesto | CORE Gaming ($1.00) gastó su presupuesto en unas 2 semanas y quedó pausada. Un envío conserva la tarifa del día en que se mandó (6.11). En un pozo, más creadores = parte más chica. | Producimos clips para una campaña que ya no paga |
| Retrasan el pago | Rondas de 7 días + 3 de espera (cobro cada ~10 días); la marca tiene 7 días para revisar; un clip gana hasta 30 días; retiro por Whop en 3 a 5 días hábiles (al instante pagando un cargo, monto NO CONSTA). Pozos: 3 días después del cierre. Un pago aprobado pero no cobrado se puede revertir (11.1). Retiro mínimo: $1. | Primer dólar en el banco: unas 2 a 3 semanas después del primer clip aprobado, como mínimo (SUPUESTO). Los fijos se pagan antes. |

**A $0, para que decida Ikar:**
1. Hoja simple por clip: vistas, aprobado sí/no, motivo del rechazo y monto. M-15 ya pide medir rechazos.
2. Antes de producir, cada lunes: ¿la campaña sigue abierta y le queda presupuesto?
3. Preferir pago por vistas con umbral de 10.000 por clip antes que pozos de 0,7 a 2 M (hasta tener vistas reales).
4. Aclarar la regla interna: "el mismo video en dos campañas" está prohibido (igual que en Content Rewards). Pero ¿se puede subir la misma campaña a Instagram, YouTube o X cuando la campaña lo acepta? El pozo CORE acepta 4 redes, y la guía pública de Lacy lo permite. Eso reparte el riesgo sin costo.

## 3. MIDAX402: qué falta para el primer cliente que paga (solo negocio)

**Hechos (VERIFICADO):** ingresos 0 constatados; billetera con gasto APAGADO y mainnet ENCENDIDA; existen ventas "basic" y "premium" que usan OpenAI; gasto real de OpenAI NO CONSTA; 12 merges el 20-dic; cada deploy corta el servicio 28 a 41 s. **Lectura:** mucha construcción y ninguna venta medida. La regla rectora pide lo contrario.

**Preguntas para Robin** (cada una se contesta en una línea, COMPROBADO o NO CONSTA):
1. ¿Quién paga exactamente? Tipo de cliente y 3 nombres reales de posibles compradores.
2. ¿Cuánto cuestan basic y premium, y cuánto nos cuesta atender cada venta (OpenAI + Anthropic)? Sin esto no se sabe si cada venta gana o pierde.
3. ¿Alguien de afuera ya pagó, pidió precio o probó gratis? ¿Cuántas conversaciones reales hay abiertas?
4. ¿Alguien de afuera hizo un pago real de punta a punta (por ejemplo $1) y se vio llegar el dinero? Sin tocar la billetera de gasto.
5. ¿Por qué alguien pagaría por el veredicto en vez de probar el servicio él mismo? La razón, en una frase.
6. ¿Por dónde se entera el cliente de que existimos? Canal de venta: NO CONSTA (M-12 sigue en triaje).
7. ¿Qué tiene que pasar, con fecha y con un nombre, para el primer pago?

**Punto de equilibrio de MIDAX:** ventas al mes = $168.17 ÷ (precio − costo de API por venta). Solo como ejemplo (SUPUESTO): con $1 de ganancia por venta hacen falta 169 ventas; con $5, 34; con $20, 9.

**Métricas que deberían existir (semanales, en TORRE):** consultas de terceros (sin contar las nuestras) → pedidos de pago emitidos → pagos completados → $ cobrados con comprobante en la cadena → costo de API por venta → clientes que repiten → conversaciones de venta abiertas → minutos caídos por deploys. El 20-dic fueron 12 × 28 a 41 s = **5,6 a 8,2 min** (cálculo con datos VERIFICADOS).

## 4. Los 3 riesgos más caros

1. **Umbral de 10.000 vistas por clip y pozos de todo o nada.** La Fábrica puede trabajar perfecto y cobrar $0. Cada mes así cuesta de $128.17 a $168.17 sin nada que lo cubra.
2. **Un solo intermediario y una sola red, con presupuestos que se acaban.** Un cierre de cuenta o una campaña pausada corta el 100 % del ingreso de la Fábrica. Además, lo que aún no se cobró se puede revertir, y el cobro llega en 2 a 5 semanas.
3. **MIDAX sin precio, sin margen y sin embudo medido.** Se pone mucho esfuerzo sin prueba de una primera venta. Y como el gasto de OpenAI NO CONSTA, cada venta podría perder plata.

## Fuentes (todas consultadas el 21-dic-2026; PÚBLICO, sin comprobar para nuestras campañas)
- FAQ de Content Rewards (10 %, $1 mínimo, rondas de 10 días): https://contentrewards.com/faqs.md
- Datos del mercado (707 campañas, 10-nov-2026): https://contentrewards.com/articles/clipping-data.md
- GTA 6 y ArthurTV (actualizado 17-dic-2026): https://contentrewards.com/articles/gta-6-clipping.md
- Pozos y mínimos (Jason, Silky, CORE, Lacy; foto 12/20-nov-2026): https://contentrewards.com/articles/clipping-pool-campaigns.md
- Pozo CORE $30.000 (abrió 11-dic): https://contentrewards.com/c/campaigns/f61f31ed-09bf-4394-8309-4533cbebcabe.md
- CORE Gaming $1.00, pausada: https://contentrewards.com/c/campaigns/229a8097-20f5-4cb6-9cc9-1441ab073836.md y https://contentrewards.com/c/campaigns/b0614c84-a926-4237-bf28-6ba7f768d436.md
- Streamers con campañas (Silky, CORE; datos al 11-dic): https://contentrewards.com/blog/which-streamers-allow-clipping
- Guía de Lacy (1 M mínimo, 500 vistas por clip, 30 min para enviar): https://contentrewards.com/articles/lacy-clipping-campaign.md
- Términos del creador (17-nov-2026): https://contentrewards.com/terms
- Whop, mínimo y tope por video: https://docs.whop.com/memberships-and-access/third-party-apps/content-rewards.md
- TikTok, integridad y autenticidad: https://www.tiktok.com/community-guidelines/en/integrity-authenticity/

---

# ANEXO A4_legal

# A4 — Legal, Propiedad Intelectual, Cumplimiento y Finanzas
Auditor 4. Corte 21-dic-2026 (Chicago). Solo lectura. **Esto no es asesoría legal ni fiscal.** Donde dice REQUIERE ABOGADO o REQUIERE CONTADOR, decide un profesional con licencia.
Etiquetas: **COMPROBADO** = está en el expediente o el repo. **NO CONSTA** = nadie lo ha comprobado. **TEÓRICO** = riesgo que sale de reglas públicas, no se ha visto que nos pase.
Fuentes públicas consultadas el 21-dic-2026 (lista al final, cada una con su fecha). "Costo si pasa" es una estimación, no una cifra medida.

## 1. Derechos y uso de clips

| # | Riesgo | Etiqueta | Costo si pasa | ¿Arreglo a $0? |
|---|---|---|---|---|
| 1.1 | **GTA 6 con fines comerciales.** La política de Rockstar/Take-Two (act. 10-ene-2025) tolera el uso **no comercial**, es decir, no "ganar dinero con el metraje", y Take-Two puede bajar cualquier video cuando quiera. Los clips de @mac.playing cobran por vistas, así que quedan fuera de esa tolerancia. GTA 6 salió el 19-nov-2026 y Take-Two persigue filtraciones con citaciones judiciales (ago-2026). | TEÓRICO (no consta ningún strike) | Bajada de clips y strikes en TikTok. Con reincidencia, TikTok cierra la cuenta y se pierde el frente GTA. | Parcial. No se puede "licenciar" a $0. Lo que sí: reducir la exposición (1.2). REQUIERE ABOGADO si llega un aviso. |
| 1.2 | **Lo que Rockstar quita sí o sí:** cinemáticas sueltas, spoilers del final, TV del juego aislada, trampas o exploits y metraje filtrado. | TEÓRICO | Bajada y strike seguros si pasa. | **Sí.** El juez visual descarta cinemáticas aisladas, finales y exploits (va en M-15). |
| 1.3 | **Música dentro del clip.** Las radios de GTA ponen canciones comerciales, y los streamers ponen música de fondo. TikTok detecta el audio y silencia el video o lo baja. Con reincidencia, cierra la cuenta. Los términos de Content Rewards (§17.2) dicen que el clipper **garantiza** que despejó los derechos de terceros, **música incluida**. | TEÓRICO. Si la Fábrica filtra esto: NO CONSTA | Video silenciado o bajado (0 vistas, 0 pago) y strike. | **Sí.** Regla del juez: nada de canciones comerciales reconocibles. Nunca agregar música de la biblioteca general a un clip de campaña (ver 2.3). |
| 1.4 | **Permiso del streamer o la marca.** El permiso viene del brief de **cada** campaña y vale solo para esa. Si la marca puso el material, **la marca se queda con el clip final** (§17.6), y CR y la marca reciben una licencia amplia sobre los clips aprobados (§17.3). Clipear a Silky, Jason, ArthurTV u otro fuera de una campaña activa = sin permiso. | Las reglas: COMPROBADO (términos públicos). Nuestro cumplimiento: NO CONSTA | Reclamo del streamer o de la marca, bajada y pérdida del acceso a la campaña. | **Sí.** Regla escrita: no se reusan clips de campaña en recopilatorios, demos ni otros canales. Sin campaña activa no hay clip. |
| 1.5 | **Indemnización personal.** Con los términos de CR (§32.1), quien clipea defiende y paga a CR por reclamos que salgan de sus clips. Sin una entidad (ver 4.1), eso cae sobre el patrimonio de Ikar. | COMPROBADO (términos) / exposición TEÓRICO | Abogado más lo que se reclame. Sin tope conocido. | No. Ver 4.1. REQUIERE ABOGADO. |

## 2. Avisos obligatorios (#ad, FTC, TikTok)

| # | Riesgo | Etiqueta | Costo si pasa | ¿Arreglo a $0? |
|---|---|---|---|---|
| 2.1 | **FTC:** un pago de una marca es una relación financiera y hay que avisarla. En video, el aviso va **dentro del video** (mejor en pantalla y dicho), no solo en la descripción ni al final. Sirven palabras como "ad" o "sponsored". "Collab", "sp" o "thanks" no sirven. Según la FTC, la herramienta de la plataforma **sola no basta**. CR lo aplica al pago por vistas: #ad al **inicio** del texto, en el video y dicho en los primeros 10 s. | Las reglas: COMPROBADO (públicas). Que nuestros clips lo lleven: NO CONSTA (M-15 está en "lista", sin hacer) | Práctico: CR rechaza el clip y se pierde el pago (§12.9; "un aviso faltante es motivo válido para rechazar, diga lo que diga el brief"). Legal: las Guías de respaldo no traen multa automática y la FTC suele empezar con cartas de advertencia. El tope de multa civil sigue en **$53,088 por violación** (2025, sin cambio en 2026), pero aplica a violar reglas u órdenes. REQUIERE ABOGADO si llega una carta. | **Sí.** Plantilla fija: "#ad" como primera palabra del texto, rótulo "#ad" en pantalla desde el segundo 0 y toggle de TikTok encendido. Es el primer chequeo de M-15. |
| 2.2 | **Toggle de TikTok** ("contenido comercial" o "colaboración pagada", act. abr-2026). Es **obligatorio** si el post promueve una marca. Si TikTok lo detecta sin toggle: aviso, **24 h** para responder, y el video sale del Para Ti. Según TikTok, el toggle no reduce el alcance (estudio interno de 2023). | Las reglas: COMPROBADO (públicas). Uso: NO CONSTA | El clip pierde la distribución, o sea, sus vistas y su pago. | **Sí.** Toggle siempre encendido en clips de campaña. Duet vigila los avisos de 24 h. |
| 2.3 | **Música en posts pagados.** Una empresa solo puede usar la **Biblioteca de Música Comercial** (act. jul-2025). Según una fuente secundaria (Soundstripe, nov-2026), una cuenta personal pierde la biblioteca general cuando el video es promoción pagada. No consta si @lacyron.clips y @mac.playing son cuentas personales o de empresa. | NO CONSTA (tipo de cuenta) / TEÓRICO | Silencio, bajada o strike (ver 1.3). | **Sí.** Clips de campaña: sin sonidos de tendencia agregados, solo el audio original del stream ya filtrado. |

## 3. Reglas de Content Rewards vs. la regla interna

Términos de clippers de CR (act. 17-nov-2026), FAQ (1-dic-2026) y guía de rechazos (9-dic-2026):
- **Vistas falsas:** prohibido comprar, generar o coordinar vistas, likes o seguidores no genuinos (§12.2). Castigo: **ban permanente**, con una sola apelación (§13.2). Cada envío lleva un "Bot Score" de 0 a 100. Si se marca, el pago se retiene mientras se revisa (§9).
- **Un post, una campaña, una vez, para siempre** (§7.11, salvo que CR ligue campañas). Las "ediciones reusadas" (el mismo clip final en dos campañas) son causa común de rechazo. Un post rechazado no se reenvía a otra campaña. Editar o borrar el post después de enviarlo = rechazo. El enlace se envía **en 30 minutos** desde que se publica. Hacer co-posting sin permiso = rechazo.
- **Saldo:** lo no liquidado se revierte si hay fraude o un rechazo después de aprobado (§11.1). CR puede cobrarse deudas o fraude del saldo (§13.4). Con ban permanente, CR puede **bloquear las cuentas sociales conectadas** para siempre (§13.3).
- **Disputas:** arbitraje individual en Delaware, con renuncia a demanda colectiva (§18, §33). Cuándo aceptó Ikar estos términos: NO CONSTA. REQUIERE ABOGADO solo si hay un conflicto.

| # | Hallazgo | Etiqueta | Costo si pasa | ¿Arreglo a $0? |
|---|---|---|---|---|
| 3.1 | La regla interna "mismo video o post en dos campañas: PROHIBIDO" **va en línea** con CR, pero es **más angosta**. No cubre: (a) el mismo clip final subido como post nuevo o desde la otra cuenta, (b) volver a mandar un rechazado, (c) editar o borrar después de enviar, (d) el plazo de 30 min. | COMPROBADO (regla en MEMORIA.md y términos públicos) | Rechazos repetidos. Con un patrón, riesgo de ban. | **Sí.** Ampliar el texto de la regla (propuesta abajo). La decide Ikar. |
| 3.2 | **Automatizar interacciones.** Zernio puede publicar, mandar DMs y responder comentarios. Quién lo usa: NO CONSTA. Likes, comentarios o DMs automáticos en masa, o redes de cuentas propias que se empujan entre sí, pueden leerse como interacción no genuina. No consta ninguna compra de vistas. | TEÓRICO | El más caro de todos: ban permanente, pérdida del **único** circuito de ingreso de la Fábrica y bloqueo de @lacyron.clips y @mac.playing en CR. | **Sí.** Regla: en cuentas de campaña, cero interacción automatizada con Zernio u otra herramienta sin el sí de Ikar. |

Texto propuesto (PROPUESTA): *"Un clip final va a una sola campaña, una sola vez, desde una sola cuenta. No se resube editado ni desde otra cuenta. Un clip rechazado no se manda a otra campaña. Un post enviado no se edita ni se borra. El enlace se envía en menos de 30 minutos. Nada automatiza likes, comentarios ni DMs en cuentas de campaña."*

## 4. Impuestos, contabilidad y documentos mínimos (antes de escalar)

| # | Riesgo | Etiqueta | Costo si pasa | ¿Arreglo a $0? |
|---|---|---|---|---|
| 4.1 | **Sin entidad legal.** LLC o registro: NO CONSTA. Por defecto Ikar opera como persona física (empresa unipersonal) y responde con **todo su patrimonio**. Una LLC en Illinois cuesta **$150** al abrirla y **$75 al año** (805 ILCS 180/50-10). Una LLC no protege si se mezcla el dinero (4.4). | NO CONSTA | Un reclamo (1.5 o 4.7) va directo contra Ikar. | No ($150 + $75/año). REQUIERE ABOGADO o CONTADOR para decidir **antes del primer cobro de MIDAX402 a terceros**. |
| 4.2 | **EIN** (número fiscal de negocio): NO CONSTA. Se saca **gratis** en irs.gov (act. 16-oct-2026), y el IRS avisa: "cuidado con sitios que cobran". Si la entidad es LLC, primero se forma la LLC y después se pide el EIN. | NO CONSTA | Hoy, bajo. Al escalar, hay que dar un número en cada W-9. | Sí ($0). REQUIERE CONTADOR para el orden (LLC → EIN). |
| 4.3 | **Licencia de Chicago para negocio en casa:** la ciudad dice que "se requiere" para operar un negocio desde el hogar. Cuesta **$250** y dura 2 años. La página no menciona negocios solo en línea. | NO CONSTA si aplica | Multa municipal (monto NO CONSTA). | Preguntar es $0 (BACP). La licencia no es $0. |
| 4.4 | **Mezcla personal / empresa.** El plan Team de Anthropic ($100) y Google AI Pro ($19.99) también los usan carriles personales (Ford/Hamilton, Solón, Mulato). Solo la parte de empresa sería deducible. Cuenta bancaria separada: NO CONSTA. Billetera de MIDAX a nombre personal o de empresa: NO CONSTA. | COMPROBADO (hay carriles personales) / % de uso NO CONSTA | Gastos no deducibles o mal deducidos, y se debilita la protección de una LLC futura. Fijos en juego: **$128.17/mes = $1,538.04/año**, más API. | **Sí, en parte.** Ya existe la hoja Zapier "cobros y suscripciones": agregarle la columna "% empresa" y una pestaña INGRESOS. El % lo fija el contador. |
| 4.5 | **Formularios 1099 y W-9.** Todo ingreso se declara **aunque no llegue ningún 1099** (IRS FS-2026-07). El 1099-K del IRS sale a más de **$20,000 y más de 200 transacciones**. Whop dice en su documentación que manda el 1099-K desde **$600 en 2026** (choca con el IRS, a confirmar). El 1099-NEC sube a **$2,000** en 2026. Si CR paga desde su app propia (activa desde ago-2026) o vía Whop: NO CONSTA. Si se entregó el W-9: NO CONSTA. | NO CONSTA | Ingreso no declarado: impuesto, más intereses y multas. | Sí. Guardar el comprobante de cada pago al cobrarlo. REQUIERE CONTADOR. |
| 4.6 | **Impuesto de autoempleo** de **15.3 %** (12.4 % Seguro Social + 2.9 % Medicare) si la ganancia neta es de $400 o más (IRS, act. 9-nov-2026). Se suma al impuesto federal y al de Illinois. **Pagos trimestrales** (1040-ES) si se espera deber $1,000 o más en el año (act. 16-oct-2026). | TEÓRICO (hoy ingresos = 0, NO CONSTA ninguno) | Multa por no hacer los pagos estimados, y una deuda que llega de golpe en abril. | Sí. Apartar ~25-30 % de cada pago (regla práctica, no cifra del IRS). REQUIERE CONTADOR para el %. |
| 4.7 | **MIDAX402: términos, privacidad y veredictos públicos.** Términos de servicio, política de privacidad y de reembolso: NO CONSTA. MIDAX publica **veredictos firmados sobre servicios de terceros**, y su método contempla que haya veredictos equivocados. Un veredicto negativo erróneo y publicado = posible reclamo por daño comercial. | NO CONSTA (documentos) / TEÓRICO (reclamo) | Abogado, retirar veredictos y daño a la marca. Sin entidad: personal (4.1). | Parcial a $0: página de método, fecha en cada veredicto, "observación técnica, no garantía" y un canal de réplica y corrección. El texto final: REQUIERE ABOGADO. |
| 4.8 | **Cripto / x402** (mainnet ENCENDIDA, COMPROBADO). Cobrar en activos digitales, **stablecoins incluidas**, es ingreso ordinario al **valor en USD del momento en que se recibe**, más autoempleo. Venderlos o cambiarlos después genera ganancia o pérdida de capital (IRS FAQ, act. 29-jun-2026). | TEÓRICO (0 ventas constan) | Mal declarado: impuesto, intereses y multas. Sin registro, es imposible reconstruirlo. | **Sí.** Por cada cobro: fecha, hash, monto, valor USD y servicio vendido, en la pestaña INGRESOS. REQUIERE CONTADOR. |
| 4.9 | **Impuesto de Chicago a software en la nube** (PPLTT): **15 %** desde el 1-ene-2026 si el cliente está en Chicago. | TEÓRICO (clientes de Chicago: NO CONSTA) | Impuesto no cobrado que cae sobre el vendedor. | Sí: anotar dónde está cada cliente cuando se sepa. REQUIERE CONTADOR. |

**Documentos mínimos antes de escalar (orden sugerido):** 1) Hoja INGRESOS/GASTOS con "% empresa" y registro cripto ($0, ya). 2) Regla ampliada de campañas y plantilla #ad (M-15, $0). 3) Página de método y canal de corrección de MIDAX ($0). 4) Hablar con un contador: estructura, EIN, W-9 y pagos estimados (con costo). 5) LLC ($150 + $75/año) y cuenta bancaria separada, antes del primer cobro de MIDAX. 6) Términos y privacidad de MIDAX revisados por abogado. 7) Preguntar a BACP por la licencia de $250.
**NO hacer todavía:** marca registrada, seguro de responsabilidad, contratos propios con streamers. Primero entra caja (regla rectora).

## 5. Los 5 riesgos más caros

1. **Ban permanente en Content Rewards** (§13.2-13.3): se pierde el único circuito de ingreso de la Fábrica, CR bloquea las cuentas sociales conectadas y retiene el saldo no liquidado. Causas posibles: interacción automatizada, clip final reusado o patrón de rechazos. TEÓRICO. Arreglo a $0: regla ampliada (3.1) y cero automatización (3.2).
2. **Strikes de copyright y cierre de @mac.playing o @lacyron.clips:** GTA 6 usado con fines comerciales, cinemáticas, radio con canciones, música agregada. TEÓRICO. Arreglo a $0: filtros del juez (1.2, 1.3, 2.3).
3. **Clips sin #ad o sin toggle:** rechazo y pago perdido por cada clip, y TikTok los saca del Para Ti. El riesgo FTC queda de fondo. NO CONSTA el cumplimiento. Arreglo a $0: plantilla fija en M-15.
4. **Responsabilidad personal ilimitada:** sin entidad, Ikar indemniza a CR (§32) y MIDAX publica veredictos sobre terceros sin términos. NO CONSTA. No se arregla a $0: LLC $150 + $75/año y abogado.
5. **Impuestos sin registro** (autoempleo 15.3 %, cripto al valor USD, mezcla personal/empresa): cuando entre caja, llegan multas e intereses y se pierden deducciones (~$1,538/año en fijos). TEÓRICO hoy. Arreglo a $0: hoja de registro. Después, contador.

## Fuentes (consultadas el 21-dic-2026; fecha de la página entre paréntesis)
- Rockstar, política de material con copyright (10-ene-2025): https://support.rockstargames.com/en-US/articles/7bNaeoMFTV0iUDGhStTXvz/policy-on-posting-copyrighted-rockstar-games-material
- Lanzamiento de GTA 6, 19-nov-2026 (nota del 21-nov-2026): https://www.thenews.com.pk/latest/1424506-gta-6-launch-sales-hit-record-379-billion-in-24-hours-smashing-all-time-entertainment-benchmarks · Citaciones de Take-Two (ago-2026): https://hypebeast.com/2026/8/take-two-interactive-rockstar-games-issue-subpoenas-microsoft-discord-gta-6-leaks
- Content Rewards, términos de clippers (17-nov-2026): https://www.contentrewards.com/terms-of-service/clippers · FAQ (1-dic-2026): https://contentrewards.com/faqs.md · Rechazos (9-dic-2026): https://contentrewards.com/articles/why-clips-get-rejected.md · Guía #ad (7-dic-2026): https://contentrewards.com/articles/do-clippers-need-to-disclose-paid-posts.md
- FTC, Disclosures 101 (2019; mod. 3-dic-2024): https://ftc.gov/business-guidance/resources/disclosures-101-social-media-influencers/ · Multa $53,088 (17-ene-2025): https://www.govinfo.gov/content/pkg/FR-2025-01-17/html/2025-01361.htm · Sin cambio en 2026: https://public-inspection.federalregister.gov/2026-18853.pdf
- TikTok, toggle de contenido comercial (abr-2026): https://ads.tiktok.com/help/article/about-the-content-disclosure-setting-for-creators · Biblioteca de Música Comercial (jul-2025): https://ads.tiktok.com/help/article/commercial-music-library · Normas de cuentas (2024): https://www.tiktok.com/community-guidelines/en/accounts-features · Fuente secundaria sobre música y strikes (18-nov-2026): https://www.soundstripe.com/blogs/tiktok-copyright
- IRS, economía gig FS-2026-07 (mar-2026): https://www.irs.gov/node/158061 · Autoempleo (9-nov-2026): https://www.irs.gov/node/68321 · Pagos estimados (16-oct-2026): https://www.irs.gov/faqs/estimated-tax · EIN (16-oct-2026): https://www.irs.gov/businesses/small-businesses-self-employed/get-an-employer-identification-number · Activos digitales (29-jun-2026): https://irs.gov/individuals/international-taxpayers/frequently-asked-questions-on-digital-asset-transactions · 1099-NEC $2,000 (Patriot, 10-nov-2026): https://www.patriotsoftware.com/blog/accounting/1099-reporting-threshold/
- Whop, impuestos (sin fecha): https://docs.whop.com/payments/taxes · LLC Illinois: https://ilga.gov/legislation/ilcs/documents/080501800K50-10.htm · Chicago, negocio en casa (sin fecha): https://www.chicago.gov/city/en/sites/chicago-business-licensing/home/homebasedbusiness.html · PPLTT 15 % (EY, 9-feb-2026): https://taxnews.ey.com/news/2026-0384-chicago-fy26-budget-bill-increases-various-taxes-creates-new-social-media-amusement-tax

---

# ANEXO A5_continuidad

# A5: Puntos ciegos y continuidad ("lo que no sabemos que no sabemos")

**PROPUESTA del Auditor 5. Corte 21-dic-2026 (Chicago). Solo lectura: no se tocó ningún servicio ni se leyó ningún secreto.**
Fuentes: EXPEDIENTE, el repo la-empresa-hq completo (18 archivos y 13 commits), la memoria de Oden (fotos del 20 y 21-dic, marcadas "memoria") y 4 páginas públicas (al final).
Etiquetas: **COMPROBADO** = está en el expediente, el repo o la memoria, con fecha. **NO CONSTA** = nadie lo ha visto. **TEÓRICO** = puede pasar, pero no hay señal de que esté pasando.

> Una aclaración honesta: hoy los ingresos comprobados son 0. Por eso, una caída hoy casi no hace perder ventas. Lo que sí cuesta es el tiempo de rehacer las cosas y, sobre todo, perder **lo que no se puede rehacer**: la bitácora, el criterio de la Fábrica, la llave de firma de MIDAX y el acceso a las cuentas. El orden de esta auditoría sigue esa idea.

## 1. Qué pasa si mañana se pierde o se cae cada pieza

| Si cae… | Qué se rompe | Qué respaldo hay hoy | Qué falta | Etiqueta | Costo si pasa | ¿Arreglo a $0? |
|---|---|---|---|---|---|---|
| **Claude / Anthropic** (caída de horas, cuota semanal agotada o cuenta perdida) | Se paran todos los asientos (Oden, Duet, Lazlow/Proteo, Robin/Igor, Talos), las tareas programadas y la memoria de Oden. MIDAX402 sigue funcionando en Render, pero nadie puede arreglarlo. Si se pierde también la parte que usa la API de Anthropic: NO CONSTA. | Las reglas están en texto y se pueden llevar a otro lado (el repo). Ben 10 corre en Gemini, otro proveedor que ya se paga con Google AI Pro, y lee BANDEJA. El código está en GitHub. | Una copia fuera de Anthropic de las skills propias (criterio de calidad de la Fábrica, metodología de MIDAX, arranque, parte diario, radar), de las instrucciones de cada Project y de la memoria de Oden. El 2FA de Anthropic. Una regla para reservar cuota. | Las skills existen: COMPROBADO (se ven en esta sesión). Una copia fuera: NO CONSTA. 2FA: NO CONSTA (lo tiene pendiente Ikar). | Si es una caída corta: horas. Si se pierde la cuenta: se pierde el criterio de la Fábrica y el de MIDAX, y rehacerlo lleva días o semanas. | Sí. Copiar al repo el texto de las skills y de las instrucciones, sin secretos, y encender el 2FA de Anthropic. |
| **Google Drive** (la fuente de verdad) | El tablero, los mapas de los 3 pisos y BANDEJA, que es la única bitácora. Ben 10 se queda sin lo que lee. | El historial de versiones y la papelera de Drive. Sirven si se borra algo, no si se pierde la cuenta. El repo guarda las reglas, **no** el estado (lo dice el README). | Una segunda copia de 00_MAPAS_MAESTROS y de BANDEJA fuera de Google. | COMPROBADO: BANDEJA tiene una sola copia (MEMORIA.md dice que "no se duplica"). | Se pierde la historia de todas las decisiones y partes. No hay forma de recuperarla. | Sí. Google Takeout programado (Google lo ofrece cada 2 meses durante 1 año) hacia la PC y un USB. |
| **Gmail principal** | Los recibos, los 2 Zaps (la alarma antes de cobros y la hoja de cobros), lo que vigila Duet y, probablemente, la forma de recuperar otras cuentas. | No se comprobó ninguno. | Saber qué cuentas se recuperan con este buzón y con qué teléfono. | Es la misma cuenta Google que Drive: COMPROBADO (memoria). De qué depende la recuperación de cada cuenta: NO CONSTA. | Si se bloquea una sola cuenta Google, se caen a la vez Drive, el correo, las alarmas y la forma de recuperar lo demás. | Sí, con el inventario de cuentas (sección 5). |
| **GitHub** | la-empresa-hq, fabrica-latitud-gta (el único respaldo de la Fábrica) y MIdax402. Sin GitHub no se pueden subir arreglos de MIDAX a Render. | 2FA ENCENDIDO. Copias en la PC: NO CONSTA. | Una copia de los 3 repos fuera de GitHub, los códigos de respaldo del 2FA y un sucesor para la cuenta. | Los repos están en la cuenta personal de Ikar, no en una organización: COMPROBADO (se ve en la dirección del repo). | Si hay una copia en la PC: horas. Si no la hay: se pierde el código. | Sí. Un `git bundle` de los 3 repos, 1 vez al mes, guardado en la PC y en un USB. Nombrar un sucesor, que es una función pública de GitHub. |
| **Render** | MIDAX402, el frente que está más cerca de la caja. Tiene 64 variables, entre ellas la llave con la que firma los veredictos y la de la billetera (con mainnet ENCENDIDA). | El código está en GitHub. | Una copia segura de esas llaves fuera de Render. Un aviso si el servicio se cae: la vigilancia diaria de MIDAX ya no aparece encendida (memoria, 20-dic 11:55 PM). | Las variables: COMPROBADO (solo nombres). La copia de las llaves: NO CONSTA. El aviso de caída: NO CONSTA. | Sin la llave de firma, los veredictos nuevos salen firmados por otra identidad. Eso rompe la "verificación independiente", que es justo lo que vende MIDAX. Saldo de la billetera: NO CONSTA. | Sí. Robin e Ikar confirman si existe una copia (en un gestor sin conexión o en papel, nunca en Drive ni en el repo). |
| **Una cuenta de TikTok** (@lacyron.clips o @mac.playing) | Ese frente entero de la Fábrica, con los posts que suman vistas para Content Rewards. | No se comprobó ninguno. | El 2FA, quién tiene acceso, dónde guarda la Fábrica las sesiones, el correo de recuperación y un **registro propio de envíos** (clip, cuenta, campaña, enlace, fecha, estado y pago). | Todo NO CONSTA. La cantidad de rechazos de hoy: NO CONSTA (M-15). | Las vistas y los pagos pendientes de ese frente. Sin un registro propio no hay con qué reclamar. Un bloqueo por usar contenido de terceros: TEÓRICO (lo ve el Auditor 4). | Sí. Encender el 2FA y abrir una pestaña "envíos" en el tablero. |
| **La PC de Ikar** | Lina, Git Credential Manager, la carpeta conectada a Oden y WSL (4 crons y 2 servicios viejos que nadie sabe para qué sirven). Dónde corre la Fábrica: NO CONSTA. | El código de la Fábrica está en GitHub. | Una receta para "levantar la Fábrica en una máquina nueva", sin secretos. | NO CONSTA. | Si la Fábrica corre en esa PC, la producción se para hasta reinstalar todo. | Sí. Lazlow escribe la receta en su repo cuando cierre su tanda. |
| **El teléfono de Ikar** (no estaba en la lista) | Probablemente los 2FA que se encendieron el 20-dic, las apps de TikTok y el medio de pago. | NO CONSTA. | Guardar los códigos de respaldo del 2FA fuera del teléfono. | NO CONSTA. Que todo dependa de ese único aparato es TEÓRICO. | Quedar fuera de GitHub, Google y Render al mismo tiempo. | Sí, guardar esos códigos en papel o en un gestor sin conexión. |

## 2. Regla 3-2-1 (3 copias, en 2 soportes distintos, 1 fuera de casa) y copias fuera de Anthropic y Google

| Qué se guarda | Copias que constan | ¿Cumple 3-2-1? | ¿Hay copia fuera de Anthropic y de Google? |
|---|---|---|---|
| Reglas (la-empresa-hq) | GitHub y el clon con el que trabaja Claude Code, que es temporal. En la PC: NO CONSTA | No | Sí (GitHub) |
| Estado: tablero y mapas | Drive, con su historial de versiones | No (1 copia) | No |
| BANDEJA (la única bitácora) | Drive | No (1 copia) | No |
| Código de la Fábrica | GitHub. En la PC: NO CONSTA | No | Sí (GitHub) |
| Código de MIDAX402 | GitHub y lo que está desplegado en Render | No | Sí |
| Llaves de MIDAX (firma y billetera) | Render. Otra copia: NO CONSTA | NO CONSTA | NO CONSTA |
| Skills, instrucciones de los Projects y memoria de Oden | Anthropic | No (1 copia) | No |
| Clips originales y registro de envíos | NO CONSTA | NO CONSTA | NO CONSTA |
| Códigos de respaldo del 2FA | NO CONSTA | NO CONSTA | NO CONSTA |

Ninguna de estas cosas cumple 3-2-1, y no hace falta que todas lo cumplan. Alcanza con **2 copias, una de ellas fuera de la nube**, para lo que no se puede rehacer: BANDEJA, el tablero, las skills, las llaves de MIDAX y los códigos del 2FA. Las reglas y el código ya están en 2 lugares.

## 3. Persona clave: todo depende de Ikar (COMPROBADO)

- Ikar es el único humano y el único que firma: nada se publica, se paga, se despliega ni se envía sin su clic (POLITICA §1). También es el único que aprueba los merges de MIDAX y el único que confirma el 2FA.
- Todas las cuentas están a su nombre personal: GitHub es una cuenta personal y Drive está en una cuenta Google de uso personal, no de empresa (memoria).
- Los servicios críticos se pagan con un medio de pago personal. La memoria de Oden anota cobros rechazados en diciembre, con causa NO CONSTA. Si un cobro de Anthropic o de Render falla, ese servicio se apaga.
- Si de verdad hay una ventana de 30 min para enviar el enlace de cada clip (M-14 y M-15; sin comprobar para nuestras campañas), Ikar tiene que estar disponible en cada envío.
- Que alguien de confianza tenga acceso de emergencia o instrucciones: NO CONSTA.
- Si Ikar falta una semana: 0 publicaciones, 0 merges, y nadie puede pausar un gasto ni cambiar una llave. Con 0 ingresos hoy, el daño es tiempo perdido. Cuando haya caja, será caja perdida.
- Arreglos a $0, todos con funciones públicas que no consta que estén configuradas:
  - un sobre de emergencia en papel, con la lista de servicios y cómo pausar cada gasto (sin contraseñas);
  - el Administrador de cuentas inactivas de Google (hasta 10 contactos, que reciben un aviso pasado el plazo que elija Ikar);
  - un sucesor en GitHub.
- Lo que no se arregla a $0 ni conviene ahora: tener una segunda persona con firma.

## 4. Fallas silenciosas y vencimientos que nadie está mirando

- **Zernio:** el 7-mar-2027 la dirección `/mcp` del conector pasa sola de la versión v1 a la v2 (COMPROBADO en la doc pública). Quién publica con Zernio: NO CONSTA. Si alguien lo usa, el conector podría empezar a responder distinto. Arreglo a $0: anotarlo en Calendar 14 días antes, como pide la regla amarilla de ALARMAS.
- **Dominio** ($0.93/mes): no consta a qué dominio corresponde cada pedido de 2026, cuándo vence ni si se renueva solo. Los pedidos están repartidos en 2 buzones (memoria). Arreglo a $0: revisarlo en el registrador.
- **Zapier gratis**, con las tareas casi agotadas en noviembre (COMPROBADO). Si se acaban, la "alarma antes de cobros" deja de avisar sin que nadie se dé cuenta. Consumo de hoy: NO CONSTA.
- **Cuota semanal de Claude:** Duet gasta el 13 %; el total NO CONSTA. Si se acaba a mitad de semana, todos los asientos se paran hasta el reset de las 3:00 AM CT. Una regla para reservar cuota: NO CONSTA. Arreglo a $0: pasado un umbral que fije Ikar, solo se hace trabajo de ingresos.
- **Primera venta o caída de MIDAX:** la vigilancia diaria de cobros ya no aparece encendida (memoria). ALARMAS tiene la regla ROJA "servicio que vende caído", pero no hay nada que la dispare. Quién se enteraría: NO CONSTA.
- **WSL:** tiene 4 crons y 2 servicios viejos que nadie sabe para qué sirven. Si usan llaves viejas, son puertas abiertas (TEÓRICO; lo ve el Auditor 1).

## 5. Qué le falta frente a una empresa pequeña sólida

| Lo que tiene una empresa pequeña sólida | Cómo está aquí hoy | Etiqueta | ¿A $0? |
|---|---|---|---|
| Un inventario de cuentas: servicio, dueño, correo de acceso, 2FA, dónde están los códigos de respaldo (el lugar, no el código) y cómo se recupera | A medias. SEGURIDAD.md tiene el 2FA de 3 cuentas. Faltan la recuperación de todas y las cuentas de TikTok, Content Rewards, Anthropic, Zapier y el registrador del dominio | NO CONSTA | Sí, en papel o en un gestor sin conexión. Como lleva correos, no va en el repo |
| Un plan de contingencia de 1 página ("si se cae X, hago Y") | No existe | COMPROBADO (no está en el repo) | Sí. La tabla de la sección 1 ya sirve de borrador |
| Un respaldo probado (copiar y restaurar al menos una vez) | Solo el código, en GitHub. Nunca se probó restaurar | NO CONSTA | Sí |
| Un número de ingresos por semana (vistas aprobadas, dinero ganado, dinero cobrado) | No hay. Ingresos comprobados: 0. Vistas aprobadas: NO CONSTA | COMPROBADO que falta | Sí, con 3 columnas en ESTADO |
| Un registro de envíos y de cobros pendientes por campaña | NO CONSTA (M-15 no tiene punto de partida medido) | NO CONSTA | Sí |
| Finanzas separadas (una cuenta o tarjeta solo de la empresa) | Se paga con un medio personal, y los buzones que revisa Oden también traen recibos personales | COMPROBADO (memoria) | Lo decide Ikar con un contador (ver Auditor 4) |
| Un registro de decisiones | Ya existe en la práctica: "palabra de Ikar" con fecha y hora en cada archivo, más MEJORAS y BANDEJA | COMPROBADO | No hace falta construir nada |
| Reglas escritas, 2FA en lo crítico, tope de gasto y un auditor de otro proveedor | Ya los tiene. Es una fortaleza real | COMPROBADO | No hace falta |

## 6. Arreglos a $0, en orden (uno por prompt y con el sí de Ikar)

1. Ikar guarda fuera del teléfono los códigos de respaldo del 2FA de Google, GitHub y Render (en papel o en un gestor sin conexión, como KeePassXC) y enciende el 2FA de Anthropic.
2. Inventario de cuentas en una hoja (sección 5, fila 1), fuera del repo.
3. Takeout programado de Drive y un `git bundle` mensual de los 3 repos, guardados en la PC y en un USB. Probar una vez que se puede restaurar un archivo. Si no hay USB ni disco, su costo NO CONSTA. Esta copia no choca con MEMORIA.md: una copia de respaldo no es otra bitácora, porque nadie escribe en ella. Lo decide Ikar.
4. Copiar al repo, o a otro repo privado, el texto de las skills propias y de las instrucciones de cada Project, sin secretos.
5. Robin e Ikar contestan solo "sí" o "no": ¿hay una copia segura de la llave de firma y de la llave de billetera de MIDAX fuera de Render? El valor nunca se pega en un chat.
6. Una pestaña "envíos" y 3 columnas de ingresos en el tablero, que la Fábrica usa desde su primer envío.
7. El sobre de emergencia, el Administrador de cuentas inactivas de Google y el sucesor de GitHub.

## 7. Lo que NO hay que construir todavía (REGLA RECTORA: ingresos primero)

1. Un VPS (la Etapa 2): no se cumple ninguno de los 5 criterios de FARO.
2. Más auditorías, mapas, tableros o tarjetas de arranque. Después de esta, la próxima revisión grande espera a que entre la primera caja real. Mientras tanto alcanza con la revisión mensual de 5 puntos de SEGURIDAD.md.
3. Respaldos automáticos con scripts, crons en WSL, un NAS o una nube de respaldo de pago. Con un Takeout programado y un bundle manual al mes alcanza.
4. Un sistema que pase solo de Claude a otro modelo, varias nubes o "alta disponibilidad" para MIDAX. Mientras no haya ventas, el plan B ya es Ben 10 más el repo en texto.
5. Monitoreo de pago, una página de estado o herramientas de observabilidad (PostHog ya está descartada).
6. Una organización de GitHub, Google Workspace de pago o un sistema de identidades. Tienen sentido cuando haya una segunda persona.
7. Terminar los conectores que quedaron a medio conectar (Amazon Selling Partner, CoinDesk, Oxford Economics, PayPal, Slack y TikTok for Business) o sumar conectores nuevos.
8. Nuevos asientos u oficinas.
9. Una migración a criptografía poscuántica (PQC). Por ahora es solo radar (Auditor 1).
10. Convertir la plantilla "IT for Agents" en un producto: M-06 está descartada, así que queda como una plantilla corta.
11. Volver a discutir lo ya descartado: Higgsfield, Base44, Clay, Linear, PostHog, Orca y Apex.

## 8. Preguntas para Ikar (basta un sí, un no o un dato)

1. ¿Guardaste los códigos de respaldo del 2FA de Google, GitHub y Render? ¿Dónde? (el lugar, no los códigos)
2. ¿Con qué correo y qué teléfono se recupera cada cuenta de TikTok y la de Content Rewards? ¿Tienen 2FA?
3. ¿Hay una copia de la llave de firma y de la llave de billetera de MIDAX fuera de Render? (sí o no)
4. ¿Dónde corre la Fábrica: en tu PC, en WSL o en la nube?
5. ¿Tienes en tu PC una copia de los 3 repos?
6. ¿Cuándo vence cada dominio y tiene renovación automática?
7. ¿Hay alguien de confianza que pueda pausar los gastos si tú no estás una semana?

## Fuentes públicas (consultadas el 21-dic-2026)

- Google Takeout (exportación programada cada 2 meses durante 1 año): https://support.google.com/accounts/answer/3024190
- Administrador de cuentas inactivas de Google (hasta 10 contactos): https://support.google.com/accounts/answer/3036546
- Sucesor de cuenta en GitHub: https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/maintaining-ownership-continuity-of-your-personal-accounts-repositories
- Zernio (`/mcp` pasa a v2 el 7-mar-2027): https://docs.zernio.com/resources/migrations/migrate-sdk-and-mcp-to-v2
