# settings.midax402.json: Robin e Igor en el repo de MIDAX402 (PROPUESTA)

**PROPUESTA de Oden, 21-dic-2026.** La decide Robin en su repo; Oden no entra en el código de MIDAX402 (`POLITICA.md` §1). Necesita el sí de Ikar.

## Qué cambia frente a la base

- **deny extra: material de llaves.** No se pueden leer la carpeta `keystore/` ni los archivos con `mnemonic` en el nombre. `.env`, `*.pem`, `*.key` y `*.keystore` ya vienen de la base. La llave de firma es lo único irreemplazable de MIDAX (Auditoría, fila 24).
- **deny extra: Zapier, Zernio y vidIQ enteros.** El expediente no muestra que MIDAX los use. Kling ya está bloqueado en la base.
- **Render:**
  - Desplegar (`trigger_deploy`) pide el clic. Es la acción 2 de Always ask en `SEGURIDAD.md`.
  - Cambiar o **leer** variables, suspender y crear servicios: **deny**. Entre esas variables está el interruptor del gasto de la billetera (Auditoría, A1-H3).
- **`gh pr merge` pide el clic.** Ikar aprueba cada merge (EXPEDIENTE).
- **allow extra:** leer midax402.com y la documentación de render.com.
- Lo demás es igual a la base (ver `settings.base.md`).

## Qué revisa Robin antes de usarla

1. **El nombre real del archivo de la llave de firma o de la billetera,** si existe una copia local. Solo el nombre, **sin abrirlo**. Se agrega a deny.
2. **El comando que podría mover fondos o encender el gasto de la billetera** (NO CONSTA cuál es). Se agrega a deny por nombre exacto.
3. **Merges:** si Ikar siempre hace los merges él mismo, `gh pr merge` pasa de ask a deny.
4. **`curl` pide el clic.** Si revisar servicios x402 de prueba lo vuelve pesado, se agrega a allow solo el comando exacto contra el servicio de ensayo, nunca un `curl *` abierto. Lo que devuelven esos servicios es texto de extraños (ASI01).
5. **ASI04:** ¿las dependencias están fijadas con versión exacta o archivo de bloqueo? Sí o no, en BANDEJA.
6. **Render `list_environment_variables`:** si se confirma que solo devuelve nombres (hoy NO CONSTA), puede pasar a ask.

## Dónde vale

- **Vale:** en Igor en la PC, o en una sesión de un solo repo en la nube.
- **No vale:** en los hilos de un Project, y la oficina de Robin está en Projects (`arranque/ROBIN.md`). Ahí el freno real es el panel de conectores de claude.ai, más, como opción, los ajustes gestionados (`../README.md` §5).
