# Soccer Coach Simulator

Juego de entrenador de fútbol para móvil y navegador. Eliges uno de 16 clubes reales de LaLiga y lo diriges durante **10 temporadas** de 30 jornadas.

## Qué incluye
- **Pizarra**: 4 formaciones (4-3-3, 4-4-2, 4-2-3-1, 3-5-2), 11 roles, movimiento de jugadores y XI automático. Jugar fuera de posición penaliza.
- **Partido en directo**: minuto a minuto, cambios (3), descanso, tarjetas y lesiones, con velocidad x1/x3/x8.
- **Entrenos**: 3 tareas semanales (táctica, técnica, físico, porteros) que suben la forma del equipo a cambio de fatiga.
- **Mercado**: fichar y vender jugadores, contratar cuerpo técnico (preparador, fisio, analista…).
- **Cantera**: ojeo, juveniles con potencial y mejora de nivel.
- **Estadio**: obras de Gradas, Luces, VIP y Césped que mejoran ingresos y rendimiento.
- **Liga**: clasificación, goleadores, palmarés y objetivo de la directiva.
- Guardado automático (localStorage) y funciona sin conexión (PWA).

## Archivos
`index.html` (todo el juego), `manifest.webmanifest`, `sw.js`, `icon.svg`.

Sin dependencias ni build: abre `index.html` o publícalo en GitHub Pages.


## Fase 1 (dic 2026)
- 20 equipos reales de Primera 2026-27 con plantillas de hasta 31 jugadores (nombres, posiciones y nacionalidades de Wikipedia y prensa; medias y edades estimadas).
- Liga de 38 jornadas.
- Parones de selecciones: los internacionales pueden perderse una jornada y volver cansados o lesionados.
- Nuevo modo 🔁 Cambios en la Pizarra: elige dos jugadores y confirma.
- Plantilla máxima 30, mínima 16.

Próximas fases: Segunda División y club propio; Copa del Rey y Champions.

## Fase 2 (dic 2026)
- 2ª División con los 22 equipos reales 2026-27 (plantillas de Wikipedia; medias y edades estimadas).
- Dos divisiones simuladas a la vez. Arrancas desde abajo.
- Ascensos: 2 directos y play-off (3º-6º). Descensos: 3 de Primera; 4 de Segunda a Primera Federación (fin de carrera).
- Los clubes que bajan a Federación se reponen con clubes con plantilla generada.
- Crear club propio: sustituye a cualquier equipo y hereda su nivel, presupuesto y estadio.

Próxima fase: Copa del Rey y Champions League.

## Fase 3 (dic 2026)
- Copa del Rey: 32 equipos (20 de Primera + 12 de Segunda), eliminatoria a partido único con penaltis.
- Champions League: 4 españoles (los 4 primeros de Primera) y 28 clubes europeos con plantillas genéricas; 8 grupos y eliminatorias.
- Partidos extra intercalados con la liga, con cansancio, lesiones, taquilla y primas.
- Nueva pestaña 🥇 Copas.
