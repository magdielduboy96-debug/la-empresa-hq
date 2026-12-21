# FUENTES · de dónde sale cada cifra y cada afirmación

Leído el **21-dic-2026 entre 07:15Z y 07:45Z** (1:15–1:45 AM Chicago). Solo lectura; no se tocó ningún repo, cuenta ni producción.

Estados:
- **VERIFICADO** = lo leí hoy en la fuente pública (o en el doc de BANDEJA que se nombra).
- **DESPUÉS DEL MERGE** = depende de los PR 462/463; no está vivo hoy.
- **NO CONSTA** = no lo pude comprobar.

Nota de método: midax402.com se leyó con una herramienta de lectura web (la descarga directa estuvo bloqueada por la red de esta sesión). Esa herramienta resume y a veces recibe la variante para agentes, no la HTML. Donde me dio una **copia guardada** con fecha vieja, lo digo.

| # | Afirmación usada | Fuente | Visto | Estado |
|---|---|---|---|---|
| 1 | MIDAX402 hace "Independent verification for x402 services": sondea un endpoint, lo juzga contra la spec x402 y firma el veredicto | https://midax402.com/ ; https://midax402.com/openapi.json (info.description) | 21-dic | VERIFICADO |
| 2 | La firma "is verifiable without asking us" | https://midax402.com/ | 21-dic | VERIFICADO |
| 3 | Firma EIP-712; campos firmados: target_url, verdict, conformance_score, evidence_hash, timestamp | https://midax402.com/docs/method (signed_fields) | 21-dic | VERIFICADO |
| 4 | Qué chequea: "402 challenge well-formed, accepts non-empty, amounts in token atomic units" | https://midax402.com/docs/method (limits[0]) | 21-dic | VERIFICADO |
| 5 | "A verdict describes the endpoint at the moment it was probed." / "Not uptime, not quality, not volume." | https://midax402.com/docs/method (limits) | 21-dic | VERIFICADO |
| 6 | Cada registro público trae signature, eip712_domain, eip712_types y evidence_hash; la evidencia se publica como hash, no su contenido | https://midax402.com/registry | 21-dic | VERIFICADO |
| 7 | La evidencia completa la recibe quien encargó el chequeo; el registro público lleva el hash; la firma la verifica cualquiera | https://midax402.com/docs/disclosure ("evidence we hand in full to whoever ordered the check", "the signature of every record is verifiable by anyone", "the evidence is published as a hash") + PR 461 en IGOR registro vivo (BANDEJA 15UW4wYq…) | 21-dic | VERIFICADO |
| 8 | Precios: basic $0.03, standard $0.05, premium $0.07, market_brief $0.15, pulse $0.001, verify $0.10, attest $0.50, authenticity-report $5.00, seller-check $0.10, rank 1/2/5/10/25/50/100 = $1…$100 USDC | https://midax402.com/ ; https://midax402.com/openapi.json | 21-dic | VERIFICADO |
| 9 | Redes: Base, Algorand y Solana Mainnet, en USDC | https://midax402.com/ ; https://midax402.com/llms.txt | 21-dic | VERIFICADO |
| 10 | Sin registro ni API key; pago por llamada vía x402 | https://midax402.com/llms.txt | 21-dic | VERIFICADO |
| 11 | Rutas gratis: /midas-ops/verify-before-pay, /.well-known/x402, /llms.txt (y búsqueda semántica, badge) | openapi.json (x-guidance) ; llms.txt | 21-dic | VERIFICADO |
| 12 | Tiempo de espera de cliente ≥180 s; no reintentar mientras hay pedido en curso | https://midax402.com/llms.txt | 21-dic | VERIFICADO |
| 13 | Servidor MCP JSON-RPC 2.0 por streamable HTTP (solo POST); unas herramientas gratis y otras pagas | https://midax402.com/llms.txt | 21-dic | VERIFICADO (texto) / NO CONSTA (que conteste hoy; nadie lo llamó) |
| 14 | URL del MCP: https://mcp.midax402.com/mcp | agent-card.json ; ficha del registro MCP | 21-dic | VERIFICADO |
| 15 | openapi.json en vivo NO tiene ruta "challenge-check" y dice version "1.0.0" | https://midax402.com/openapi.json (leído entero, 120.000 caracteres en 2 partes) | 21-dic | VERIFICADO |
| 16 | Cada ejemplo 402 del openapi.json trae "tag": "x402-global-challenge" | https://midax402.com/openapi.json | 21-dic | VERIFICADO |
| 17 | Ficha MCP actual: com.midax402/mcp, v1.0.0, publicada 2026-07-17, descripción "Pay-per-query x402 business intelligence on Base…" | https://registry.modelcontextprotocol.io/v0/servers?search=midax402 | 21-dic | VERIFICADO |
| 18 | server.json: schema 2025-12-11; name/description/version obligatorios; description y title máx. 100 caracteres | https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json | 21-dic (copia guardada 21-dic 05:26Z) | VERIFICADO |
| 19 | Publicar: `mcp-publisher login http --domain … --private-key …` y `mcp-publisher publish`; archivo `/.well-known/mcp-registry-auth` | https://modelcontextprotocol.io/registry/authentication.md ; /registry/quickstart.md ; /registry/remote-servers.md | copias guardadas 27/28-oct-2026 | VERIFICADO (doc oficial; puede haber cambiado desde octubre) |
| 20 | midax402.com ya sirve /.well-known/mcp-registry-auth, v=MCPv1, ed25519 | https://midax402.com/.well-known/mcp-registry-auth | 21-dic | VERIFICADO |
| 21 | Dónde está la llave privada usada en julio | — | — | NO CONSTA |
| 22 | Jentic lista "challenge-check $1.00", v1.0.0, AI readiness 47/100 (D); fuente: jentic-public-apis/…/midax402.com/main/1.0.0/openapi.json | https://jentic.com/apis/midax402.com/midax402 ; DUET barrido (BANDEJA 1A_Si0Qt…) | 21-dic | VERIFICADO |
| 23 | Jentic no tiene botón de re-indexar; cambios por PR/issue en jentic-public-apis; contacto jentic.com/contact; Discord | https://github.com/jentic/jentic-public-apis (README, copia 3-nov) ; CONTRIBUTING.md (copia 3-oct) ; ficha Jentic | 21-dic | VERIFICADO (copias guardadas) |
| 24 | Lista x402: 2 tablas ("Interoperable x402 extensions", "Third-party utilities"), columnas Name/Description/Languages/Links; fila Teppi como formato; orden no alfabético; sin instrucciones de contribución | https://github.com/x402-foundation/x402/blob/main/docs/dev-tools/third-party-extensions.md | 21-dic | VERIFICADO (no pude copiar el encabezado carácter por carácter) |
| 25 | MIDAX no aparece en esa lista; hay 8 PR abiertos para entrar | DUET barrido (BANDEJA 1A_Si0Qt…) | 21-dic 06:08Z | VERIFICADO por DUET |
| 26 | Conflicto: MIDAX vende verificación a servicios rankeados en el mismo tablero público | Texto de /docs/disclosure citado como respuesta 8 en IGOR texto /faq PR 462 (BANDEJA 17ky7BEh…) | 21-dic | VERIFICADO en BANDEJA / abrir /docs/disclosure antes de publicar |
| 27 | Agent card: proveedor "MIDAS", sin correo; único contacto x.com/midax402 | https://midax402.com/.well-known/agent-card.json | 21-dic | VERIFICADO |
| 28 | /faq y /ai-info | PR 462 (IGOR registro vivo; BEN10 auditorías) | — | DESPUÉS DEL MERGE (hoy no existen en vivo; Ben 10 pide 4 cambios antes del merge) |
| 29 | Contenido del PR 463 | BANDEJA (búsqueda "PR 463", "1.0.1", "Jentic") | 21-dic 07:20Z | NO CONSTA (no hay nada del 463 en BANDEJA) |
| 30 | Que el repo github.com/magdielduboy96-debug/MIdax402 sea público | — (prohibido abrirlo en este encargo) | — | NO CONSTA |
| 31 | /.well-known/x402 en vivo | La herramienta solo me dio una copia guardada del 16-oct (con "challenge-check $1.00"). DUET lo leyó en vivo el 21-dic con 16 rutas pagas. | 21-dic | NO CONSTA por mí / VERIFICADO por DUET |

## Lo que NO se usa en ningún texto (a propósito)

- "evidencia cruda pública" / "the evidence ships with it" / "published alongside".
- "anyone can recompute it" (pie de misión; decisión 1c pendiente de Ikar).
- "never rewritten", "even if MIDAX disappears" (Ben 10, bloqueantes del /faq).
- "safe", "trusted", "risk score".
- Cualquier frase sobre no comprarnos a nosotros mismos.
- Conteos del registro (4.433 registros / 3.870 servicios): están en /registry hoy, pero cambian a diario; no hacen falta para vender.

## VERIFICADOR (21-dic)

Pasada adversarial del 21-dic-2026 (~07:30–08:00Z). Releí yo mismo: registry.modelcontextprotocol.io (curl directo), raw.githubusercontent.com/x402-foundation/x402/main/docs/dev-tools/third-party-extensions.md (curl directo, texto literal), y por herramienta de lectura web: midax402.com `/`, `/registry`, `/docs/method`, `/docs/disclosure`, `/llms.txt`, `/openapi.json` (las 2 partes), `/faq`, y jentic.com/apis/midax402.com/midax402. BANDEJA: IGOR registro vivo, DUET barrido, BEN10 auditoría 460-462 y BEN10 auditoría /faq 462. Solo lectura; nada publicado, enviado ni commiteado.

### Correcciones hechas (archivo: antes → después)

| Archivo | Antes | Después | Por qué |
|---|---|---|---|
| 04 (B, x402) | "the evidence behind it is published as a hash." | "The full evidence goes to whoever ordered the check; the public registry carries only its hash." | Alinear con la redacción del PR 461 (quién recibe la evidencia). |
| 04 (B, x402) | "Short answer: no tool can tell you an x402 service is safe to pay." | "Short answer: a conformance check can't tell you an x402 service is safe to pay." | Absoluto no verificable (Ben 10 marcó lo mismo en Q1 del /faq). |
| 04 (A, Show HN) | "A free lookup … returns an existing signed verdict for a URL." | "… returns the signed verdict for a URL if one already exists." | llms.txt dice "if one exists"; sin esa condición promete de más. |
| 04 (A) | "each record in the public registry includes…" | "records in the public registry include…" | Nadie revisó los 4.433 registros (Igor y Ben 10: solo pág. 1). |
| 04 (A) | "conformance_score is not a risk rating." | "Don't read conformance_score as a risk rating." | Esa frase sale del /faq del PR 462 (no vivo); ahora es consejo, no cita de una página que no existe. |
| 04 (A) | "Título (78 caracteres)" | "Título (76 caracteres)" | Conteo real: 76. |
| 03 (fila) | Description "Probes an x402 endpoint from outside, judges its 402 challenge against the spec, and publishes an EIP-712-signed, dated verdict"; Links "[Method](…)" | "Paid verification endpoint: checks an x402 endpoint's 402 challenge against the spec and returns an EIP-712-signed, dated verdict"; "[Docs](…)" | Más corta y con el vocabulario de la intro de la tabla ("standalone paid verification endpoints"); "Docs" es la etiqueta que usan las otras filas. |
| 03 (§1) | "no pude copiar la línea de encabezado carácter por carácter" | Encabezado literal copiado: `\| Name \| Description \| Languages \| Links \|` / `\| ---- \| ----------- \| --------- \| ----- \|` | Ahora VERIFICADO por texto crudo. |
| 03 (§3) | Nota de Languages sin advertencia | Advierte que "Any (HTTP API, MCP)" es la única desviación de estilo (las 11 filas ponen un lenguaje) | Para que Ikar decida. |
| 03 (PR, inglés) | "every record in the public registry … carries" | "records in the public registry … carry" | Mismo motivo que arriba. |
| README | "plantilla `ENVIOS_E_INGRESOS` ya existente" | "`caja/envios_ingresos.csv` (y `ENVIOS_E_INGRESOS.md` en la raíz)" | Ruta real en el repo. |
| README (Choques) | 3 puntos | Nuevo punto 3: /registry en vivo dice "this stays verifiable even if MIDAX disappears"; recomendación pasa a "corregir 1, 2 y 3" | Visto en vivo hoy; Ben 10 lo marcó como promesa de más. |

### VERIFICADO por mí hoy

- Ficha MCP: `com.midax402/mcp`, 1.0.0, publicada 2026-07-17T19:13:11Z, descripción de julio, remote streamable-http `https://mcp.midax402.com/mcp`, repository y websiteUrl iguales a 01. Descripción propuesta = 99 caracteres (≤100).
- Lista x402: 4 extensiones + 7 utilidades en el orden que dice 03; MIDAX no aparece; columnas y encabezado literal.
- Precios (portada + llms.txt + openapi): basic 0.03, standard 0.05, premium 0.07, market_brief 0.15, pulse 0.001, verify 0.10, attest 0.50, authenticity-report 5.00, seller-check 0.10, rank 1/2/5/10/25/50/100. 16 rutas pagas. Redes Base, Algorand, Solana (USDC).
- openapi.json: `info.version` "1.0.0"; "challenge-check" no aparece en las 2 partes; rank "buys POSITION and nothing else".
- llms.txt: "No signup, no API key"; verify-before-pay gratis, "if one exists", no sondea en vivo; MCP JSON-RPC 2.0 por streamable HTTP, "some tools are free, others settle over x402 with YOUR wallet"; timeout ≥180 s; no reintentar antes de la respuesta.
- /docs/method: signed_fields = target_url, verdict, conformance_score, evidence_hash, timestamp; límites: no calidad, no uptime, no volumen on-chain; el veredicto describe el momento del sondeo.
- /docs/disclosure: "sells x402 verification to services that are ranked against it on the same public leaderboard"; "evidence we hand in full to whoever ordered the check"; "the evidence is published as a hash, not as its contents"; "The public registry carries its hash"; firma verificable por cualquiera.
- /registry: los campos de cada registro incluyen signature, signer_address, eip712_domain, eip712_types, evidence_hash; no hay campo de evidencia cruda.
- Jentic: "challenge-check $1.00", 1.0.0, 47/100 (D), copia en jentic-public-apis/…/main/1.0.0/openapi.json, contacto jentic.com/contact.
- /faq: no carga hoy (error del sitio) → sigue siendo DESPUÉS DEL MERGE.
- Ningún texto de 01–04/README dice "evidencia cruda pública", "published alongside", "ships with it", "never buy from ourselves" ni variantes; sin "best/first/revolutionary/trustless".

### NO CONSTA (sigue sin comprobar)

- Qué trae el PR 463 (nada en IGOR registro vivo al 21-dic 06:43Z).
- Que verify-before-pay y el MCP contesten hoy (nadie los llamó; Ben 10 tampoco).
- Que quien paga /verify reciba la evidencia completa en la práctica (ninguna compra real; Igor y Ben 10 lo marcan NO CONSTA). Los textos lo dicen porque /docs/disclosure lo dice; si alguien pregunta, no hay prueba propia.
- Las 3 frases de la portada HTML ("with its evidence", "ships with it", "carries its evidence inline"): mi lectura de `/` no las mostró (la herramienta recibe otra variante); Ben 10 e Igor sí las vieron.
- Que el repo de GitHub de MIDAX sea público; dónde está la llave ed25519 de julio.
- Las rutas `/.well-known/x402`, `/verifier` y `/midas-ops/attestations` no las releí.

### DESPUÉS DEL MERGE 462/463

- /faq y /ai-info (y el enlace `[FAQ]` opcional en la fila de x402).
- Cualquier cambio de versión de openapi.json (línea "The spec version is now X" en 02).
- Ajustes del server.json si el 463 toca la ficha.
- El post C (MCP) espera además a que la ficha v1.0.1 esté publicada.

### Bloqueos que Ikar debe resolver antes de publicar

1. **/registry en vivo:** "We verify x402 services, we sign the verdict, and anyone can recompute it." (decisión 1c de Ben 10; recomendada: "…and anyone can verify the signature.").
2. **/registry en vivo:** "this stays verifiable even if MIDAX disappears." Solo es cierto para quien ya guardó copia del registro.
3. **Portada HTML:** las 3 frases de evidencia que vieron Igor y Ben 10.
4. **Contacto público:** no existe (agent card solo trae x.com/midax402). Afecta a 02 (desde qué cuenta se firma) y a cualquier "ask us".
5. **/docs/disclosure en vivo dice "MIDAX never verifies MIDAX. Self-review is refused in code"**. Es una regla distinta de "no comprarnos a nosotros mismos", y ningún texto del paquete la cita. Pero Ben 10 anota 4 autocompras en Algorand ($0.12) sin divulgar. Si alguien en HN pregunta por autocompras, no hay respuesta pública todavía: decide Ikar antes del Show HN.
6. **Nombre "verify-before-pay"**: también es un paquete npm de AgentRank (DUET). En HN/x402 conviene escribir la ruta completa `https://midax402.com/midas-ops/verify-before-pay` para no mandar gente al otro.
7. **Fila x402, columna Languages** "Any (HTTP API, MCP)": rompe el estilo de las otras 11 filas; aceptar el riesgo o elegir otra palabra.

## DATO DE INDUSTRIA (21-dic)

Comprobación del 21-dic-2026 (~08:00–08:30Z) del dato que propuso Ikar: *"x402 suma ~165-167M transacciones (respaldado por Coinbase, Cloudflare, Stripe, Visa y Circle), pero ~50% de la actividad se clasifica como gamificada/artificial (~$28K/día real)"*, con fuentes presenc.ai / eco.com / CoinDesk. Solo lectura con la herramienta de lectura web; la descarga directa (curl) de los 5 sitios la bloqueó la red de esta sesión. Donde la herramienta dio **copia guardada**, lo digo. Regla aplicada: si las fuentes difieren, manda la de mayor calidad (CoinDesk, comunicado oficial > notas de prensa > blogs).

### Tabla cifra → fuente → fecha → estado

| # | Cifra propuesta | Lo que dice la fuente (literal) | Fuente | Fecha de la fuente | Estado | ¿Entra? |
|---|---|---|---|---|---|---|
| I1 | ~165-167M transacciones x402 | "over 165 million transactions totaling $50 million in volume". La nota inserta un post de Base del 20-abr-2026: "over 167M x402 transactions already settled". No nombra otra fuente de datos. | https://cryptonews.com/news/coinbase-x402-ai-agent-app-store-crypto-payments/ (Ahmed Barakat) | 21-abr-2026 | **VERIFICADO** como "más de 165M a abril 2026". Ojo: es cifra que reporta Base (parte interesada), no un análisis independiente. | Sí: Show HN, con "by April 2026" |
| I1b | (misma cifra) | "165 million transactions, and approximately $50 million in cumulative volume on x402", citando a Cryptonews; datos de abril 2026 | https://eco.com/support/en/articles/14839402-x402-protocol-explained | página del 4-nov-2026; datos de abr-2026 | Coincide con I1 (fuente secundaria) | No se cita (se cita I1) |
| I1c | (misma cifra) | "~167M settled transactions by Q1 2026"; tabla "Cumulative settled transactions ~167M"; sin fuente para esa cifra | https://presenc.ai/research/x402-protocol-adoption-tracker-2026 | 15-may-2026 | Rango coincide; la fecha "Q1" no coincide con el post de Base (20-abr = Q2). Blog sin fuente → se usa I1 | No |
| I2 | "respaldado por Coinbase, Cloudflare, Stripe, Visa y Circle" | Premier members de la x402 Foundation: "Adyen, Amazon Web Services (AWS), American Express, Circle, Cloudflare, Coinbase, Fiserv, Google, Mastercard, Monad Foundation, MoonPay, Ripple, Shopify, Solana Foundation, Stellar Development Foundation, Stripe, and Visa"; 40 organizaciones en total | https://www.linuxfoundation.org/press/linux-foundation-announces-operational-launch-of-x402-foundation-to-standardize-internet-native-payments-for-ai-agents-and-applications | 14-jul-2026 (copia guardada 20-dic-2026) | **VERIFICADO** como "miembros de la x402 Foundation (proyecto de la Linux Foundation)". No respaldan ninguna cifra de este paquete ni a MIDAX. | Sí: Show HN, como "members include" |
| I3 | ~50% de la actividad gamificada/artificial | "roughly half of observed x402 transactions reflect artificial activity"; Artemis lo llama actividad "gamified" y la separa en 2 grupos: *self-dealing* y *wash trading* | https://www.coindesk.com/markets/2026/03/11/coinbase-backed-ai-payments-protocol-wants-to-fix-micropayment-but-demand-is-just-not-there-yet (Sam Reynolds) | 11-mar-2026 (copia guardada 26-oct-2026) | **VERIFICADO** como "≈ la mitad de las **transacciones observadas**". CoinDesk no dice si es del conteo o del volumen en $; el texto dice "transactions" → se usa así. | Sí: Show HN, post B (x402), post C (MCP); opcional en 03 (recomendado no) |
| I4 | ~$28K/día **real** | "about 131,000 transactions generating roughly $28,000 in volume, with the average payment worth around $0.20" (instantáneas diarias recientes) y en el resumen: "only about $28,000 in daily volume, much of it from testing". CoinDesk **no** da cifra de volumen "real" o "genuino". | CoinDesk, misma nota que I3 | 11-mar-2026 | **NO CONSTA** como "real". presenc.ai la pone como "Estimated real-commerce daily volume ~$28,000 · Per CoinDesk reporting": eso **no coincide** con CoinDesk, que la da como volumen total observado. | No como "real" |
| I4b | ~$28K/día (volumen **total** observado) | igual que I4 | CoinDesk | 11-mar-2026 | **VERIFICADO** con la etiqueta de CoinDesk: ~131K transacciones y ~$28K de volumen **total** por día en instantáneas recientes | Sí: solo Show HN, como "~$28K in total volume" |
| I5 | eco.com como fuente del ~50% y de los ~$28K/día | eco.com (artículo 14839402) no da ni el porcentaje gamificado ni los $28K; solo 165M y ~$50M acumulados | eco.com, misma URL que I1b | 4-nov-2026 | **NO CONSTA** en eco.com | No se cita eco.com |
| I6 | Cifras más nuevas que aparecieron en la búsqueda | ">200 million transactions as of June 2026" (Major Matters x402 Adoption Tracker, citado por Forkast vía Glenbrook); "75.41 million transactions over the last 30 days" (Forkast, 10-jul-2026); Artemis ">95% … protocol signaling not buyer-seller exchange" (Glenbrook/Forkast) | https://glenbrook.com/payments_news/the-x402-foundation-activated-a-27-year-old-internet-code-200-million-transactions-later-the-real-volume-is-still-tiny/ ; https://forkast.news/half-of-x402s-transaction-volume-is-artificial-the-infrastructure-layer-keeps-building-anyway/ | jun–jul-2026 | **NO CONSTA**: no las abrí en la fuente primaria (Major Matters, Artemis). Forkast dice en su propia página que el autor es una IA. | No |

### Dónde entró cada cifra

- **04 · A (Show HN), primer comentario:** I2 (miembros), I1 (>165M, abril 2026), I3 (≈ la mitad de las transacciones observadas, marzo 2026), I4b (~131K tx y ~$28K de volumen total por día, marzo 2026). Con notas [1] [2] [3] y URL al final del comentario. Límite nuevo, que sale de /docs/method ("not volume"): "uptime, output quality, volume or safety, and it doesn't tell real activity from artificial activity".
- **04 · B (comunidad x402):** solo I3, con enlace a CoinDesk. Límites: se suma "not volume" y "doesn't tell real activity from artificial activity".
- **04 · C (comunidad MCP):** solo I3, con enlace a CoinDesk. Mismos límites.
- **03 (PR x402):** **nada** en la descripción. Sección 4b nueva con la razón y una línea opcional (solo I3) por si Ikar la quiere.
- **04 · D (mensaje de 5 líneas):** sin cambios (no se pidió).

### Lo que NO se escribe con este dato

- "$28K/day of real volume" o "real commerce is $28K/day" (I4: NO CONSTA).
- "half of x402 **volume** is fake" (CoinDesk habla de transacciones observadas).
- "half of 165M" o cualquier cruce de cifras de fechas distintas.
- "Coinbase, Visa… back MIDAX" o "backed by" pegado a MIDAX. Los miembros son de la x402 Foundation, no tienen relación con MIDAX.
- "MIDAX detects wash trading / fake activity" o que MIDAX resuelve el problema. /docs/method dice "not volume"; el texto dice lo contrario: MIDAX no separa actividad real de artificial.
- Cualquier cifra sin su fecha (las de industria son de mar–abr 2026; al 21-dic tienen ~8-9 meses).

### Aviso para Ikar (riesgo)

Artemis incluye el *self-dealing* (comprarse a uno mismo) dentro de lo "gamificado". Citar ese dato invita a la pregunta por las 4 autocompras de MIDAX en Algorand ($0.12) que anotó Ben 10 (bloqueo 5 de arriba). El paquete no dice nada sobre autocompras, ni a favor ni en contra. Decide la respuesta pública antes del Show HN, o quita del Show HN el párrafo de CoinDesk/Artemis.
