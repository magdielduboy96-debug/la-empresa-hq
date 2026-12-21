# settings.oden.json: Oden y Talos en la-empresa-hq (PROPUESTA)

**PROPUESTA de Oden, 21-dic-2026.** Crear `.claude/settings.json` en este repo es un cambio al repo, así que espera el sí de Ikar.

## Qué cambia frente a la base

- **allow extra: lectura de conectores.** Gmail (buscar, leer hilos y mensajes, etiquetas, borradores), Drive (buscar, leer, metadatos, recientes), Calendar (ver eventos y calendarios), Sheets (leer valores), Docs (leer), Notion (buscar y leer) y Render (servicios, deploys, métricas y logs). Así Talos no pide un clic por cada lectura.
- **Sin ask para mensajes entre sesiones:** Oden coordina, así que `send_message` no le pide clic. Crear o disparar rutinas sí lo pide (`PROTOCOLO_DUET.md` §3.4).
- **deny y el resto del ask:** iguales a la base (ver `settings.base.md`).

## Qué revisa Oden antes de usarla

1. **Nombres locales.** Las reglas de allow usan el nombre local `mcp__claude_ai_<Conector>__...`, porque en allow no se puede poner `*` en el nombre del servidor (doc oficial). Hay que confirmar en `/permissions` que coincide con el nombre real. Si no coincide, la regla no aprueba nada y Claude Code sigue preguntando, que es el lado seguro.
2. **Los buzones 2 y 3 de Gmail** tienen otro nombre de servidor (NO CONSTA cuál). Para que sus lecturas no pidan clic, se agregan por nombre exacto, tal como salen en `/permissions`.
3. **Render `list_environment_variables` queda en deny.** Si esa herramienta devuelve los valores, leerla rompe `POLITICA.md` §2.3. Los nombres de las variables los dan Robin o Ikar desde el panel. Si se confirma que solo devuelve nombres (hoy NO CONSTA), puede pasar a ask.
4. **Escribir en Drive, Sheets y Docs** (BANDEJA y mapas) no está en allow: en modo default pide el clic. Si eso da fatiga, se agregan solo `create_file` y `update_values` por nombre exacto, con el sí de Ikar. Compartir y papelera siguen en deny.

## Dónde vale

- **Vale:** en Talos en la PC, o en una sesión de un solo repo en la nube.
- **No vale:** en los hilos de un Project. Ahí el freno es el panel de conectores (`../README.md` §5).
