# settings.base.json: el piso común (PROPUESTA)

**PROPUESTA de Oden, 21-dic-2026.** No se usa hasta que el dueño del repo la revise y Ikar diga sí. Las otras 3 plantillas salen de esta.

## Para quién y dónde se pone

- **Para:** cualquier repo de La Empresa donde trabaje Claude Code.
- **Dónde:** se copia como `.claude/settings.json` en la raíz del repo.
- **Vale en:** Claude Code en la PC, o en una sesión en la nube con un solo repo y fuera de un Project.
- **No vale en:** los hilos en la nube de un Project, porque no leen las reglas del repo (`../README.md` §5). Ahí manda el panel de conectores de claude.ai.

## Qué hace

**deny (nunca, aunque alguien lo pida):**
- Leer `.env`, llaves (`*.pem`, `*.key`, `id_rsa`...), credenciales, carpetas `secrets/` y las carpetas de llaves de la PC (`~/.ssh`, `~/.aws`, `~/.config/gh`, `~/.git-credentials`...).
- `rm -rf` (en sus formas comunes), `sudo` y `git push` forzado (`--force`, `-f`, `+rama`).
- Comandos que imprimen secretos: `printenv`, `env`, `set`, `export -p`, `gh auth token` y `git credential`.
- La lista Blocked de `SEGURIDAD.md`:
  - Gmail: enviar, responder, reenviar, papelera, borrar etiqueta y marcar spam.
  - Drive: compartir y papelera. Sheets: limpiar rangos. Calendar: borrar eventos. Notion: borrar.
  - Render: cambiar variables, **leer** variables, suspender y crear.
  - Zapier: escritura, correo, GitHub, borrar y sus comodines.
  - Zernio: borrar, despublicar, mensajes directos y responder comentarios.
  - vidIQ: generar con créditos, subir y borrar. Kling: todo.

**ask (pide el clic de Ikar):**
- Cualquier forma de `git push`; `git reset --hard` y `git clean`.
- `gh pr merge`, `gh pr create`, `gh release`, `gh repo`, `gh api`, `gh secret`, `gh workflow run` y `gh auth`.
- `render` (la línea de comandos de Render).
- Lo que puede sacar datos: `curl`, `wget`, `ssh`, `scp` y `rsync`.
- Instalar o publicar paquetes: `pip`, `uv`, `uvx`, `npm`, `npx`, `pnpm` y `yarn`.
- `crontab` y `systemctl`.
- Publicar en redes (Zernio, vidIQ) y desplegar o arrancar cosas en Render.
- El comodín `call_tool` de Zernio.
- El navegador con sesiones reales y el control de la PC.
- Crear o disparar rutinas, y los mensajes entre sesiones (Claude Code Remote).

**allow (sin preguntar), solo lectura común:**
- `git status`, `git diff`, `git log`, `git show` y `git blame`; `ls`, `wc` y `python3 -m json.tool`.
- Leer la documentación de Claude y de OWASP.

**Además:**
- `defaultMode: "default"`: pregunta antes de editar o correr comandos.
- `disableBypassPermissionsMode: "disable"`: nadie entra al modo que se salta los permisos.
- `enableAllProjectMcpServers: false`: no se aprueban de un golpe los servidores MCP del `.mcp.json` de un repo (ASI04).

## Desvío consciente

El pedido decía "ask" para enviar correo y cambiar variables. Aquí van en **deny** porque `SEGURIDAD.md` los deja en Blocked: hoy la salida normal del correo es el borrador. Si Ikar decide abrirlos, se mueve la línea de deny a ask.

## Qué revisa el dueño antes de usarla

1. **Comandos de uso diario.** Si un comando que está en ask lo usas muchas veces al día, dilo en BANDEJA. No lo pases a allow sin el sí de Ikar.
2. **`.env.example`.** Queda bloqueado por `Read(**/.env.*)`. Si hace falta leerlo, se agrega en deny, justo después de esa regla, `Read(!**/.env.example)`, y se prueba con `/permissions`.
3. **Nombres de los conectores.** En la PC salen como `mcp__claude_ai_<Conector>__<herramienta>`; en la nube, como `mcp__<Conector>__<herramienta>`. Las reglas usan `*` para cubrir los dos (por ejemplo `mcp__*Gmail*__send_message`). Que el `*` en medio funcione en tu versión: NO CONSTA. Se mira en `/permissions` y en `claude doctor` que ninguna regla salga como inválida.

## Cómo se comprueba y cómo se deshace

- **Comprobar:** `/status` (la línea "Setting sources" debe nombrar el archivo del proyecto), `/permissions` y `claude doctor`.
- **Deshacer:** borrar `.claude/settings.json` o la regla que moleste. No toca nada fuera de Claude Code.

## Lo que no hace

- No es una frontera de seguridad. Una regla de Bash mira el texto del comando: `Bash(rm *)` no frena `/bin/rm` ni `bash -c '...'`. Lo dice la propia doc.
- No cubre a Lina (Antigravity) ni a Ben 10 (Gemini).
- JSON válido: pasa `python3 -m json.tool` y el esquema publicado en schemastore.org (comprobado el 21-dic-2026).
