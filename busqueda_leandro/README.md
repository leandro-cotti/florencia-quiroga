# Búsqueda de trabajo de Leandro

Objetivo: posición remota de desarrollador (Senior Full Stack / Backend, TypeScript) en una empresa del exterior, con un piso de USD 5.000 por mes (USD 60k/año o USD 31/h). Referencia: en FactoryFix cobraba USD 5.250 por mes.

## Correr una tanda nueva

1. `git pull` para tener `postulaciones_vistas.txt` al día.
2. En Claude Code, desde la raíz del repo: "Corré una tanda nueva de la búsqueda de Leandro". El agente es `.claude/agents/buscador-empleo-dev.md`.
3. La tanda se corre con 4 agentes en paralelo, uno por fuente, y cada uno escribe su parcial en `parciales/`:
   - `linkedin`: LinkedIn Empleos y posts, con Chrome. Es el único que usa Chrome.
   - `ats`: avisos directos en Greenhouse, Lever, Ashby, Workable y Wellfound, vía búsquedas `site:` y las APIs públicas de los ATS.
   - `hn_boards`: HN "Who is hiring?" del mes y boards remotos con API (Remotive, RemoteOK, Himalayas, Jobicy, WWR, Get on Board).
   - `empresas_marketplaces`: empresas de producto que contratan en Argentina y talent marketplaces que pagan en USD.
4. Quien orquesta consolida en `tanda_AAAA-MM-DD.md`, deduplica y agrega las posiciones nuevas a `postulaciones_vistas.txt` (formato `empresa | rol | url`).
5. Commit y push a `main`.

## Archivos

- `tanda_*.md`: posiciones verificadas de cada tanda.
- `postulaciones_vistas.txt`: todo lo ya entregado, para no repetir.
- `postulaciones.md`: seguimiento de a dónde se postuló y en qué estado está cada proceso.
- `parciales/`: salida de cada agente.
- `respuestas/`: respuestas abiertas ya escritas para cada formulario, para reutilizar.

## Completar un formulario

Pedí "llená este formulario: <link>". Las reglas están en `.claude/agents/postulador-dev.md`: toda la experiencia del CV, respuestas con evidencia real del código de sus proyectos, redacción de Senior Software Engineer y nunca enviar sin confirmación. Los datos de contacto no van al repo (es público).
