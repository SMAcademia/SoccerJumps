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

## Fase 4 – Tácticas, premios, tienda, entradas y personal

- **Tácticas con peso real**: plan de juego (Posesión, Presión alta, Contraataque, Bloque bajo) con ciclo piedra-papel-tijera frente al estilo del rival (contraestilo +3.5 %, estilo perdedor −2.5 %), mentalidad (defensiva/equilibrada/ofensiva) y presión (más presión = más cansancio). Se cambia en la Pizarra y también en directo durante el partido (🎯 Táctica). Con un Analista de Vídeo ves el estilo rival.
- **Que no ganen siempre los grandes**: más variación de forma por partido y por temporada, rotaciones de los clubes de Champions, y compresión del nivel de los rivales. Los títulos se reparten más entre Madrid, Barça, Atlético, Athletic, Villarreal, Betis, etc.
- **Premios con prima para el club**: Balón de Oro, Bota de Oro, Golden Boy, Guante de Oro, Pichichi, Zamora, Entrenador del Mes (cada 4 jornadas), Entrenador del Año y Equipo Revelación. Pestaña 🏅 Premios con las carreras en curso y tu historial.
- **Tienda del club** (💼 Club): camiseta, bufanda, taza, póster y gorra. Cada artículo tiene nivel (1–3) y política de precio (Popular / Normal / Premium). Depende del ánimo de la afición, de tus estrellas y de la Navidad.
- **Entradas**: precio general y precio propio para el próximo partido en casa. La ocupación influye en la taquilla y en la ventaja de local.
- **Personal** con niveles (★) y sueldo semanal: 2º entrenador, entrenador de porteros, preparador físico, psicólogo, médico, fisioterapeuta, analista de vídeo y ojeador de cantera, cada uno con funciones propias. Puedes despedir y fichar.
- Guardado `scs_save_v5` (las partidas de fases anteriores no son compatibles).

## Fase 5 – TV, mercado de entrenadores y estadio ampliable

- **Derechos de TV**: cada temporada eliges entre tres patrocinadores con condiciones distintas (adelanto en efectivo, pago semanal y duración de 1 o 2 temporadas; uno de ellos da prima si cumples el objetivo). Si juegas sin elegir se firma el equilibrado.
- **Mercado de entrenadores**: tras cada temporada puedes recibir ofertas de otros clubes de tu liga (más o menos ofertas según tu resultado). Se aceptan antes de jugar la J1; cambias de club con su plantilla, presupuesto y estadio.
- **Estadio**: nuevas ampliaciones (aparcamientos, fanzone, accesos PMR, gimnasio y campo auxiliar de cantera) además de gradas, luces, VIP y césped. El dibujo del estadio se genera con las mejoras: de campo de barrio a coliseo. Efectos: taquilla y aforo, tienda, patrocinio, ánimo de la afición, lesiones, recuperación, evolución de jugadores y calidad/plazas de la cantera.
- Guardado `scs_save_v6` (las partidas anteriores no son compatibles).

## Fase 6 – Directiva, pretemporada, finanzas y forma

- **Objetivos de la directiva** cada temporada: clasificación, dirección deportiva (fichar en tu posición más débil), cantera (subir canteranos), gasto neto en fichajes e ingresos. Cumplir da primas y confianza; fallar la baja. Con confianza muy baja y el objetivo de clasificación fallado, te destituyen.
- **Pretemporada** opcional: 3 amistosos y un cuadrangular a elegir (Modestos, Media tabla o Campeones). Dan rodaje (más rendimiento al empezar la liga) y forma, pero cansan y pueden lesionar. No cuentan para estadísticas ni sanciones.
- **Dinero**: la directiva puede inyectar presupuesto si vas bien; puedes pedirle dinero (riesgo según cantidad, resultados y confianza: concedido, parcial, rechazado o enfado) y pedir préstamos bancarios a 1–3 temporadas con cuotas semanales.
- **Forma de los jugadores**: la media efectiva sube o baja según goles, asistencias, resultados, cansancio y atributos (técnico, táctico, físico, mental). Se ve con ▲/▼ en la Pizarra.
- Guardado `scs_save_v7`.

## Fase 7 — Pretemporada obligatoria, atributos, ojeadores y salud

- **Pretemporada obligatoria**: hay que cerrarla antes de empezar la liga (los amistosos y el cuadrangular siguen siendo opcionales).
- **Mercado con ventanas**: verano (pretemporada + hasta J4) e invierno (J19–J22). Fuera de ventana solo se fichan agentes libres.
- **15 atributos** (control, tiro, pase, regate, entrada, anticipación, interceptación, despeje, blocaje, desplazamiento, velocidad, fuerza, agilidad, resistencia, mental). De ellos salen técnico, táctico, físico, mental, penaltis, faltas y portero. Penaltis y faltas directas se lanzan con el mejor especialista. Ficha del jugador con 📋.
- **Ojeo** (🔭): ojeadores con viajes de 3/6/9 meses por regiones del mapamundi, con filtro por atributo/mínimo/posición; observación de jugadores concretos; búsqueda por nombre. Sin información solo se ven datos personales (MED "?") y no se puede fichar; los rivales a los que te enfrentas quedan conocidos.
- **Nacionalidad**: el Athletic Club solo admite jugadores españoles (y su cantera es nacional); la directiva puede pedir un jugador de una nacionalidad concreta (objetivo de expansión).
- **Academias internacionales** por región (nivel 0–3) que aportan promesas cada temporada.
- **Enfermería**: Médico/Fisio acortan lesiones y Psicólogo bajas por salud mental (un tratamiento por baja). Las bajas mentales dependen del nivel mental, la forma y la fatiga.
- **Objetivos individuales** de entrenamiento por jugador o por posición (p. ej. delanteros → tiro).
- Guardado v8 (las partidas anteriores no son compatibles).

## Fase 8 — Tanda de penaltis interactiva

- En eliminatorias de Copa y Champions, si el partido acaba en empate se juega una **tanda de penaltis**.
- Eliges el **orden de tus 5 lanzadores** (o Auto); después, muerte súbita con el resto de la plantilla.
- **Portería de 9 zonas**: al lanzar eliges zona y paras un marcador (pulso) sobre la banda verde: más precisión, menos riesgo de fallar. Al defender eliges hacia dónde se lanza tu portero y el pulso mide los reflejos.
- Influyen el atributo de penaltis del lanzador y el de portero (los buenos tienen un marcador más lento). Botón "Simular el resto" para resolverla automáticamente.

## Fase 9 — Nuevo formato europeo + Europa League

- **Champions League** con el formato actual: **fase liga de 36 equipos y 8 jornadas** (8 rivales distintos, sin grupos). Los 8 primeros pasan directos a octavos, del 9º al 24º juegan un play-off a partido único y el resto queda eliminado; luego octavos, cuartos, semis y final.
- **Europa League** con el mismo formato (36 equipos). Clasifican de Primera: top 4 a Champions, 5º y 6º a Europa League.
- 66 clubes europeos (generados con plantillas genéricas); los 32 más fuertes juegan la Champions y los 34 siguientes la Europa League.
- Premios económicos por jornada de fase liga, puesto final y ronda (la Europa League paga la mitad). Pestaña Copas con tabla de clasificación y colores por zona.
- Guardado v9 (las partidas anteriores no son compatibles).

## Fase 10 — Cronología semanal real

- Calendario por **semanas reales** desde la temporada 2026-27 (10 ago 2026 en adelante; cada año +1), con paradas de selecciones (septiembre, octubre, noviembre y marzo) y parón navideño. Las fechas salen en la cabecera, en Oficina y en la nueva pestaña **📅 Calendario**.
- Copa y Champions/Europa League caen en miércoles de semanas aproximadas al calendario oficial; la Liga juega los sábados y, si hace falta, entre semana.
- **Máximo 2 partidos por semana** y nunca dos en el mismo hueco. Si una jornada de Liga entre semana coincide con Copa o competiciones europeas, el sistema la mueve solo a otra semana libre y muestra un aviso ("Calendario ajustado") que hay que aceptar.
- El mercado de fichajes sigue las fechas: verano (pretemporada, hasta el 31 ago) y enero.
- Guardado v10 (las partidas anteriores no son compatibles).

## Fase 11 · Pase por días
- El tiempo avanza día a día: cada partido (amistosos, torneo, liga, copa, Europa) tiene su fecha y el sistema avanza hasta ella.
- Botón **☀️ +1** pasa un día; **⏭ Sig. partido** salta hasta el siguiente día de partido (ejecuta solos los entrenos pendientes).
- La energía se recupera cada día (fisio, preparador y gimnasio ayudan) y ya no se desploma en pretemporada.
- Entrenos: se ejecutan en cualquier momento de la semana (no en día de partido), una vez por semana y tarea; la semana se reinicia el lunes.
- Pretemporada: amistosos y torneo con fecha propia; si pasas la fecha sin jugar, se descarta.

## Fase 12 · Dirección del equipo
- La pestaña «Pizarra» pasa a llamarse **Dirección del equipo**.
- 22 sistemas predefinidos con variantes: 4-4-2 (línea, rombo, doble punta), 4-3-3 (clásico, falso 9, con pivote), 4-2-3-1, 4-1-4-1, 4-5-1, 4-3-2-1, 4-4-1-1, 4-2-2-2, 3-5-2, 3-4-3, 3-4-1-2, 3-4-2-1, 3-5-1-1, 5-3-2, 5-4-1, 5-2-3.
- **Guardar como sistema nuevo**: guarda las posiciones y roles actuales con el nombre que quieras; se conserva entre partidas. Los sistemas propios se pueden borrar.

## Fase 13 · Buzón y menú lateral
- Nueva pantalla de inicio **Buzón** (estilo mensajería): mensajes urgentes y avisos de secretario técnico, cuerpo médico, directiva, etc., que se abren al tocarlos y llevan botones de acción. Debajo, las noticias.
- Navegación en **menú lateral ☰** (hamburguesa) agrupado: Equipo, Mercado y club, Competición. El icono muestra los mensajes urgentes.
- Amistosos y cuadrangular: son opcionales, con fecha propia, y se pueden **descartar** (desaparecen de la vista). No se pueden jugar una vez empieza la semana de la J1.

## Fase 14 · Plantilla, contratos, negociaciones y cesiones
- Arreglados los botones de acceso directo del buzón.
- Nueva sección **👥 Plantilla**: ficha de cada jugador con pestañas Deportivo (atributos), Personal (ánimo y sus causas, estado, estadísticas, % de victorias) y Contrato.
- **Contratos:** salario semanal, años, cláusula de rescisión, primas (gol, portería imbatida, victoria, objetivos), derechos de imagen, cláusula de reventa. Las primas se pagan al cerrar la temporada; al acabar el contrato el jugador se marcha libre. Otros clubes pueden pagar la cláusula de tus jugadores y tú la de los suyos.
- **Negociaciones (minijuego):** oferta, respuesta, contrapropuesta y medidor de tensión. Fichajes en dos fases (club con efectivo, intercambio de jugadores y reventa; después el jugador), pago de cláusula, renovaciones desde ambos lados y primer contrato de canteranos (residencia y viajes de familiares afectan a su ánimo).
- **Residencia** en Estadio.
- **Cesiones** de 1 o 2 temporadas con % de salario asumido y penalización para recuperar al jugador.

## Fase 15 · Roles, castigos, ofertas y cesión con opción
- Etiquetas de rol: **clave, importante, rotación, ocasional, promesa**. Las primas e imagen disponibles dependen del rol, la posición y la media del jugador; el rol también marca qué espera de su minutaje.
- Ficha de contrato: Renegociar, Ceder, **Traspasar** (negociación con otro club, con reventa), **Dar de baja** (penalización por el contrato restante) y **Apartar/sancionar** (multa o partidos, con motivo; un castigo sin incidente previo sienta mal al vestuario).
- **Incidentes inesperados** (llegadas tarde, fiestas, críticas en redes…): llegan al Buzón y decides charla, multa, apartar o ignorar.
- **Cesión con opción de compra** (entrada y salida).
- **Ofertas de otros clubes** (Primera, Segunda, Champions y Europa League): compra o cesión; aceptar, rechazar o negociar.
- Pantalla de negociación con dos avatares que cambian de expresión según la tensión y la respuesta.

## Avatares ilustrados (Fase 16)
Agente del club y futbolista usan ilustraciones propias incrustadas en el HTML (`AVIMG`, `avImg`). Las expresiones (neutral, feliz, preocupado, enfadado, triste) se generan deformando cejas, ojos y boca con parches SVG y efectos de cómic (destellos, gota, vena, lágrima). Tu lado usa el agente tal cual; el agente del club es el mismo dibujo con el traje en el color del club.

### Avatares por nacionalidad
Hay 6 agentes y 6 futbolistas ilustrados. El jugador sale según su nacionalidad (África, Latinoamérica, Mediterráneo, norte de Europa, Asia) y el agente del club según su procedencia; tu agente es siempre el mismo. Las caras con sonrisa abierta redibujan la boca al cambiar de expresión.

### Avatar de entrenador
Al empezar una partida se abre la pantalla "Tu entrenador" con 20 avatares (10 con traje y 10 casual) y vista previa de expresiones. Se puede cambiar después desde Oficina → 🧑‍💼 Mi entrenador. El avatar elegido se guarda en la partida y el agente o jugador rival nunca repite el tuyo.

## Estadísticas, cuerpo técnico y renovaciones
- **📊 Estadísticas**: estadísticas completas por jugador (PJ, minutos, goles, asistencias, tarjetas, porterías a cero) con filtros Todo / Liga / Copa / Europa, resumen del equipo y destacados. Se reinician cada temporada.
- **👔 Cuerpo técnico**: contratación, despidos, consejos dinámicos y mensajes semanales de cada especialista (también llegan al Buzón).
- **Renovaciones**: los años acordados se **suman** a los que le quedan al jugador y la tarjeta "contrato a punto de acabar" desaparece al cerrar el acuerdo.

## Economía realista y trofeos
- **Valores de mercado** con curva exponencial por media y edad (Bellingham ≈ €175M, 90+ ≈ €150–250M, 80 ≈ €22M, 70 ≈ €4M). Salarios proporcionales (estrellas ≈ €25–45M/año), primas, cláusulas y derechos de imagen escalados.
- **Ingresos** (taquilla, patrocinio, TV, tienda) con fuerte diferencia entre grandes y pequeños; premios de liga/copa/Europa, obras, cuerpo técnico, ojeadores y academias a escala real. Las partidas antiguas se migran automáticamente (`S.ks`).
- **Trofeos**: imagen de celebración al ganar Liga, Copa, Champions, Europa League y Mánager del mes, y palmarés con iconos en la pestaña Premios.

## Mapamundi de ojeo, modestos y goleadas
- **Ojeo con mapamundi**: se pulsa un continente (se ilumina en azul) y aparece el menú de países FIFA de la zona (o 🎲 Aleatorio). El ojeador vuelve con jugadores de ese país concreto.
- **Clubes modestos**: el dinero de TV se reparte de forma más igualada y los clubes de menor prestigio reciben un fondo de solidaridad al final de temporada.
- **Goleadas más realistas**: menos ventaja por posesión, conversión menos explosiva y el equipo que gana por 2+ goles levanta el pie (diferencias de 4+ pasan de ~25% a ~5% de los partidos del líder).

## Fase 16 · Pirámide RFEF, filiales, banderas y academias por país
- **1ª, 2ª y 3ª RFEF (grupo canario)** con plantillas inventadas: 20/18/18 clubes, ascensos y descensos de 4 plazas entre categorías, los 4 últimos de 3ª RFEF desaparecen (fin de carrera) y se reponen con clubes nuevos. Empieza en cualquier categoría; economía, premios, salarios y costes escalan por categoría. Los partidos entre clubes RFEF se simulan en modo rápido.
- **Filiales**: cada club tiene filial gestionado por el usuario (pestaña 🧒 Filial: subir/bajar jugadores). Real Madrid Castilla, Barça Atlètic, Bilbao Athletic, Villarreal B, Sevilla Atlético, Betis Deportivo, Valencia Mestalla, Las Palmas Atlético, Tenerife B, Celta Fortuna y Real Sociedad B compiten (no pueden ascender a la categoría del primer equipo); el resto tiene plantilla filial que no compite. Salen del filial a los 23 años.
- **Banderas** en nacionalidades; **academias por país**; **derechos de formación** (+20% al vender canteranos o jugadores formados en el club); nuevo puesto **Entrenador de Fútbol Base**.

### Fase 17
- 1ª RFEF: 17 clubes reales del Grupo 2 + filiales (Castilla, Villarreal B, Atlético Madrileño).
- 2ª RFEF: Grupo IV real (Andalucía, Extremadura, Canarias) con Betis Deportivo, Sevilla Atlético, Las Palmas Atlético y Tenerife B como filiales.
- 3ª RFEF Canarias: Grupo 12 real; UD Las Palmas C y CD Tenerife C dependientes. Un club puede tener varios filiales.

### Fase 18 · Cantera
- Juveniles entran con 14–16 años y están hasta los 18.
- Suben al primer equipo desde los 16 años (15 en 3ª RFEF) o al filial (15 si el filial está en 3ª RFEF).
- Al cumplir 19 pasan automáticamente al filial (si hay hueco) o salen de la cantera.

### Fase 19 · Todos los grupos RFEF
- 1ª RFEF: 2 grupos de 20 (40 clubes reales). 2ª RFEF: 5 grupos de 18 (90 clubes reales). 3ª RFEF: grupo canario.
- Ascensos: Segunda ⇄ 1ª RFEF (bajan 4, suben 2 por grupo); 1ª ⇄ 2ª RFEF (bajan 4 por grupo; suben los 5 campeones y los 3 mejores segundos); 2ª ⇄ 3ª RFEF (bajan los 4 peores colistas, suben 4). Los grupos se reequilibran solos y los clubes canarios prefieren el Grupo IV.
- Filiales de clubes de Primera/Segunda dependen de su primer equipo (un club puede tener varios). Las partidas antiguas se migran solas.

### Fase 20 · Copa del Rey y nivel europeo
- Copa: 64 equipos de todas las divisiones (20 de Primera, 20 de Segunda, 10 de 1ª RFEF, 10 de 2ª RFEF y 4 de 3ª RFEF; los filiales no juegan). 6 rondas a partido único (64avos, 32avos, octavos, cuartos, semis y final). El equipo de menor categoría juega en casa.
- Europa: los clubes extranjeros de nivel medio y bajo suben de nivel (los grandes se mantienen).
- Motor: menos goleadas (más freno al equipo que gana por 2+ goles y a partidos de 5+ goles en total).

### Fase 21 · Escudos originales y estadios por categoría
- Escudos generados por código (8 formas, 8 patrones y 4 adornos según el club, con sus colores y siglas). Son originales, no copian escudos reales. Aparecen en la cabecera, la tabla, el partido y el estadio.
- Estadios: Segunda y Primera empiezan con instalaciones profesionales; 1ª–3ª RFEF con instalaciones más modestas (césped artificial o natural según el club, iluminación básica).
- Cada categoría exige unas instalaciones mínimas; para ascender hay que cumplir los requisitos de la categoría superior: las obras no son automáticas y, si al acabar la temporada no se cumplen, el club cede su plaza de ascenso (sube el siguiente). Las partidas antiguas se ajustan al mínimo de su categoría.

## Fase 22 — Estadísticas del partido
Al terminar cada partido aparece una pantalla con marcador, posesión, tiros, tiros a puerta, ataques por izquierda/centro/derecha, faltas, tarjetas amarillas y rojas, cambios y MVP, más dos pestañas con las notas y estadísticas de los jugadores de local y visitante.

Cambios de la IA: los rivales hacen hasta 3 cambios (desde el min. 55, más probables si van perdiendo) por posición y cansancio; un jugador sustituido ya no puede volver a entrar.

Cambios: máximo 5 por partido en 3 ventanas (el descanso no cuenta; varios cambios en el mismo minuto son una ventana). Amistosos: 7 cambios sin límite de ventanas. Igual para la IA.

## Fase 23 — Comité de Disciplina
Roja directa: el comité decide 2 o más partidos según la acción (entrada violenta 2, juego peligroso 2, insultos 3, agresión 4-5). Doble amarilla: 1 partido. Acumulación de amarillas: 5 en liga y 2 en Copa/Europa (1 partido). Las sanciones de liga y de Copa/Europa son independientes y se cumplen en su competición. Se muestran en la pantalla de estadísticas y en el registro.

## Fase 24 — Ruedas de prensa
Tras cada partido oficial, en la pantalla de estadísticas hay un botón 🎤 Rueda de prensa: 3 preguntas según resultado, MVP, expulsados, peor jugador y líneas, con 3 respuestas predefinidas. Afectan a la moral de toda la plantilla, de una línea (portería, defensa, medio, ataque) o de jugadores concretos, y a veces a la directiva o la afición. Se muestra un resumen de efectos.

Cambios múltiples: el panel de cambios permite preparar varios cambios (➕ Otro cambio) y confirmarlos a la vez; cuentan como una sola ventana.

Buzón: muestra 4 mensajes (urgentes primero) y el resto en un desplegable. Corregido: los mensajes de incidentes del vestuario ahora muestran sus botones de acción (Charla, Multa, Apartar, Ignorar) junto a Archivar.

Negociaciones: los botones − y + cambian la cantidad con un paso según su magnitud: +1 hasta 10, +10 hasta 100, +100 hasta 1000... (0,1 por debajo de 1 en importes en M€). Los años de contrato siguen de 1 en 1.

Negociaciones: al tocar la cantidad (subrayada) se puede escribir el valor exacto (acepta coma decimal); se ajusta a los límites de cada campo.

Oficina: la tarjeta Directiva y la de Objetivos se unifican en una sola, con cuadrícula de dos columnas (clasificación destacada, fichaje, cantera, gasto, ingresos, expansión) y el último balance en mosaico.

## Fase 25 — Palmarés personal
Nueva pestaña 🏆 Palmarés con dos vistas: Temporada actual (clasificación, puntos, liga, Copa, Europa, goleador, asistente, portería, objetivos) e Histórico (trofeos, trayectoria total y lista de temporadas con puesto, registro, Copa, Europa, ascensos/descensos y premios).

La carrera dura ahora 15 temporadas (constante MAXSEA).

## Fase 26 — Segunda oportunidad tras la destitución
Si la directiva te destituye (y quedan temporadas), puede que otros clubes te contraten: la probabilidad sube con tus títulos y trofeos. Las ofertas son de clubes de categoría inferior o de menor prestigio (hasta 3). Eliges uno y continúas la carrera, o te retiras. Si nadie te llama, la carrera termina como antes.

## Fase 27 — Retirada de jugadores y homenaje
Los veteranos de tu plantilla pueden retirarse desde los 35 años (antes solo a partir de 38). Al anunciarlo recibes un mensaje en el Buzón con la decisión: **homenaje** (cuesta caja, sube moral, afición y confianza de la directiva; más si es una leyenda: 4+ temporadas, 40+ goles o nivel 80+) o **sin homenaje** (sin efecto, salvo en las leyendas, donde baja la moral del vestuario, la afición y la confianza).

## Fase 28 — Transferibles y cedibles (adiós a la venta directa)
Ya no se puede vender a un jugador cuando quieras. Marca a quien quieras mover como **Transferible** o **Cedible** (desde su ficha o la lista de Mercado) y espera ofertas de otros clubes en el Buzón durante las ventanas de mercado. Cuanto mejor y más joven, más interés; los veteranos o de bajo nivel pueden no recibir nada. Las ofertas por jugadores listados suelen quedar por debajo de su valor y se pueden negociar. Las ofertas espontáneas por estrellas (75+) siguen existiendo, pero son raras.

## Fase 29 — Pestaña de transferibles de otros clubes
El Mercado tiene ahora dos pestañas: **⚽ Mercado** y **📋 Transferibles**. La segunda lista a los jugadores que otros clubes quieren traspasar o ceder, con sus condiciones de contrato públicas (salario semanal, temporadas, cláusula, reventa). La MED sigue oculta ("?") hasta observarlos con un ojeador. Las listas se renuevan al empezar la temporada, al pulsar Renovar y cada 15 días con la ventana abierta.

## Fase 30 — Mercado reorganizado
El Mercado tiene tres pestañas: **📋 Transferibles** y **🔁 Cedibles** (jugadores de otros clubes con sus condiciones de contrato públicas y la MED oculta) y **🆓 Libres** (agentes libres y buscador por nombre). Desaparece el listado aleatorio de jugadores de otros clubes. Al final de cada pestaña ves tus propios listados con un botón "Quitar"; para añadir a alguien, usa su ficha en Plantilla.

## Fase 31 — Acciones directas en el Buzón
- **Lesiones:** el aviso del Médico/Fisioterapeuta trae botones: 🩺 Equipo médico (€0.1M, acorta la baja), 💆 Fisioterapeuta (€0.05M, acorta menos pero devuelve +8 de energía) o dejar que evolucione. Funciona con cualquiera de los dos profesionales contratados.
- **Informes del Analista de Vídeo:** botones para cambiar la estrategia (Posesión, Presión alta, Contraataque, Bloque bajo) sin salir del buzón; ⭐ marca la recomendada y ✅ la activa.

Los avisos antiguos del buzón (informes del Analista y lesiones guardados antes de la Fase 31) también muestran ahora los botones de acción.

## Fase 32 — Entrenamiento de canteranos
En 🌱 Cantera, el botón 🏋️ de cada juvenil abre su panel:
- **Polivalencia** (ver abajo): aprender otras posiciones sin perder la natural.
- **Plan de entrenamiento** (Técnica, Físico, Mental, Portería): €0.2M por temporada. Suma puntos cada semana (más rápido con Entrenador de Fútbol Base), hasta +8 por grupo, y +1 de MED al acabar la temporada. Los puntos se aplican a los atributos al subir al primer equipo.

## Fase 33 — Polivalencia y lateralidad (aplica a todos los jugadores)
Cada jugador tiene una posición natural fina (Central, Lateral, Pivote, Interior, Mediapunta, Extremo, Delantero centro, Portero) y un **lado** (izquierdo o derecho, según la pantalla de dirección del equipo: x<45 izquierda, x>55 derecha; el centro no tiene lado). Puede **sumar** otras posiciones y el lado contrario desde su ficha (o el panel 🏋️ de la cantera). No pierde nada: mantiene su natural.
- **Tiempo según el cambio**, en semanas de liga y nunca más de una temporada (38): lateral→extremo ≈ 8 semanas a los 25 años, lateral→delantero centro ≈ 28, central→delantero centro 38 (máximo), central→lateral ≈ 5, otro lado ≈ 7. Jóvenes (≤22) ×0,7; 27-30 años ×1,25; más de 30 ×1,5 (con tope de 38). Los lesionados avanzan a la mitad.
- **Rendimiento:** fuera de su posición (o lado sin aprender, −10%) el jugador rinde menos y, además, cada titular fuera de su rol resta un 0,8% al equipo en ataque, medio y defensa (máx. −12%). Al 100% de una posición rinde como en la natural. Dentro del mismo grupo, sin entrenarla, −7%.
- **Valor:** cada posición dominada (≥60%) y el ser ambidiestro encarecen al jugador (+10% por posición, máx. +50%), y con él su salario. Un 14% de los jugadores nacen con 1-2 posiciones ya dominadas y algo más de nivel; un 10% son ambidiestros.
- Los canteranos conservan lo aprendido al subir al primer equipo.

## Fase 34 — Posiciones, roles y gráfico de araña en la ficha
- La ficha de jugador (modal) muestra su **posición natural** con código (POR, CEN, LD/LI, CAD/CAI, MCD, MC, MCO, MD/MI, ED/EI, DC), su **rol** y las posiciones aprendidas con su %. 
- Roles por posición: POR (líbero, portero), CEN (marcador, abierto, muro defensivo, con toque), LD/LI (invertido, carrilero), CAD/CAI (carrilero, carrilero ofensivo), MCD (contención, entre centrales), MC (todocampista, organizador, enganche, con llegada), MCO (organizador, 10 clásico, rematador, anárquico), MD/MI (invertido, carrilero), ED/EI (extremo, extremo interior, anárquico), DC (killer de área, falso 9, anárquico, caída a las bandas). En tus jugadores puedes elegir el rol de cada posición (de momento es descriptivo).
- Los 15 atributos básicos se muestran en un **gráfico de red de araña** (verde ≥80, rojo <50).
- Nuevas posiciones finas: Carrilero (CAD/CAI) y Medio banda (MD/MI), que corresponden a los huecos "Carrilero Largo" y "Mediocentro Ala" de las formaciones.

## Fase 35 — Los roles afectan al rendimiento
- Cada rol tiene un **perfil** (cuánto aporta a ataque, medio y defensa) y **atributos clave**. El rol de cada jugador, por defecto, es el que mejor encaja con sus atributos; en tus jugadores puedes cambiarlo desde la ficha.
- **Aptitud** (número junto al rol) = media de sus atributos clave. Modifica el rendimiento del jugador entre −4% y +4%.
- **Perfil:** un rol ofensivo (killer de área, extremo, carrilero ofensivo, rematador…) aumenta el peso del jugador en el ataque del equipo y lo reduce en defensa; uno de construcción (falso 9, organizador, central con toque…) lo desplaza al medio; uno defensivo (muro, contención, marcador…) a la defensa. El efecto es de ±12% de la contribución del jugador por cada fase.
- La ficha muestra A/M/D con ▲/▼ según el perfil del rol.
- Supuestos: Mediapunta Enganche → "10 clásico", Mediocentro Ala → "Medio carrilero", Extremo Abierto → "Extremo", Extremo Interior → "Extremo interior" (para los huecos de las formaciones).

## Fase 36 — La formación no marca los roles
- Cada hueco del once tiene posición (la de la formación) y **rol elegido por el entrenador** (selector agrupado por posición: LD · lateral invertido, MCO · 10 clásico…). El mismo 4-3-3 puede jugarse con roles distintos.
- El rendimiento usa el rol del hueco: pesos de ataque/medio/defensa = base de la posición × multiplicadores del rol, y aptitud del jugador para ese rol. Si coincide con su rol preferido +1 %; si no, −1,5 %.
- Goleadores y asistentes se eligen según el rol del hueco (un killer remata más, un falso 9 asiste más).
- Partidas antiguas: los huecos sin rol usan el rol equivalente al táctico anterior.

## Fase 37 — Buzón sin ruido
- Un mensaje con acción (informe de vídeo, lesión, retirada, etc.) desaparece al pulsar cualquiera de sus botones. Solo se conservan los mensajes sin acción, que llevan "Archivar".
- Los informes del Analista de Vídeo caducan solos cuando ya no son del próximo rival.

## Fase 38 — Avisos de ascenso de nivel y plan individual automático
- Al acabar la temporada, el Entrenador de Fútbol Base (o el Segundo entrenador) avisa en el Buzón de los juveniles y de los jugadores del filial que suben de MED (los 8 que más, con ⭐ si el salto es ≥4).
- Nueva pestaña ⚙️ Plan individual: plan de entrenamiento por juvenil y posición a entrenar por juvenil o jugador del primer equipo (hasta 25 años). Se aplica solo al empezar cada temporada (€0.2M por plan) o con "Aplicar ahora" en pretemporada. Incluye "Sugerir" y "Borrar todo".

## Fase 39 — Informes de polivalencia y mejoras
- Cuando un jugador (o juvenil) completa el entrenamiento de una posición, el Segundo entrenador (o el de Fútbol Base) avisa: "X ya puede jugar de MCO · Mediocentro ofensivo. Su mejor rol ahí: 10 clásico", con los roles disponibles. Igual al dominar el otro lado (LI/LD).
- El aviso de fin de temporada de la cantera suma los atributos ganados con el plan.

## Fase 40 — Posiciones exactas en la lista de Dirección del equipo
- La columna "Dem" pasa a "Pos": los titulares muestran la posición del hueco en que juegan (CAI, MCD, MCO, ED…) y, si no coincide con la natural, "(nat. XX)". Los suplentes muestran su posición natural.
- Debajo, en pequeño, las posiciones ya aprendidas (≥60 %) y el otro lado si lo domina.

## Fase 41 — Dirección del equipo durante el partido
- Nuevo botón 📋 Equipo en el partido (pausa el juego): cambia de sistema (se reubican los jugadores que siguen en el campo; con un expulsado se elimina un hueco de su misma línea) y cambia la posición/rol de cualquier jugador. Es gratis y no gasta cambios ni ventanas.
- Para meter a un suplente se usa 🔁 Cambios y después se recoloca con 📋 Equipo (p. ej. sale un DEL, entra un MED y se coloca de MC).

## Fase 42 — Arenga en el descanso
- Al llegar el descanso (si no estás saltando el partido) se abre la arenga; también con el botón 🗣 Arenga. Escena del vestuario (imagen aportada por el usuario) con el mister avatar delante; la ropa de los jugadores se recolorea con el color del club.
- Los jugadores (capitán, el que peor/mejor va, un cansado…) dan su impresión y respondes a 2–3 preguntas. Cada respuesta cambia la moral y suma o resta "moral de segunda parte": entre −2,5 % y +3,5 % de rendimiento en la segunda parte, además de energía (±) según el caso.

## Fase 42b — Arregla la arenga
- La arenga se dibuja en su propio contenedor (#hmod) en vez de sustituir la pantalla del partido, así que al cerrarla el partido sigue y el botón de jugar funciona.
- La imagen del vestuario se precarga y se repinta al cargar, por lo que sale con el color del club desde la primera pregunta.

## Fase 43 — Segundo color y diseños de camiseta
- Cada club tiene segundo color y diseño: lisa, rayas verticales/finas, aros, franja diagonal (Rayo), cruz nórdica, tres bandas en hombros (Adidas), mangas, mitades, cuartos, banda central u horizontal. Los clubes reales llevan su diseño (Atlético, Barça, Betis, Athletic…; Real Madrid con tres bandas azules); el resto se asigna de forma estable según el nombre.
- Se ve en: los jugadores del campo en el partido, la cabecera del partido, la tarjeta Local/Visitante de 🏟️ Estadio y el escudo (usa el segundo color). La equipación visitante se usa si hay choque de colores.
- Al crear club propio se eligen segundo color y diseño. En el vestuario de la arenga, camisetas con el color principal y chándales/shorts con el segundo.

## Fase 44 — Intercambio por toques en Dirección del equipo
- Un toque en un jugador (campo o lista) lo selecciona; otro toque en otro jugador los intercambia al instante: titular ⇄ titular o titular ⇄ suplente. Tocar al mismo jugador deselecciona. Se eliminan el modo "Cambios" y el paso de confirmar.

## Fase 45 — Cartera de ojeadores
- Nueva pestaña **⭐ Cartera** en Mercado: jugadores por los que declaras interés (botón ⭐/★ en cada fila del mercado y en los informes). Se mantienen estables hasta fichar, que los fiche otro club o los quites.
- Los informes de ojeadores que no pasan a la cartera **caducan a los 45 días**.
- Al volver un ojeador llega un aviso al Buzón con los mejores informes.

## Fase 46 — Celebraciones con ilustraciones y objetivos pendientes
- Imágenes de celebración para campeón de Liga, Copa, Champions y Europa League, y viñetas de ascenso/descenso en el resumen de temporada.
- Los objetivos de la directiva no cumplidos (fichaje, nacionalidad, cantera) que siguen teniendo sentido pasan a la temporada siguiente marcados "↩ pendiente" (máx. 2 arrastres). Si además sale un objetivo de otra nacionalidad, se añade al anterior.

## Fase 47 — Escenas sin marcas y con colores del club
- Las ilustraciones de campeón (Liga, Copa, Champions, Europa League) y de ascenso/descenso se han limpiado de logos de marcas y escudos reales.
- Camisetas, pantalones y ribetes se recolorean en vivo con el primer y segundo color del club del jugador (máscaras `TROMSK`, función `sceneImg`), igual que el vestuario del descanso.

## Fase 48 — Ficha y ofertas de entrenador
- En la ficha, Transferible/Cedible ahora refresca el botón al instante y muestra aviso.
- Nueva pestaña **🧳 Entrenadores** en Mercado con las ofertas de otros clubes (también siguen en Club). El aviso del Buzón lleva allí.

## Fase 49 — Decisiones de negocio y afición
- 🎫 Abonos de temporada (junto al precio de las entradas, antes de la J1): cobro por adelantado, público asegurado, menos taquilla por entrada.
- 🏟️ Medidor de ambiente (0–100): resultados, ánimo, precio, abonos, zona de animación. Afecta a asistencia y ventaja de local (±1,5%).
- 📣 Peticiones de la peña (Buzón, cada ~6 jornadas): tifo, zona de animación, homenaje, entradas populares, entrenamiento abierto.
- 🤝 Patrocinios de camiseta, estadio y marca técnica con ingreso semanal y bonus por objetivos (clasificación, ambiente, ánimo). Naming del estadio: más dinero, menos ambiente.
- ✈️ Pretemporada: gira (Asia o EE. UU.) en lugar de los 3 amistosos.

## Fase 50 — Giras jugables
- La gira (Asia o EE. UU.) ahora se juega: 3 partidos contra equipos del destino, con plantillas inventadas (9 por destino, 3 por nivel: Fácil/Medio/Difícil) y nombres reales de clubes.
- Cada partido paga un tercio del ingreso de la gira; más nivel = más dinero y rival más fuerte. El club rival existe solo durante el partido.

## Fase 51
Corrección: la pestaña Oficina mostraba el mercado de entrenadores (dos funciones se llamaban `offView`). La vista de entrenadores pasa a `cofView`; la Oficina vuelve a mostrar los objetivos de la directiva.

## Fase 52
Plan individual automático: ✨ Sugerir ahora también propone una posición a aprender (la más cercana a la natural) para primer equipo hasta 25 años y cantera; antes solo sugería planes de cantera, así que Aplicar no tenía posiciones que poner. Los avisos de "nada que aplicar" explican el motivo.

## Fase 53
Pierna menos hábil de 1 a 5 estrellas (5 = ambidiestro). Cada jugador tiene un nivel (reparto inicial: mayoría 2–3★). En un lado que no es el suyo, un lateral/carrilero/medio banda/extremo rinde un 2,5% menos por cada estrella que le falta (1★ −10%, 5★ sin pérdida). Se entrena con el botón "Pierna débil" de Posiciones y roles (unas 30 semanas de 1★ a 5★ para un jugador de 23–26 años; menos en la cantera y con Fútbol Base). El Plan individual automático admite "Pierna débil" y ✨ Sugerir la propone a los laterales y extremos de 3★ o menos. Los jugadores de 4★ o más muestran la etiqueta del otro lado y suben su valor de mercado.

## Fase 54
La pierna débil (1–5★) influye en el juego para todos los jugadores y posiciones.
- Ejecución técnica: cada estrella sobre 3 suma/resta un 1% al rendimiento del jugador (×1,2 delanteros, ×1 medios, ×0,8 defensas, ×0,3 porteros).
- Rapidez de acción: cada estrella sobre 3 sube un 0,6% la aportación del jugador al ataque y al medio y un 0,3% a la defensa.
- Lado contrario: en un hueco por la banda izquierda o derecha, un jugador de ese lado pierde un 2,5% por estrella que le falta si es lateral, carrilero, medio banda o extremo, y un 1% por estrella en el resto de posiciones. 5★ no pierde nada. Delanteros centro y porteros en el eje no se ven afectados por el lado.
- El desajuste de lado ya no cuenta como "fuera de posición" para la cohesión del equipo; solo resta rendimiento al jugador.
- Las etiquetas de posición muestran 🦶n★.

## Fase 55
📣 Banda: instrucciones rápidas desde la banda durante el partido (botón "Banda" junto a Táctica, Equipo y Arenga). No pausan el partido, duran 8 minutos y hay 4 de espera para repetir la misma. Se puede tener una de zona y una de estilo a la vez; se anulan con "Cancelar instrucciones".
- Dónde atacar (izquierda, centro, derecha): el 70% de las ocasiones salen por esa zona y los jugadores de ese lado cobran peso en el remate y en la asistencia. Cada botón muestra tu ataque por esa zona frente a la defensa rival; si tu ataque es mejor, la probabilidad de gol sube (hasta +10%) y si es peor, baja.
- Ultra ofensivo: +ataque, −defensa, más ocasiones para los dos. Ultra defensivo: +defensa, −ataque, menos ocasiones. Balones al 10: el mediapunta (o mediocentro) recibe más remates y asistencias y su nivel suma al ataque. Balón largo al 9: más ocasiones y remates de delanteros, menos control del medio. Cerrar el partido: menos ocasiones para los dos. Presionar arriba: más recuperación y desgaste físico.
- El partido muestra las instrucciones activas bajo el minuto y deja un aviso en el relato.

## Fase 56
- Las cantidades escritas en las negociaciones usan un cuadro propio (en vez del `prompt` del navegador) con teclado numérico. Al aceptar, cancelar o pulsar Intro se cierra y el teclado desaparece. Además, cualquier botón de la app y la tecla Intro quitan el foco de los campos de texto.
- Pasos de los botones − y + en importes en millones: +0,1 por debajo de 1, +0,5 hasta 10, +5 hasta 100, +50 hasta 1000. Salarios, primas y porcentajes siguen con sus pasos de siempre.

## Fase 57
Escena al cerrar un traspaso o cesión (imagen aportada por el usuario). Al terminar con éxito una negociación de fichaje, pago de cláusula o cesión de entrada se muestra "¡Nueva incorporación!"; al vender o ceder a un jugador, "Salida del club".
- Colores del club: en la incorporación, camiseta y fondo con los colores de tu club; en la salida, la camiseta con los del club de destino.
- Avatar del jugador: piel y pelo de la escena se adaptan al avatar que usa ese jugador en el juego (según su nacionalidad), con la misma técnica de máscaras que las celebraciones.
- Texto bajo la imagen con las condiciones del acuerdo. Renovaciones y primeros contratos de cantera no cambian.

## Fase 58
Pantalla de estadísticas del partido (pestaña Resumen): nombre del estadio, asistentes y porcentaje sobre el aforo. El aforo sale del prestigio del club (y, en el tuyo, de gradas, aparcamientos y accesos PMR); la asistencia de tu estadio usa la demanda ya existente y la de los rivales se estima.

## Fase 59
Buzón: tarjeta de prestigio del club en estrellas (0,5–5, con medias estrellas) sobre la tarjeta de próximo partido.

## Fase 60
Tarjeta de prestigio del buzón compactada y con segunda escala: prestigio del mánager (temporadas, palmarés de liga/copa/Europa/Champions/mundial y confianza de la directiva), de 0,5 a 5 estrellas.

## Fase 61
Prestigio del mánager más realista: curva con rendimientos decrecientes (5 estrellas solo tras una carrera larga), títulos ponderados por división y Champions/Europa muy por encima de liga/copa; el Entrenador del Mes ya no cuenta.

## Fase 62 (parte 1): Inglaterra
- Premier League (20 clubes) y EFL Championship (24) con plantillas reales 2026-27 (nombres, posiciones y nacionalidades de Wikipedia; medias y edades estimadas, ~1.070 jugadores).
- Ambas ligas se juegan en segundo plano cada jornada, con ascensos y descensos (3 bajan, 2 suben + play-off) y aparecen en la pestaña Liga.
- Los clubes ingleses participan en Champions/Europa League según su fuerza y pueden aparecer en el mercado y en ofertas. Los 12 clubes ingleses genéricos de antes quedan inactivos.
- Partidas antiguas: se migran solas al cargar.
- Pendiente (parte 2): elegir un club inglés al empezar y jugar la carrera con FA Cup y objetivos propios.

## Fase 63 · Supercopas
- Al acabar la temporada se fijan dos supercopas a partido único: **nacional** (campeón de liga vs campeón de copa; si es el mismo club, juega el subcampeón de liga) y **Supercopa de Europa** (campeón de Champions vs campeón de Europa League).
- Si tu club participa, el partido aparece en la pretemporada (nacional el día −3, europea el −1) con premio, ambiente, ilusión y prestigio de míster. Si no lo juegas o lo descartas, se simula al empezar la liga; el resto se simula siempre.
- El historial sale en Palmarés (🏅 Supercopas).

## Fase 64 · Carrera en Inglaterra (Fase 62 parte 2)
- La pantalla de inicio tiene selector de país: 🇪🇸 España / 🏴 Inglaterra. En Inglaterra eliges club de **Premier League** o **EFL Championship** (plantillas oficiales 2026-27).
- Misma jugabilidad que en España: objetivos, directiva, economía y premios por división, obras, fichajes, cantera, pretemporada, abonos/ambiente/patrocinios, premios individuales y ofertas de otros clubes (solo del mismo país).
- **FA Cup** de 64 equipos (20 Premier + 24 Championship + 20 mejores de League One).
- **League One** jugable (24 clubes con plantillas inventadas): suben 2 directos + play-off; baja del Championship el trío inferior. Los 3 últimos de League One suponen el fin de carrera (no hay categoría inferior modelada).
- Premier: bajan 3; Championship: suben 2 directos + play-off (3º–6º). Calendario de 46 jornadas en Championship/League One.
- Europa: Champions (4 primeros de Premier) y Europa League (5º-6º), con clubes españoles de Primera en el pool extranjero.
- Supercopas: **Community Shield** (campeón de liga vs FA Cup) y Supercopa de Europa.
- Los saves antiguos siguen siendo de España.

## Fase 65 — Francia y ofertas entre países
- Ligue 1 (18), Ligue 2 (18) con plantillas reales 2026-27 (ovr/edad estimados), National (24, solo carreras francesas) y amateurs para la Coupe de France (64 equipos).
- Ascensos/descensos y play-off igual que en Inglaterra (descender de National = fin de carrera). Trophée des Champions.
- Selector de país 🇪🇸/🏴/🇫🇷 al empezar.
- Ofertas de entrenador y fichajes de jugadores entre todos los países por nivel de categoría; al cambiar de país se reconstruyen calendario, copas y Europa.

## Fase 66 — Alemania y nombres por nacionalidad
- Bundesliga (18), 2. Bundesliga (18), 3. Liga (18, solo carreras alemanas) y amateurs para la DFB-Pokal (64 equipos). Plantillas reales 2026-27 (ovr/edad estimados). Selector 🇩🇪.
- Mismo sistema de ascensos, play-off y descenso; Supercup; competiciones europeas con los líderes de cada país.
- Nombres y apellidos típicos de cada país de nacimiento (cantera, jugadores generados, ojeadores y personal). La cantera es 78 % del país del club.

## Fase 67 — Italia y equilibrio de ligas
- Serie A y Serie B con plantillas reales (20+20), Serie C (20 clubes) y aficionados; Coppa Italia y Supercoppa Italiana.
- Mismo funcionamiento que España: ascensos/descensos, play-off, copa de 64, Champions/Europa, supercopas y ofertas entre países.
- Equilibrio: Ligue 1/2 (+2/+3) y Serie A/B (+2/+3) ajustadas para que la fuerza media quede entre Bundesliga y Premier.
- Valores de nivel y edad de los jugadores son estimaciones.

## Fase 68 — Eurocopa y Mundial
- Eurocopa en 2028, 2032, 2036, 2040 (16 selecciones) y Mundial en 2030, 2034, 2038 (32 selecciones); se juegan en verano, tras la temporada.
- 32 selecciones con plantillas formadas por los jugadores reales del juego según su nacionalidad (huecos cubiertos con jugadores generados).
- Antes de los torneos las federaciones ofrecen el banquillo. Contrato sin fecha de fin, compatible con tu club: termina por destitución o dimisión.
- Pestaña 🌍 Selección: convocatoria (23–26, se cierra al acabar la liga), amistosos en los parones, confianza de la federación e historial de torneos.
- Torneo interactivo: grupos y eliminatorias, con táctica cauta/equilibrada/ataque total antes de cada ronda.
- Amistosos de selección: en cada parón aparece un amistoso pendiente; hay que confirmar la convocatoria y se juega con el motor de partido normal (⚽ JUGAR), con tus tácticas y cambios. También se puede simular.
- Modo Selección con mundo propio dentro de 🌍: **Convocatoria**, **Dirección** (sistema, plan, mentalidad y presión independientes del club; se usan en amistosos y como planteamiento por defecto del torneo), **Estadísticas** (PJ y goles por jugador con la selección) y **Calendario** (próximos torneos, amistosos y torneos jugados). Sin entrenos de selección; en años de torneo hay una concentración automática o con foco (físico, táctico, cohesión) que no cambia la valoración de los jugadores.
- Selección: eventos inesperados con decisión (convocado que se niega a ir: insistir, respetar o vetar; presión mediática por convocar a una estrella: convocar, mantener o explicar). Tras cada torneo los internacionales de tu club piden vacaciones (2 semanas, 1 semana o denegar); si no decides, se aplica el descanso corto a la 4ª jornada.
- Selección: al ganar un Mundial o una Eurocopa con tu selección sale la ilustración de celebración (una por torneo), repintada con los colores de la selección campeona.
- Todos los campos de texto (nombre y siglas del club, nombre de sistema, búsqueda de jugadores, valoración mínima) usan el cuadro propio de la app en lugar del teclado del sistema, igual que las cantidades.
- Cuerpo técnico con retratos: miniaturas circulares en el buzón (mensajes de 2º entrenador, preparador físico, médico…), en la ficha de cada puesto, en los consejos (en forma de bocadillo) y en los mensajes del cuerpo técnico.
- Capitanes: se eligen 3-4 de la plantilla (pestaña Plantilla). Lleva el brazalete el primero que esté en el once; si ninguno juega, se elige uno al azar entre los titulares. Pesan en la moral del vestuario y en el ánimo de la afición (edad, nivel y ánimo de los capitanes). El aviso de "Capitán / vestuario" sale con la cara del capitán.
- Retratos de las figuras del club en el buzón: secretario técnico, directiva, director comercial, director financiero, agente y peña del club.
- Fase 70 (sw v109): cantera — los jugadores de cantera no tenían atributos, así que todos sus roles marcaban 70 fijo y nunca subían. Ahora tienen atributos propios (`ad0`) que crecen con la edad y con el plan de entrenamiento, y se conservan al subir al primer equipo.
- Fase 71 (sw v110): sistema de guardado nuevo — IndexedDB con compresión gzip (la partida ocupaba ~3,5 MB y localStorage fallaba en silencio al llegar al límite), 3 ranuras de partida (continuar / borrar / elegir dónde empezar), guardado al salir de la app o cambiar de pestaña, aviso si un guardado falla, y migración automática de la partida antigua a la ranura 1.
- Fase 72 (sw v111): ojeo — lista de ojeo de hasta 10 jugadores por ojeador (🔭 añade/quita; panel con ojeador, tiempo y coste; tarda más cuantos más jugadores y menos con ojeadores de más nivel) y buscador manual en Mercado → Libres: por jugador o equipo (ver plantilla), país, posición, MED aproximada y edad.
- Fase 73 (sw v112): nueva sección 📁 Cartera (menú, junto a Ojeo) — la lista de ojeo y los ojeadores en misión salen de Mercado (queda un aviso con botón); los jugadores que mandas a ojear caen en la Cartera y, al terminar el informe, muestran todos sus datos (TEC/TAC/FÍS/MEN, mejores y peor atributo, contrato y cláusula).
- Fase 74 (sw v113): el buscador manual sale de Mercado → Libres y tiene su propia sección 🔎 Buscador (menú y botón en las pestañas de Mercado).
- Fase 75 (sw v114): convocatorias realistas (MED mínima según nivel del país, categoría de la liga y edad; las selecciones punteras ya no llaman a jugadores de 2ª ni veteranos con poca media; máx. 26 por país), selecciones inferiores Sub-16/18/21 para canteranos que despuntan, acuerdos de fichaje/venta/cesión con el mercado cerrado que se materializan al abrir (📁 Cartera → Acuerdos pendientes), y pie dominante visible (🦶 a la izquierda para zurdos, a la derecha para diestros).
- sw v115: al cargar una partida guardada con la versión anterior se anulan las convocatorias del parón actual que no cumplen los nuevos criterios (MED mínima por país/liga/edad).
- sw v116: con la plantilla llena y el mercado cerrado ya se pueden iniciar negociaciones (botones Fichar/Cláusula/Cesión activos); el hueco se exige al abrir el mercado.
- v117: pantallas de fichaje/salida también para acuerdos diferidos, cláusulas pagadas por la IA y cesiones recuperadas; peticiones inesperadas de jugadores (minutos, sustituir a un compañero, titularidad por lesión/sanción) con respuestas del míster y valoración del jugador tras el partido.
- v118: arreglo de estadísticas/tiros a cero (colisión de S.pf), mensaje de petición duplicado, y posiciones libres al cambiar de rol en partido (respeta lado izq/der y evita solapes).
- v119: la rueda de prensa de eliminatorias empatadas sale después de la tanda de penaltis (antes solo "Ir a los penaltis"), con preguntas sobre la tanda.
- v120: las sanciones graves (agresión, insultos…) son motivo de peso para apartar a un jugador (más si es reincidente) y el vestuario lo respalda; Premio Fair Play al equipo con menos tarjetas de la liga (prima sustancial).
- v121: cuadro del torneo de Copa dibujado (rondas, cruces, resultados, división de cada equipo); por defecto las últimas 3 rondas, botón para ver el cuadro completo. Se rellena con las copas nuevas.
- v122: nueva pestaña 🩺 Bajas (lesiones, salud mental, sancionados, apartados, selección, cedidos) con tratamiento desde ahí; el tratamiento mental usa su propio marcador y avisa si falta Psicólogo.
- v123: reglamento de filiales — dos equipos del mismo club no pueden estar en la misma categoría (primer equipo > B > C); se corrige al cerrar cada temporada y avisa en las noticias.
- v124: los acuerdos de traspaso cerrados con el mercado cerrado se ejecutan siempre que el mercado esté abierto (también tras empezar una temporada nueva), no solo en el instante en que se abre.
- v125: acuerdos de traspaso pendientes de una temporada anterior se ejecutan aunque el mercado esté cerrado (compensa el fallo del inicio de temporada).
- v126: valor añadido por el debut de un canterano o fichaje (según su nota: directiva, vestuario, afición y merchandising); lesión en pleno partido pausa el juego: leve = decides si sigue (riesgo de agravarse), grave = eliges el cambio o seguir con 10.
- Fase 86: ofertas de otros clubes también cada día en ventana de fichajes (≈3-4 por ventana, más por transferibles); motivación extra (+3%) y aviso en el minuto 1 si un jugador se enfrenta a su ex club.
- Fase 87: nota del traspaso de A a F (10 = ganga, 0 = pagar de más) al fichar, vender, pagar cláusula y ofertas; sale en el cierre del acuerdo, pantallas de llegada/salida y registro.
- Fase 88: más lesiones: en partido (x2,8, con un 12% de graves de 6-12 jornadas) y tras el partido (x1,75); ≈0,5 por partido.
- Fase 89: ofertas por jugadores de los filiales (compra); solo se traspasan si las aceptas o negocias tú; la IA nunca los mueve sola.
- Fase 90: ofertas por jugadores del filial también de cesión; llevan bonos (debut con el primer equipo, convocatoria con la absoluta, 20 partidos) que cobras si se cumplen en 2 temporadas; cesión del filial con vuelta u opción de compra al acabar la temporada.
- Fase 91: Plantilla y Táctica muestran las posiciones adquiridas con su %; en Táctica cada titular indica a qué % rinde en su puesto y por qué (posición entrenada, línea, pierna débil); borde naranja = pequeña penalización, rosa = menos del 93%.
- Fase 92: arreglo — al subir un canterano negociando su contrato se perdían posiciones entrenadas, roles, pierna débil y atributos del entrenamiento; ahora se conservan.
- Fase 93: filial con nº de jugadores y disponibles (lesionados, sancionados, selección), mínimo de 16 por plantilla y 11 disponibles para jugar; incomparecencia (0-3, −1 punto y multa) en filial y primer equipo; el filial cede jugadores al primer equipo si faltan 11; objetivos por filial (liga, dar jugadores al primer equipo, sin incomparecencias) con premio; la media sube o baja durante la temporada según minutos, goles/asistencias y resultados (tope ±4, el cierre de temporada lo descuenta).
- Fase 94: guardado más seguro (copia de seguridad automática, recuperación de ranuras perdidas de la lista, exportar ⬇ e importar 📂 partida, aviso si el navegador no protege los datos) y nueva pantalla de inicio: Elegir equipo / Ver ofertas (clubes modestos con objetivos distintos y opción de entrenar un filial y ascender al primer equipo).
- Fase 95: carrera en el filial más realista: mantiene las normas de filial (plantilla mínima, incomparecencias, salida por edad) y la gestión la lleva el primer equipo (fichajes, personal, obras y finanzas bloqueados; el primer equipo reclama a tus mejores jóvenes y te manda otros).
- Fase 96: el primer equipo ya no manda jugadores al filial; el reto del entrenador del filial es reponer huecos con cantera y mantener la plantilla competitiva.
- Fase 97: normas oficiales de inscripción en clubes profesionales: máx. 25 licencias de primer equipo, canteranos (≤23) con licencia de filial sin contrato profesional, máx. 4 sobre el campo, 5 partidos con el primer equipo obligan a contrato profesional, jugadores no inscritos no juegan (se cierra al acabar el mercado).
- Fase 98: el entrenador de filial tiene sus propios objetivos de la directiva (clasificación, promociones al primer equipo, juveniles, plantilla) visibles en Buzón, Club y Filial.
- Fase 99: el entrenador de filial vuelve a tener acceso al Plan individual (es trabajo del entrenador).
- Fase 100: el buzón del entrenador de filial ya no muestra avisos de gestión del primer equipo (abonos, patrocinador de TV, caja, mercado, plantilla llena).
- Fase 101: el entrenador de filial tiene cuerpo técnico propio, con costes adaptados a su categoría.
- Fase 102: costes del cuerpo técnico del filial proporcionados a su presupuesto (fichajes ~15 %, sueldos ~50 %); también se corrigen las partidas en curso.
- Fase 103: derbis y rivalidades históricas (España, Inglaterra, Francia, Alemania, Italia; heredadas por filiales): más taquilla, más tarjetas, presión y canteranos que sienten los colores, y el resultado pesa el doble en la directiva, la afición y el vestuario.
- Fase 104: el coste de los tratamientos médicos se ajusta a la categoría (RFEF ~30 %, regionales ~15 %, filiales la mitad).
- Fase 105: el filial no pide préstamos al banco; solicita inyecciones a la directiva del primer equipo (cantidad fija según resultados vs objetivo y confianza, cada 8 jornadas).
- Fase 105b: bloqueado el préstamo bancario para filiales.
- Fase 106: ingresos del filial realistas — taquilla simbólica (×.35) y cantina/cafetería (más en partidos en casa).
- Fase 106b: corregido error que devolvía al buzón al abrir Club como filial.
- Fase 107: el XI automático asigna de forma óptima teniendo en cuenta posición fina, banda, rol natural y aptitud del rol (no solo la media); los suplentes automáticos también.
- Fase 108: el primer equipo gestiona las altas del filial (canteranos y fichajes para el filial, cada semana con aviso en el buzón); costes de ojeadores (contratar, ojeo por jugador, viajes) proporcionales a la categoría.
- Fase 109: las ofertas de otros clubes (entrenador) ya aparecen en Club/Ofertas del entrenador de filial.
- Fase 110: el filial no necesita cumplir los requisitos de estadio para ascender (usa las instalaciones del club matriz).
- Fase 111: los planes individuales (cantera, pierna débil, posiciones) suman todas las semanas del calendario, también en pretemporada y semanas sin partido de liga (una vez por semana).
- Fase 112: el potencial de los jóvenes (≤23) puede subir ligeramente (máx. +2 por temporada, de forma gradual) si debutan pronto, son polivalentes, ambidiestros o tienen buena nota media (mínimo 6 partidos con ≥20').
- Fase 113: al pasar del filial al primer equipo (o al revés) la cantera (juveniles y su nivel) se conserva; en un club ajeno se reinicia.
- Fase 114: botón «Juveniles recuperables» en Cantera (recupera juveniles que aparecen en los avisos de evolución y ya no están); corregido «plan undefined» en el aviso de cantera; el ojeo de juveniles (2,4M) se escala por categoría.
- Fase 115: los internacionales viajan durante el parón de selecciones (la liga ya se para esas semanas) y vuelven disponibles para el siguiente partido; antes se perdían además la primera jornada tras el parón.
- Fase 116: refuerzo en la tanda de penaltis — solo lanzan los que terminan el partido en el campo (nunca expulsados por doble amarilla o roja).
- Fase 117: el objetivo 'fichar un jugador de [país]' ya no pide nacionalidades casi inexistentes y siempre deja al menos 3 jugadores de ese país en el mercado (libres), de calidad alta, media y baja.
- Fase 118: subir un jugador del filial al primer equipo cuenta para el objetivo 'subir canterano(s)'.
- Fase 119: botón '🌱 XI Promesas' (con límite de edad ≤19/≤21/≤23) que alinea a los mejores jugadores jóvenes; si faltan en una posición, completa con los más jóvenes disponibles.
- Fase 121: sonido — música épica deportiva de fondo (sintetizada, bucle de 8 compases, empieza al primer toque) y ovación de estadio con fanfarria al ganar un título; botón 🔊/🔇 en la barra superior (se recuerda).
