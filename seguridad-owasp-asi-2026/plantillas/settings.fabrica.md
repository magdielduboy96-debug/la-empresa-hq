# settings.fabrica.json: Lazlow y Proteo en el repo de la Fábrica (PROPUESTA)

**PROPUESTA de Oden, 21-dic-2026.** La decide Lazlow en su repo; Oden no entra en el código de la Fábrica (`POLITICA.md` §1). Necesita el sí de Ikar.

## Qué cambia frente a la base

- **deny extra: sesiones de subida.** No se pueden leer archivos de cookies o sesiones: `*cookies*`, `storage_state*.json`, `storageState*.json` y `*.session`. Quien copia una cookie entra a la cuenta sin contraseña ni 2FA (Auditoría, A1-H5).
- **deny extra: Render y Zapier enteros.** El expediente no muestra que la Fábrica los use: Render es de MIDAX y los Zaps son de Oden e Ikar. Si alguno hace falta, se quita esa línea.
- **ask: publicar y navegador.** Publicar en Zernio o vidIQ y usar el navegador o el control de la PC piden el clic. Subir un clip y enviar el enlace a Content Rewards llevan el clic de Ikar (`POLITICA.md` §1). Además, el envío va en los 30 min después de publicar, así que Ikar tiene que estar de todos modos (Auditoría, fila 25).
- Lo demás es igual a la base (ver `settings.base.md`).

## Qué revisa Lazlow antes de usarla

1. **El nombre real del archivo de sesión o de cookies,** si existe. Solo el nombre, **sin abrirlo**. Se agrega a deny como `Read(**/<nombre>)`.
2. **El comando exacto que sube un clip o envía el enlace.** Hoy su nombre NO CONSTA. Se agrega a ask.
3. **Comandos de trabajo** (`ffmpeg`, `yt-dlp`, el juez visual). No están en ninguna lista, así que en modo default piden permiso. Si da fatiga, se agrega a allow el comando exacto, nunca con `*` antes del subcomando, y con el sí de Ikar.
4. **ASI04:** ¿las dependencias están fijadas con versión exacta o archivo de bloqueo? Sí o no, en BANDEJA.
5. **M-14 (repo externo):** "leer, no instalar". `pip install` y `npx` ya piden el clic.

## Dónde vale

- **Vale:** en Proteo en la PC, o en una sesión de un solo repo en la nube.
- **No vale:** en los hilos de un Project. Ahí el freno es el panel de conectores (`../README.md` §5).
