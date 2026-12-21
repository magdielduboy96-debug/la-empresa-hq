# RESPALDO 3-2-1: lo que hoy tiene una sola copia

**Primera versión, 21-dic-2026. Regla 3-2-1: 3 copias, en 2 lugares distintos, y 1 fuera de la nube principal.**
Aquí nunca se escriben valores de llaves, tokens ni contraseñas. Solo nombres y dónde vive cada copia.

| # | Qué | Copia 1 (hoy) | Copia 2 (propuesta) | Copia 3, fuera de la nube (propuesta) | Quién | Cada cuánto | Costo |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | BANDEJA (bitácora) | Google Drive | Descarga manual de la carpeta a la PC de Ikar | USB guardado aparte | Ikar | 1 vez al mes (revisión mensual de SEGURIDAD) | $0 |
| 2 | 00_MAPAS_MAESTROS (tablero y mapas) | Google Drive | Descarga a la PC (Sheets como .xlsx, Docs como .docx) | El mismo USB | Ikar | 1 vez al mes | $0 |
| 3 | Reglas y protocolos | Repo la-empresa-hq (GitHub) | Clon en la PC de Ikar | El mismo USB (zip del repo) | Ikar | 1 vez al mes | $0 |
| 4 | Skills propias, instrucciones de cada Project y memoria de Oden | Solo en Anthropic | Copia en texto en el repo, carpeta `respaldo-anthropic/` (sin datos personales) | El mismo USB | Oden prepara; Ikar aprueba qué entra | Al cambiar una skill o instrucción | $0 |
| 5 | Llave de firma de MIDAX402 y llave de billetera | Solo en Render (NO CONSTA otra copia) | Gestor de contraseñas de Ikar | Papel o USB cifrado en lugar seguro | Robin dice sí o no; Ikar guarda | Una vez, y al rotar | $0 |
| 6 | Inventario de llaves por nombre (qué existe, dónde, ENCENDIDO/APAGADO) | Notas de Oden | `SEGURIDAD.md` (solo nombres) | El mismo USB | Oden | En la revisión mensual | $0 |
| 7 | Códigos de respaldo de 2FA (Google, GitHub, Render y los que se agreguen) | NO CONSTA dónde están | Gestor de contraseñas | Papel guardado aparte del teléfono | Ikar | Una vez, y al regenerarlos | $0 |
| 8 | Hoja ENVÍOS + INGRESOS (cuando exista) | Google Drive | Descarga .csv a la PC | El mismo USB | Dueño de la caja | 1 vez al mes | $0 |
| 9 | Repo de la Fábrica | GitHub (fabrica-latitud-gta, COMPROBADO) | PC de Lazlow/Ikar | USB | Lazlow | 1 vez al mes | $0 |
| 10 | Repo de MIDAX402 | GitHub (MIdax402) | PC de Ikar | USB | Robin | 1 vez al mes | $0 |

## Prueba
Una vez al trimestre, abrir una copia del USB y comprobar que se lee. Un respaldo que nunca se abrió no cuenta.

## Qué NO se hace todavía
Nada de respaldos con scripts ni crons, nada de segunda nube y nada de VPS, hasta el primer pago real.
