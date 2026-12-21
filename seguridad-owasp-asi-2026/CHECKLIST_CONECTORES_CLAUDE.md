# CHECKLIST: conectores de Claude para los 3 frentes (1 página)

**PROPUESTA de Oden, 21-dic-2026. Solo Ikar la aplica; Oden no toca ninguna cuenta.**
Dónde: claude.ai > Organization settings > Connectors > (cada conector) > Tools. Cada herramienta se pone en **Allow**, **Ask** o **Blocked**.
Por qué aquí y no en settings.json: los hilos de Projects en la nube no aplican el settings.json del repo, y el panel vale para toda la cuenta. Así se cierran ASI02 (mal uso de herramientas) y ASI04 (cadena de suministro).
Antes de aplicar: Lazlow y Robin confirman en BANDEJA si usan algo marcado como Blocked. Si ninguno contesta en 1 corte, se bloquea; si alguien lo necesita después, lo pide.

## 1. Apagar del todo (ningún frente lo usa según lo que consta)
- [ ] Conectores a medio conectar: Amazon Selling Partner, CoinDesk, Oxford Economics, PayPal, Slack, TikTok for Business. Se dejan sin conectar.
- [ ] CourtListener: está vencido. No reconectarlo (es de Solón, fuera del proyecto).
- [ ] Kling: generar con créditos. Apagar, salvo que la Fábrica diga que lo usa.
- [ ] Interruptor "Claude encuentra códigos de verificación" (Organization settings): apagar.

## 2. Por conector: qué queda en cada modo

| Conector | Blocked | Ask (con clic de Ikar) | Allow | Quién lo usa |
| --- | --- | --- | --- | --- |
| Gmail (3 buzones) | enviar, responder, reenviar, papelera, borrar etiqueta, marcar spam | — | buscar, leer, crear borrador | Oden y Duets (leer) |
| Google Drive | compartir, papelera | — | buscar, leer, crear archivo | Todos (BANDEJA) |
| Google Sheets / Docs | borrar hoja, borrar filas, limpiar rangos | — | leer, escribir celdas, editar doc | Oden (mapas) |
| Google Calendar | borrar evento | crear evento | leer | Oden |
| Notion | borrar páginas y bases | crear o mover páginas | buscar, leer | NO CONSTA (preguntar) |
| Render | cambiar variables de entorno, suspender, crear servicios, bases de datos o cron | lanzar deploy | listar, ver logs y métricas | MIDAX402 (Robin) |
| Zapier | **ejecutar escritura, `run_workflow`, crear, publicar o borrar flujos**, todo lo de GitHub, enviar correo, borrar archivos | — | listar flujos, ver corridas | Oden (leer los 2 Zaps) |
| Zernio | **`call_tool`**, borrar, despublicar, mensajes directos, responder comentarios | crear o publicar post | cuentas, analítica | Fábrica: NO CONSTA (preguntar) |
| vidIQ | generar video, imagen o audio, publicar, borrar comentarios | — | estadísticas, búsqueda | NO CONSTA (preguntar) |

En negrita van las herramientas comodín: llaman a otras por nombre y se saltan un bloqueo puesto herramienta por herramienta. Van siempre en Blocked.

## 3. Fuera del panel de conectores (también Ask)
- [ ] Navegador con sesiones reales (Claude in Chrome) y control de la PC: Ask. Con ellos se puede enviar o publicar por la web aunque el conector esté bloqueado.
- [ ] Crear o disparar tareas programadas (rutinas): Ask. Una rutina nueva siempre necesita el sí de Ikar.

## 4. Las únicas 3 acciones de escritura que piden clic de Ikar
1. Publicar en redes (Zernio o vidIQ), si la Fábrica publica por ahí.
2. Lanzar un deploy de MIDAX402 en Render.
3. Crear una rutina o un evento de calendario.
Todo lo demás de escritura hacia afuera va en Blocked. El correo sale como borrador.

## 5. Después de aplicar
- [ ] Ikar escribe en el hilo de Oden: "aplicado, fecha". Oden pasa ASI02 a PARCIAL o CUBIERTO en `README.md`.
- [ ] Se revisa en la revisión mensual de `SEGURIDAD.md`, punto 4.
