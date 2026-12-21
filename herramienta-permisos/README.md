# herramienta-permisos

Página estática (`index.html`, un solo archivo) que genera un `settings.json` endurecido para Claude Code y un checklist de 10 puntos del OWASP Top 10 for Agentic Applications 2026 (ASI01 a ASI10). Está en español simple y es genérica: no trae nombres, datos privados ni secretos.

## Cómo se usa

1. Abre `index.html` con doble clic. Funciona sin internet.
2. Marca tu entorno: sistema operativo, git, `.env` o credenciales, conectores MCP (con el nombre del servidor si lo sabes), correo, contenido externo, skills de terceros, varios agentes, 2FA y topes de gasto.
3. El JSON y el checklist se actualizan solos. Usa **Descargar settings.json** o **Copiar al portapapeles**.
4. **Revisa cada regla antes de usarla.** Es una guía, no una garantía.
5. Guarda el archivo en `.claude/settings.json` (proyecto), `.claude/settings.local.json` (solo tú) o `~/.claude/settings.json` (todos tus proyectos). Si ya tienes uno, copia solo las reglas que falten.
6. Comprueba con `/status`, `/permissions` y `claude doctor`.

## Qué genera

- `permissions.deny`: lectura de `.env`, llaves y carpetas de credenciales (según el sistema operativo, incluido `/mnt/c/Users/*` en WSL), `rm -rf`, `sudo`, push forzado, y `curl`/`wget` si lees contenido externo.
- `permissions.ask`: `git push`, `reset --hard`, despliegues, instalar paquetes si lees PRs externos, editar `settings*.json` o `.mcp.json`, y herramientas MCP que escriben (por ejemplo `mcp__*__*send*`, `mcp__*__*deploy*`).
- `permissions.allow`: solo lectura básica (`ls`, `pwd`, `git status/diff/log/show`) y la lectura de herramientas MCP (`get_`, `list_`, `search_`, `read_`) de los servidores que nombres, salvo correo, automatización y redes sociales.
- `defaultMode: "default"`, `disableBypassPermissionsMode: "disable"` y `enableAllProjectMcpServers: false`.

La sintaxis se comprobó el 21-dic-2026 en la documentación oficial: reglas `Tool(especificador)`, el orden deny → ask → allow, rutas `~/` y `//`, comodines en el nombre de la herramienta para reglas `ask`/`deny`, y `mcp__<servidor>__<tool>` sin paréntesis.

## Límites que conviene saber

- Una regla de Bash no frena el mismo comando escrito de otra forma (`/usr/bin/curl`, `sh -c '...'`). Para un bloqueo real usa el sandbox de Claude Code o un contenedor.
- Las reglas MCP genéricas se guían por palabras en el nombre de la herramienta: pueden pedir permiso de más y, si una herramienta tiene un nombre raro, no cubrirla. Confírmalo en `/permissions`.
- `Read(**/.env.*)` también bloquea `.env.example`. Si lo necesitas, quita esa regla o agrega una excepción.

## Privacidad

- Todo en línea: HTML, CSS y JS. No usa CDN, fuentes externas, `fetch`, analítica ni `localStorage`.
- Una Content-Security-Policy (`default-src 'none'; connect-src 'none'`) bloquea cualquier conexión.
- Las entradas se insertan con `textContent`. Los nombres de servidor se limpian a `[A-Za-z0-9_-]`.

## Prueba (Playwright, Chromium headless, contexto sin red)

Un script de Playwright (fuera del repo) marca opciones, valida con `JSON.parse` el `<pre>` y el archivo descargado, prueba 120 combinaciones al azar, el reset, una entrada con HTML malicioso, las etiquetas de cada input y que el checklist tenga ASI01 a ASI10 con OK o Revisar. Resultado del 21-dic-2026: 0 fallos, 0 errores de consola y 1 sola petición (`file://`). Contraste: todas las parejas de color ≥ 7:1 en tema claro y oscuro. No se encontró desbordamiento horizontal de 360 a 1400 px.

## Fuentes

- https://code.claude.com/docs/en/settings
- https://code.claude.com/docs/en/permissions
- https://genai.owasp.org/top-10-for-agentic-applications-2026/
