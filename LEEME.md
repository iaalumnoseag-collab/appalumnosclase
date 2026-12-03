# Buzón de Cupones

App de clase en píxel art. Es un único archivo, `index.html`, sin instalación.

## Qué hace

- **Alumnos:** entran con su nombre. Ven un calendario con asistencia y tareas del día, su habitación animada con su avatar, un **cuadro en la pared con su propia imagen**, inventario de cupones, buzón con el estado de sus peticiones, tablón de la clase, fondo de ventana y música.
- **Avatar:** se personaliza entero: peinado (9), color de pelo (10), color de camiseta (10), dibujo de camiseta (8), piel, gafas y pantalón. También hay 12 looks rápidos y un botón ALEATORIO.
- **Taza:** al tocar la taza del escritorio, el avatar va a por ella, bebe (con sonido y corazones) y la vuelve a dejar.
- **Música:** 3 melodías chiptune o **un MP3 propio** que suena en bucle. El botón **REMIX** cambia entre 9 remezclas en directo (Nightcore, Slowed + reverb, Lo-fi, 8 bits, Eco espacial, Radio vieja, Turbo, Bajo el agua…). Con Firebase configurado, el MP3 (máximo 8 MB) se guarda en la base de datos y suena en cualquier dispositivo donde entre el alumno; cada dispositivo lo descarga una vez y lo guarda en caché.

## Qué se guarda de cada alumno

Todo queda asociado a su nombre en la base de datos de Firebase, así que al entrar desde cualquier dispositivo lo encuentra igual: avatar personalizado, fondo, música elegida, remezcla, imagen del cuadro, su MP3, cupones, asistencia y peticiones.

**Importante:** GitHub solo aloja la app, no puede guardar datos. Sin la URL de Firebase pegada en `index.html`, cada dispositivo guarda lo suyo por separado.
- **Estilo:** píxel art nocturno (cielo azul, violeta y rosa con tramado, montañas y pinos nevados). El fondo de toda la app está animado: el cielo cambia de color cada pocos segundos y en bucle (rosa, verde, azul, rojo, amarillo, aurora, violeta, atardecer, hielo), los colores ondulan, el puntero ilumina el cielo y los árboles, las estrellas se apartan a su paso y al hacer clic o tocar salen ondas y chispas. Si el dispositivo tiene activado «reducir movimiento», el fondo queda quieto.
- **Profesor (tú):** entras con un código. Pasas lista; al pulsar PRESENTE el alumno recibe 1 cupón (máximo 2 guardados) y suena «El alumno … ha recibido un cupón». También gestionas peticiones (estados, entrega con enlace), alumnos y tareas del día.
- **Cuadro:** el alumno toca el cuadro (o el botón MI CUADRO) y elige una imagen del ordenador o de la galería del móvil. La app la recorta a 4:3 y la reduce (máximo 480×360, JPEG) sin filtros, así se ve nítida y ocupa poco. Las imágenes se guardan aparte de los demás datos (`bc/photos`) y solo se descargan cuando hacen falta. En la pestaña CLASE ves la miniatura de cada alumno y puedes pulsar QUITAR CUADRO.
- **Cupón:** 1 cupón = 1 petición. Estados: Enviado, Recibido, En proceso, Rehaciéndose, Entregado.
- **Juego SALTA Y ASPIRA (botón ★ JUGAR):** plataformas multijugador al estilo «aspirar y flotar» con el avatar de cada alumno. El escenario es el propio fondo de la app: se camina por el suelo nevado y las crestas de las montañas, se sube a las ramas de los pinos y se flota por el cielo. Las estrellas grandes del cielo se aspiran (cada una vale 1 punto y reaparece a los 15 s); con la boca llena se puede escupir la estrella a un rival (le quitas una) o tragarla. También puedes aspirar a otro jugador si se acerca demasiado. Hay 6 salas de hasta 6 jugadores; quien va en cabeza lleva una corona.
  - Controles: ← → (o A D) andar · ↑ / ESPACIO / Z saltar y, en el aire, pulsar varias veces para flotar · X o J (mantener) aspirar; con la boca llena, X escupe · ↓ / S bajar de una plataforma o tragar · ESC salir. Funciona con mando, y en móvil/tableta aparecen botones en pantalla (mejor en horizontal).
  - Se sincroniza en tiempo real con la misma base de datos de Firebase (`bc/game/sala1` … `sala6`), unas 9 actualizaciones por segundo por jugador. Sin Firebase solo funciona entre pestañas del mismo navegador (útil para probar).
  - Todos ven el mismo escenario: en modo juego el fondo se dibuja siempre a 384×216 píxeles y se escala a la pantalla.

## Modo AGENCIA (Fase 2)

En la pantalla de entrada hay dos pestañas: **ALUMNOS** (la app de siempre) y **AGENCIA**. Quien entra por AGENCIA ve una planta de oficinas en píxel art con toda la clase en directo. Desde la habitación también se llega con el botón AGENCIA, y desde la agencia se vuelve con MI HABITACIÓN.

- **Zonas:** central, diseño, marketing, producción e IA. Cada alumno se sienta en la zona de la fase en la que está su grupo. Cuando el grupo marca una fase como TERMINADA, sus miembros se levantan y caminan hasta la zona siguiente.
- **Las 12 fases** (las de la presentación) y su zona:
  1. Investigación de mercado → Marketing
  2. Briefing → Central
  3. Conceptualización → Central
  4. Identidad visual → Diseño
  5. Diseño UX/UI → Diseño
  6. Preproducción → Producción
  7. Producción con IA → IA
  8. Prototipado funcional → Producción
  9. Testing y optimización → IA
  10. Marketing y publicidad → Marketing
  11. Modelo de negocio → Marketing
  12. Presentación empresarial → Central

  Los alumnos sin grupo y los grupos que han terminado se sientan en la zona central.
- **Conectado / desconectado:** se ve conectado quien tiene la app abierta en ese momento (aparece a color, con la pantalla encendida y trabajando). Los demás salen como una figura gris dormida. La app envía un aviso cada 25 segundos y, si pasan 75 segundos sin aviso, el alumno pasa a desconectado.
- **Grupos:** los crea el profesor en PANEL → pestaña AGENCIA (nombre, proyecto y miembros). Desde ahí también se añaden o quitan miembros, se renombra, se cambia el color o se borra un grupo.
- **Carpeta de Drive:** cada grupo pega en MI GRUPO el enlace de su carpeta de Google Drive y, para cada uno de los 8 entregables, el enlace a su archivo. Recomendación: una subcarpeta por entregable (01 Briefing … 08 Presentación comercial) y compartirla como «Cualquier persona con el enlace: lector», para que los demás grupos puedan abrirla.
- **Estadísticas:** progreso (fases terminadas), entregables enlazados (de 8), miembros conectados, acciones de los últimos 7 días, última actividad y tiempo en la fase actual. Salen de lo que el grupo marca en la app, no de leer Drive (leer Drive exigiría que cada alumno iniciara sesión con Google). Cada grupo tiene un registro de sus últimos 40 cambios.
- **Roles:** cada miembro del grupo tiene un rol de una sección: Diseño, Marketing, Producción o IA. Lo eligen los propios miembros en MI GRUPO (o el profesor en su panel). El rol se ve en las fichas y, en la oficina, como un cuadradito de color en la etiqueta del nombre. Si una sección se queda sin responsable, la app lo avisa.
- **Tablón de tareas (tipo Trello):** cada grupo tiene tres columnas: POR HACER, EN PROCESO y ACABADAS. Cada tarea indica quién la hace (con su rol). Las tarjetas se arrastran entre columnas o se mueven con ◀ ▶ (en el móvil), y se puede cambiar el responsable o borrarlas. Solo editan los miembros del grupo y el profesor; los demás grupos lo ven en modo lectura. Máximo 60 tareas por grupo. Se guarda en `bc/agency/groups/<id>/tasks` y los roles en `.../roles`.
- **Jornada y descansos:** la jornada va de 16:00 a 21:00, en tramos de 15 minutos. Cada grupo reparte en MI GRUPO su **hora y media de descanso** tocando los tramos, y la app no deja pasar de 90 minutos. Quedan así 3 h 30 min de trabajo. Se planifica por días (◀ ▶ para cambiar de día) y el botón COPIAR EL ÚLTIMO DÍA PLANIFICADO repite el plan anterior. Cada ficha dice si el grupo está TRABAJANDO o EN DESCANSO (y hasta qué hora). Debajo, «Jornada de hoy» muestra los descansos de todos los grupos a la vez. **Mientras un grupo está en descanso, sus miembros se van a la zona central de la oficina.** Se guarda en `bc/agency/groups/<id>/breaks/<fecha>` y se borran los días de hace más de 30 días al copiar.
- **Explorar:** cualquier alumno puede tocar a un compañero o una zona de la oficina, o abrir VER DETALLES en otro grupo, para ver sus fases, sus entregables y su carpeta.
- **Datos:** todo se guarda en `bc/agency` (`groups` y `presence`) en la misma base de datos de Firebase, con las mismas reglas abiertas de siempre. Por eso los enlaces de Drive los puede ver cualquiera que tenga la URL de la base de datos: que no haya datos personales en las carpetas.
- **Capacidad:** la oficina tiene 43 sitios (6 mesas por zona, 8 en la central y sitios de pie). Si una zona se llena (por ejemplo, toda la clase en la misma fase), quien no cabe se sienta en la zona central o en la primera zona libre.

## Turnos de Meshy AI

En la esquina inferior derecha de la app (en la habitación, en la agencia y en el panel del profesor) hay un aviso pequeño que dice si **Meshy AI** está libre o quién lo está usando, con una cuenta atrás. No aparece durante el juego. Al tocarlo se despliega:

- **Quién lo usa:** nombre, avatar, cuántos minutos ha pedido, de qué hora a qué hora y el tiempo que le queda. Si se pasa, el reloj se pone en rojo y cuenta los minutos de más.
- **Cola:** al apuntarse, cada alumno elige cuánto tiempo lo va a usar (5, 10, 15, 20, 30, 45 o 60 min). La cola va por orden de llegada y muestra a qué hora le tocará, más o menos, a cada uno.
- **Te toca:** cuando Meshy queda libre (o se acaba el tiempo del que lo usa), al primero de la cola se le ilumina el aviso en dorado y le sale un mensaje. Pulsa EMPEZAR AHORA. Si el primero no está conectado, puede empezar el siguiente que sí lo esté.
- **Terminar:** quien lo usa pulsa HE TERMINADO para dejarlo libre. El profesor puede liberarlo y quitar a alguien de la cola.
- Si está libre y no hay cola, cualquiera puede pulsar USARLO AHORA. Hay un enlace para abrir Meshy AI.
- Se guarda en `bc/agency/meshy` (`cur` y `queue`).

## Probarla ahora

Abre `index.html` en el navegador. **Mientras no pegues la URL de Firebase (ver abajo), los datos se guardan solo en el navegador de cada dispositivo**: lo que marque el profesor en su ordenador no lo verán los alumnos en los suyos.

1. Pulsa «Soy el profesor» y crea tu código.
2. Pestaña CLASE: pega los nombres de tus alumnos (uno por línea).
3. Pestaña ASISTENCIA: pulsa PRESENTE y escucha la voz.
4. Sal, entra como alumno escribiendo su nombre y gasta el cupón.

## Base de datos conectada

Esta versión ya está conectada a Firebase (proyecto `buzon-cupones` de la cuenta iaalumnoseag@gmail.com, Realtime Database en Bélgica):
`https://buzon-cupones-default-rtdb.europe-west1.firebasedatabase.app`

Solo hace falta subir `index.html` a GitHub. Lo de abajo explica cómo se configuró, por si algún día hay que repetirlo.

## Publicarla para toda la clase

Para que alumnos y profesor compartan datos desde dispositivos distintos hacen falta dos cosas gratuitas. GitHub Pages **solo aloja el archivo**; los datos se guardan en Firebase.

### 1. Base de datos (Firebase Realtime Database)

1. Entra en https://console.firebase.google.com y crea un proyecto.
2. Menú «Compilación» → «Realtime Database» → «Crear base de datos».
3. En la pestaña «Reglas» pega esto y publica:
   ```json
   { "rules": { "bc": { ".read": true, ".write": true } } }
   ```
4. Copia la URL de la base de datos (termina en `firebasedatabase.app`).
5. Abre `index.html` con un editor de texto y pega la URL en esta línea, cerca del principio del script:
   ```js
   const CONFIG = { FIREBASE_URL: 'https://tu-proyecto-default-rtdb.europe-west1.firebasedatabase.app' };
   ```

### 2. Alojamiento (GitHub Pages)

1. Crea un repositorio nuevo en GitHub (por ejemplo `buzon-cupones`).
2. «Add file» → «Upload files» y sube `index.html`.
3. «Settings» → «Pages» → origen «Deploy from a branch», rama `main`, carpeta `/ (root)`.
4. En un par de minutos tendrás un enlace tipo `https://usuario.github.io/buzon-cupones/`. Pégalo fijado en un canal de Discord.

**Importante:** la primera vez, entra tú antes que nadie como profesor para crear tu código.

## Límites de seguridad (leer)

Es una app de aula, no un sistema con seguridad real:

- Con las reglas abiertas de arriba, cualquiera que tenga la URL de la base de datos puede leerla y escribir en ella. El código de profesor se guarda cifrado (hash), pero un alumno con conocimientos técnicos podría saltárselo.
- Usa solo nombres de pila (o nombre y inicial). No guardes datos personales sensibles.
- Las imágenes de los cuadros se guardan en la misma base de datos: quien tenga su URL podría verlas. Recomienda a los alumnos no subir fotos con datos personales y revisa la pestaña CLASE de vez en cuando.
- Si más adelante lo necesitas más seguro, el siguiente paso es añadir Firebase Authentication y reglas por usuario.

## Cosas a tener en cuenta

- La voz usa el sintetizador del navegador del profesor; suena por el altavoz de tu dispositivo. Los navegadores solo la permiten tras pulsar un botón, y así funciona aquí.
- La música son melodías originales generadas con el navegador; empieza tras el primer toque en la pantalla.
- Los datos se actualizan cada 4 segundos (el juego va aparte, en tiempo real).
- El juego consume más datos de Firebase que el resto de la app. El plan gratuito de Firebase admite 100 conexiones a la vez y 10 GB de descarga al mes: cada sala llena gasta unos 150-300 MB por hora, así que una clase de 25 alumnos jugando a la vez gasta alrededor de 1 GB por hora. Eso da para unas 8-10 horas de juego con toda la clase al mes; puedes ver el consumo en la consola de Firebase, en «Realtime Database → Uso».
