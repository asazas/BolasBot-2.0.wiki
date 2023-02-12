Las siguientes secciones explican la funcionalidad de los distintos comandos disponibles en BolasBot, además de proporcionar instrucciones para su uso.

Algunos comandos son *exclusivos para moderadores*. BolasBot considera como moderador a cualquier usuario que posea el permiso "Gestionar canales" en el servidor donde se ejecuta el comando.

# `/async`

Gestión de carreras asíncronas. Una carrera asíncrona de BolasBot posee los siguientes elementos asociados en Discord:

- Canal `submit`. Visible para todos los miembros del servidor, se trata del canal destinado al envío de resultados de la carrera mediante el uso de los comandos `/done` y `/forfeit`. Todos los canales `submit` de carreras asíncronas activas se agrupan dentro de la categoría `async-submit`.
- Categoría de la carrera asíncrona. Visible solamente para miembros que hayan enviado un resultado, incluye dos canales: `results`, en el que se muestra la tabla de resultados de la carrera; y `spoilers`, que permite a participantes comentar detalles de la partida.

Los resultados de carreras asíncronas terminadas se archivan en un canal `async-historico`. Además, se pueden crear carreras asíncronas puntuables, que afectan a la puntuación Elo de los jugadores, tal y como se muestra en el canal `ranking-jugadores`.

## `/async cerrar`

- *Exclusivo para moderadores: NO\**
- *Funciona en DMs: NO*

Cierra una carrera asíncrona. Una carrera asíncrona cerrada rechaza el envío de resultados. Solo funciona en el canal `submit` de una carrera asíncrona, y solo puede ser usado por un moderador o por el creador de la carrera asíncrona.

## `/async crear`

- *Exclusivo para moderadores: NO*
- *Funciona en DMs: NO*

Crea una nueva carrera asíncrona en el servidor, creando también una seed de randomizer si se especifican un preset o URL compatible.

**Parámetros:**

- `nombre`: Nombre dado a la carrera asíncrona. Si no se especifica, BolasBot generará un nombre de forma aleatoria.
- `etiqueta`: Descripción breve o categoría de la carrera asíncrona, que se puede proporcionar de forma opcional para agrupar carreras con un propósito similar. Posteriormente, sirve como parámetro de filtrado para buscar resultados de carreras mediante el comando `/exportar`.
- `ranked`: Parámetro que especifica si la carrera es puntuable o no. En una carrera puntuable, los detalles de la seed (si la carrera tiene una asociada) no son visibles hasta que el jugador ejecute el comando `/jugar` en el canal `submit`. Una vez hecho esto, si el jugador no registra un resultado en la carrera, se le asignará un *forfeit*. Además, la puntuación Elo de los jugadores se actualiza como resultado de sus posiciones obtenidas en una carrera puntuable.
- `archivo`: Archivo de preset proporcionado como archivo adjunto. Ver `/seed crear` para más detalles.
- `url`: URL de una seed existente. Ver `/seed crear` para más detalles.
- `preset`: Preset de BolasBot para generar una seed. Ver `/seed crear` para más detalles.
- `extra`: Opciones extra especificadas como modificadores del preset, separadas por espacios. Ver `/seed crear` para más detalles.

## `/async purgar`

- *Exclusivo para moderadores: NO\**
- *Funciona en DMs: NO*

Purga una carrera asíncrona, eliminando todos sus canales asociados y archivando sus resultados. Requiere que la carrera haya sido cerrada previamente mediante el comando `/async cerrar`. Solo funciona en el canal `submit` de una carrera asíncrona, y solo puede ser usado por un moderador o por el creador de la carrera asíncrona.

## `/async reabrir`

- *Exclusivo para moderadores: NO\**
- *Funciona en DMs: NO*

Abre una carrera asíncrona previamente cerrada, permitiendo de nuevo el envío de resultados. Solo funciona en el canal `submit` de una carrera asíncrona, y solo puede ser usado por un moderador o por el creador de la carrera asíncrona.

# `/async_privada`

Gestión de carreras asíncronas invitacionales. A diferencia de las carreras asíncronas abiertas, estas se gestionan mediante un único hilo privado de Discord, solamente visible para el creador de la carrera, los jugadores invitados y los usuarios con derecho de administrador.

Los resultados de carreras asíncronas invitacionales terminadas se archivan en un canal `async-historico`. Además, se pueden crear carreras asíncronas puntuables, que afectan a la puntuación Elo de los jugadores, tal y como se muestra en el canal `ranking-jugadores`.

## `/async_privada crear`

- *Exclusivo para moderadores: NO*
- *Funciona en DMs: NO*

Crea una nueva carrera asíncrona invitacional en el servidor, creando también una seed de randomizer si se especifican un preset o URL compatible.

**Parámetros:**

- `nombre`: Nombre dado a la carrera asíncrona. Si no se especifica, BolasBot generará un nombre de forma aleatoria.
- `etiqueta`: Descripción breve o categoría de la carrera asíncrona, que se puede proporcionar de forma opcional para agrupar carreras con un propósito similar. Posteriormente, sirve como parámetro de filtrado para buscar resultados de carreras mediante el comando `/exportar`.
- `ranked`: Parámetro que especifica si la carrera es puntuable o no. En una carrera puntuable, los detalles de la seed (si la carrera tiene una asociada) no son visibles hasta que el jugador ejecute el comando `/jugar` en el hilo de la carrera. Además, la puntuación Elo de los jugadores se actualiza como resultado de sus posiciones obtenidas en una carrera puntuable.
- `archivo`: Archivo de preset proporcionado como archivo adjunto. Ver `/seed crear` para más detalles.
- `url`: URL de una seed existente. Ver `/seed crear` para más detalles.
- `preset`: Preset de BolasBot para generar una seed. Ver `/seed crear` para más detalles.
- `extra`: Opciones extra especificadas como modificadores del preset, separadas por espacios. Ver `/seed crear` para más detalles.

## `/async_privada desinvitar`

- *Exclusivo para moderadores: NO\**
- *Funciona en DMs: NO*

Retira la invitación a un jugador a participar en una carrera asíncrona invitacional. El jugador dejará de poder ver el hilo privado de la carrera. Este comando solo funciona en el hilo correspondiente a una carrera asíncrona invitacional, y solo puede ser usado por un moderador o por el creador de la carrera asíncrona.

**Parámetros:**

- `jugador`: Usuario de Discord al que retirar la invitación.

## `/async_privada invitar`

- *Exclusivo para moderadores: NO\**
- *Funciona en DMs: NO*

Invita a un jugador a participar en una carrera asíncrona invitacional. El jugador invitado recibirá el permiso para ver el hilo privado de la carrera, y quedará comprometido a enviar un resultado. Si un jugador invitado no registra un resultado antes de la finalización de la carrera asíncrona, se le asignará un *forfeit*. Este comando solo funciona en el hilo correspondiente a una carrera asíncrona invitacional, y solo puede ser usado por un moderador o por el creador de la carrera asíncrona.

**Parámetros:**

- `jugador`: Usuario de Discord a invitar a la carrera.

## `/async_privada resultados`

- *Exclusivo para moderadores: NO\**
- *Funciona en DMs: NO*

Muestra los resultados provisionales de la carrera. Solo el usuario que ejecuta el comando puede ver la respuesta. Es necesario que el usuario del comando esté invitado a la carrera y haya enviado un resultado para que pueda ver los resultados provisionales. Los moderadores del servidor y el creador de la carrera están exentos de este requisito.

## `/async_privada terminar`

- *Exclusivo para moderadores: NO\**
- *Funciona en DMs: NO*

Termina una carrera asíncrona invitacional, archivando sus resultados. Bloquea y archiva el hilo de Discord de la carrera. Solo funciona en el hilo correspondiente a una carrera asíncrona invitacional, y solo puede ser usado por un moderador o por el creador de la carrera asíncrona.

# `/carrera`

Gestión de carreras en el servidor de Discord. Llamadas *carreras síncronas* en contraste con las carreras asíncronas. Una carrera síncrona de BolasBot genera un nuevo hilo en Discord, mediante el que se gestiona toda interacción con la carrera. La cuenta atrás para el inicio de la carrera comienza una vez haya al menos 2 jugadores apuntados y todos ellos se hayan declarado como listos. Durante la carrera, los jugadores pueden usar los comandos `/done`, `/forfeit` y `/undone` para registrar los momentos en los que terminan la carrera, o deshacer este registro.

## `/carrera crear`

- *Exclusivo para moderadores: NO*
- *Funciona en DMs: NO*

Crea una nueva carrera síncrona en el servidor, creando también una seed de randomizer si se especifican un preset o URL compatible.

**Parámetros:**

- `nombre`: Nombre dado a la carrera. Si no se especifica, BolasBot generará un nombre de forma aleatoria.
- `etiqueta`: Descripción breve o categoría de la carrera, que se puede proporcionar de forma opcional para agrupar carreras con un propósito similar. Posteriormente, sirve como parámetro de filtrado para buscar resultados de carreras mediante el comando `/exportar`.
- `ranked`: Parámetro que especifica si la carrera es puntuable o no. En una carrera puntuable, la puntuación Elo de los jugadores se actualiza como resultado de las posiciones obtenidas.
- `archivo`: Archivo de preset proporcionado como archivo adjunto. Ver `/seed crear` para más detalles.
- `url`: URL de una seed existente. Ver `/seed crear` para más detalles.
- `preset`: Preset de BolasBot para generar una seed. Ver `/seed crear` para más detalles.
- `extra`: Opciones extra especificadas como modificadores del preset, separadas por espacios. Ver `/seed crear` para más detalles.

## `/carrera entrar`

- *Exclusivo para moderadores: NO*
- *Funciona en DMs: NO*

Registra a un jugador como participante en una carrera no comenzada. Solo se puede utilizar en el hilo asociado a una carrera síncrona.

## `/carrera forzar cancelar`

- *Exclusivo para moderadores: NO\**
- *Funciona en DMs: NO*

Cancela una carrera no comenzada, archivando el hilo asociado. Solo se puede utilizar en el hilo asociado a una carrera síncrona, y solamente por el creador de la carrera o por un moderador.

## `/carrera forzar final`

- *Exclusivo para moderadores: NO\**
- *Funciona en DMs: NO*

Fuerza el final de una carrera en curso, estableciendo *forfeit* como resultado de cualquier jugador que no haya terminado. Solo se puede utilizar en el hilo asociado a una carrera síncrona, y solamente por el creador de la carrera o por un moderador.

## `/carrera forzar inicio`

- *Exclusivo para moderadores: NO\**
- *Funciona en DMs: NO*

Establece como listos a todos los integrantes de la carrera que no lo estén, forzando su inicio. Solo se puede utilizar en el hilo asociado a una carrera síncrona, y solamente por el creador de la carrera o por un moderador.

## `/carrera listo`

- *Exclusivo para moderadores: NO*
- *Funciona en DMs: NO*

Declara a un jugador registrado como listo para comenzar la carrera. Solo se puede utilizar en el hilo asociado a una carrera síncrona.

## `/carrera salir`

- *Exclusivo para moderadores: NO*
- *Funciona en DMs: NO*

Elimina a un jugador de una carrera no comenzada. Solo se puede utilizar en el hilo asociado a una carrera síncrona.

# `/comandos`

Gestión de comandos de texto específicos de servidor. Esta utilidad permite definir nuevos comandos cuya respuesta sea un texto predefinido. Los comandos creados de esta manera solo funcionan en el servidor en el que se hayan definido. Los nombres de comandos creados mediante esta utilidad no pueden coincidir con comandos globales de BolasBot.

## `/comandos crear`

- *Exclusivo para moderadores: SÍ*
- *Funciona en DMs: NO*

Crea un nuevo comando de texto específico de servidor.

**Parámetros:**

- `nombre`: Nombre del nuevo comando. Si coincide con el nombre de un comando ya definido, actualiza su respuesta.
- `texto`: Texto a registrar como respuesta al comando.

## `/comandos eliminar`

- *Exclusivo para moderadores: SÍ*
- *Funciona en DMs: NO*

Elimina un comando de texto específico de servidor.

**Parámetros:**

- `nombre`: Nombre del comando a eliminar.

# `/countdown`

- *Exclusivo para moderadores: NO*
- *Funciona en DMs: SÍ*

Anuncia una cuenta atrás como respuesta a este comando.

**Parámetros:**

- `tiempo`: Tiempo desde el que iniciar la cuenta atrás, en segundos (máximo 10.) Si no se especifica, se iniciará desde 10 segundos.

# `/done`

- *Exclusivo para moderadores: NO*
- *Funciona en DMs: NO*

Registra un resultado para una carrera síncrona o asíncrona. Solo funciona en canales `submit` de carreras asíncronas, en hilos de carreras síncronas o en hilos de carreras asíncronas invitacionales.

**Parámetros:**

- `tiempo`: Tiempo obtenido por el jugador, en formato `hh:mm:ss`. Es requerido para carreras asíncronas, y se ignora en carreras síncronas.
- `collection`: Número que representa la colección de ítems, orientado a ciertos randomizers. Opcional para carreras asíncronas e ignorado en carreras síncronas.

# `/exportar`

- *Exclusivo para moderadores: SÍ*
- *Funciona en DMs: NO*

Genera una hoja de cálculo .xlsx con los resultados de las carreras de BolasBot disputadas en el servidor en un cierto período de tiempo. El comando fallará si no hay carreras disputadas en el periodo de tiempo indicado, o si hay demasiadas carreras (más de 50.)

**Parámetros:**

- `etiqueta`: Buscar únicamente resultados de carreras a las que se haya proporcionado esta etiqueta cuando se crearon. Si no se especifica, se buscan carreras con cualquier etiqueta, incluyendo aquellas que no tengan una.
- `inicio`: Día de inicio (formato dd/mm/aaaa) de la ventana de tiempo en la que buscar carreras. Solamente se exportarán carreras cuya fecha de finalización sea igual o posterior a la indicada en este parámetro. Por defecto, no hay un día de inicio definido: en este caso, se empieza a buscar desde las primeras carreras de BolasBot disputadas en el servidor.
- `final`: Día final (formato dd/mm/aaaa) de la ventana de tiempo en la que buscar carreras. Solamente se exportarán carreras cuya fecha de finalización sea igual o anterior a la indicada en este parámetro. Por defecto, se buscan todas las carreras hasta el propio momento en el que se ejecuta el comando.
- `zona_horaria`: Zona horaria en la que interpretar y presentar las fechas. Por defecto, es EST/EDT.
- `tipo`: Elegir si exportar resultados de carreras síncronas o asíncronas. Por defecto, se exportan ambos tipos de carreras.

# `/fecha`

- *Exclusivo para moderadores: NO*
- *Funciona en DMs: SÍ*

Convierte una fecha a formato de timestamp de Discord, permitiendo a cada usuario verla convertida a su zona horaria correspondiente.

**Parámetros:**

- `fecha`: Fecha en formato `dd/mm/aaaa`. También se pueden dar las palabras clave `hoy`, `mañana`, `ayer` o un día de la semana (que representa el próximo día que coincida con ese día de la semana.) Si no se especifica, se interpreta como `hoy`.
- `hora`: Hora en formato 24 horas (`hh:mm`) o 12 horas (`hh[:mm] AM/PM`.) También se puede dar la palabra clave `ahora`. Si no se especifica, se interpreta como `ahora`.
- `zona_horaria`: Zona horaria a la que corresponde la fecha dada. Si no se especifica, se interpreta como EST/EDT.

# `/fernando`

- *Exclusivo para moderadores: NO*
- *Funciona en DMs: SÍ*

Responde con una imagen aleatoria de Fernando Almeida. Si `fortunes-es` está instalado y disponible, se acompaña además con una frase aleatoria.

# `/forfeit`

- *Exclusivo para moderadores: NO*
- *Funciona en DMs: NO*

Registra un abandono en una carrera síncrona o asíncrona. Solo funciona en canales `submit` de carreras asíncronas, en hilos de carreras síncronas o en hilos de carreras asíncronas invitacionales.

# `/jugar`

- *Exclusivo para moderadores: NO*
- *Funciona en DMs: NO*

Este comando solo puede ser usado en canales `submit` de carreras asíncronas puntuables o en hilos de carreras asíncronas invitacionales puntuables. Su comportamiento difiere dependiendo de si la carrera es o no invitacional.

En una carrera asíncrona abierta, registra a un jugador como participante en la misma. El bot proporcionará detalles de la seed de la carrera (si existe.) Si el jugador no registra un resultado en la carrera tras usar el comando `/jugar`, se le asignará un abandono.

En una carrera asíncrona invitacional, simplemente proporciona detalles de la seed de la carrera (si existe.)

# `/multiworld`

Creación de partidas de [Archipelago Multiworld](https://archipelago.gg/).

## `/multiworld crear`

- *Exlusivo para moderadores: NO*
- *Funciona en DMs: SÍ*

Crea una nueva partida de Archipelago Multiworld. Además, si el comando no se está ejecutando a través de DMs, crea un hilo en el servidor de Discord para discusión relativa a dicha partida.

**Parámetros:**

- `ajustes`: Archivo comprimido `.zip` que incluye los ajustes `.yaml` de Archipelago Multiworld correspondientes a cada jugador.
- `nombre`: Nombre de la partida. Si no se especifica, BolasBot genera un nombre aleatorio. Este parámetro se ignora si el comando se utiliza en DMs.
- `spoiler`: Parámetro que indica si los spoilers de las seeds deben estar disponibles. Si no se especifica, los spoilers no estarán disponibles.

## `/multiworld plantilla`

- *Exlusivo para moderadores: NO*
- *Funciona en DMs: SÍ*

Obtiene una plantilla `.yaml` de ejemplo para un juego disponible en Archipelago Multiworld.

**Parámetros:**

- `juego`: Juego del que obtener la plantilla `.yaml`.

# `/resetear_puntos`

- *Exclusivo para moderadores: SÍ*
- *Funciona en DMs: NO*

Restablece el ranking de jugadores de un servidor. Esto implica que el número de carreras disputadas por cada jugador se establece a 0 y la puntuación Elo a su valor por defecto de 1500.

# `/roles`

Manejo de roles reaccionables en un servidor. El uso de esta funcionalidad implica la creación de un canal `roles` en el servidor, al que el bot enviará las descripciones de los roles disponibles. Un usuario puede optar a los roles utilizando la reacción correspondiente. Los roles se organizan en categorías, y cada categoría tiene asignado su propio mensaje en el canal `roles`.

## `/roles crear categoria`

- *Exclusivo para moderadores: SÍ*
- *Funciona en DMs: NO*

Crea una nueva categoría para roles reaccionables.

**Parámetros:**

- `nombre`: Nombre de la nueva categoría.

## `/roles crear rol`

- *Exclusivo para moderadores: SÍ*
- *Funciona en DMs: NO*

Crea un nuevo rol reaccionable.

**Parámetros:**

- `nombre`: Nombre del nuevo rol.
- `emoji`: Emoji unicode o de servidor asociado al rol, y que se usará para su reacción asociada.
- `descripcion`: Descripción del rol, mostrada en el canal `roles`.
- `categoria`: Categoría a la que estará asociado el rol.

## `/roles eliminar categoria`

- *Exclusivo para moderadores: SÍ*
- *Funciona en DMs: NO*

Elimina una categoría para roles reaccionables, junto con todos los roles asociados a dicha categoría.

**Parámetros:**

- `nombre`: Nombre de la categoría a eliminar.

## `/roles eliminar rol`

- *Exclusivo para moderadores: SÍ*
- *Funciona en DMs: NO*

Elimina un rol reaccionable.

**Parámetros:**

- `nombre`: Nombre del rol a eliminar.

# `/seed`

Utilidades para la generación de seeds de randomizers soportados por BolasBot: [ALTTPR](https://alttpr.com/en), [SM](https://sm.samus.link/), [SMZ3](https://samus.link/) y [VARIA](http://varia.run/).

## `/seed ayuda extra`

- *Exlusivo para moderadores: NO*
- *Funciona en DMs: SÍ*

Obtiene información sobre las opciones extra que se pueden especificar como modificadores de los presets.

## `/seed ayuda presets`

- *Exlusivo para moderadores: NO*
- *Funciona en DMs: SÍ*

Obtiene información sobre los distintos presets de randomizer disponibles en BolasBot.

**Parámetros:**

- `preset`: Preset del que obtener información. Si no se especifica, se dará una lista de todos los presets disponibles.

## `/seed config`

- *Exlusivo para moderadores: NO*
- *Funciona en DMs: SÍ*

Obtiene el archivo de configuración correspondiente a un preset de BolasBot.

**Parámetros:**
- `preset`: Preset de BolasBot del que obtener el archivo de configuración.

## `/seed crear`

- *Exlusivo para moderadores: NO*
- *Funciona en DMs: SÍ*

Genera una seed de randomizer a partir de un preset, o recupera los datos de una existente a partir de su URL.

**Parámetros:**

- `archivo`: Archivo de preset proporcionado como fichero adjunto. BolasBot acepta presets que sigan el [formato `.json` de BolasBot](https://github.com/asazas/BolasBot-2.0/tree/master/rando-settings) o el [formato `.yaml` de SahasrahBot](https://github.com/tcprescott/sahasrahbot/tree/master/presets) (incluyendo [mystery](https://github.com/tcprescott/sahasrahbot/tree/master/weights).)
- `url`: URL de una seed existente de la que se quiera recuperar datos. Este parámetro se ignora si se establece el parámetro `archivo`.
- `preset`: Preset de BolasBot a usar para generar la seed. Se pueden consultar los presets disponibles mediante el comando `/seed ayuda presets`. Este parámetro se ignora si se establece el parámetro `archivo` o el parámetro `url`.
- `extra`: Opciones extra especificadas como modificadores del preset, separadas por espacios. Se pueden consultar las opciones extra disponibles mediante el comando `/seed ayuda extra`. Este parámetro se ignora si la seed se obtiene como resultado de usar su `url`.

## `/seed multi`

- *Exlusivo para moderadores: NO*
- *Funciona en DMs: SÍ*

Genera una seed de multiworld de SM o SMZ3.

**Parámetros:**

- `jugadores`: Número de jugadores que participarán en la partida, entre 1 y 20.
- `nombres`: Lista de nombres de los jugadores, separados por comas. Si no se especifica, o no se establecen nombres para todos los jugadores, se rellenarán los restantes con nombres generados por el bot.
- `archivo`: Archivo de preset de SM o SMZ3 proporcionado como fichero adjunto. Ver `/seed crear` para más detalles.
- `preset`: Preset de BolasBot de SM o SMZ3 a usar para generar la seed. Ver `/seed crear` para más detalles.
- `extra`: Opciones extra especificadas como modificadores del preset, separadas por espacios. Ver `/seed crear` para más detalles.

## `/seed varia`

- *Exlusivo para moderadores: NO*
- *Funciona en DMs: SÍ*

Genera una seed de SM VARIA randomizer a partir de los presets de ajustes y habilidades especificados.

**Parámetros:**

- `settings`: Preset de ajustes. Se pueden consultar los presets disponibles [aquí](http://randommetroidsolver.pythonanywhere.com/randomizer).
- `skills`: Preset de habilidades. Se pueden consultar los presets disponibles [aquí](http://randommetroidsolver.pythonanywhere.com/presets).
- `extra`: Opciones extra especificadas como modificadores del preset, separadas por espacios. Ver `/seed crear` para más detalles.

# `/streams`

Gestión de la funcionalidad de alertas de stream. Requiere establecer el ID de cliente y el secreto de cliente de Twitch en `config.json` para funcionar. Cada 12 minutos, BolasBot comprobará si alguno de los streams de Twitch monitorizados ha empezado a emitir recientemente. De ser el caso, se enviará un mensaje al canal `streams-comunidad` informando del inicio de emisión de estos streams.

## `/streams alta`

- *Exclusivo para moderadores: SÍ*
- *Funciona en DMs: NO*

Registrar un canal de Twitch para alertas en el servidor de Discord una vez esté en vivo.

**Parámetros:**

- `stream`: Nombre de usuario en Twitch correspondiente al canal que se quiere registrar.
- `usuario`: Usuario de Discord correspondiente al propietario del canal de Twitch. Opcional, pero se recomienda especificarlo para un mejor formato en la alerta.

## `/streams baja`

- *Exclusivo para moderadores: SÍ*
- *Funciona en DMs: NO*

Dar de baja un canal de Twitch de la lista de canales para alertas en el servidor de Discord.

**Parámetros:**

- `stream`: Nombre de usuario en Twitch correspondiente al canal que se quiere dar de baja.

## `/streams rol`

- *Exclusivo para moderadores: SÍ*
- *Funciona en DMs: NO*

Establecer un rol en Discord al que notificar cada vez que un canal monitorizado comience a emitir.

**Parámetros:**

- `rol`: Rol al que notificar cuando se generen alertas de stream. Si no se proporciona, no se notificará a ningún rol.

# `/undone`

- *Exclusivo para moderadores: NO*
- *Funciona en DMs: NO*

Deshace los efectos de un comando `/done` o `/forfeit` previamente utilizado. Solo funciona en hilos de carreras síncronas.

# `/vetos`

Gestión de vetos sobre usuarios concretos para crear o participar en carreras de BolasBot. Un usuario vetado no podrá utilizar los comandos `/async crear`, `/carrera crear`, `/carrera entrar`, `/done` y `/jugar` en el servidor donde se aplique el veto. Los bots y moderadores no pueden ser vetados.

## `/vetos banear`

- *Exclusivo para moderadores: SÍ*
- *Funciona en DMs: NO*

Impone un veto de BolasBot sobre un miembro del servidor.

**Parámetros:**

- `usuario`: Usuario de Discord a vetar.

## `/vetos levantar`

- *Exclusivo para moderadores: SÍ*
- *Funciona en DMs: NO*

Retira el veto impuesto sobre un miembro del servidor.

**Parámetros:**

- `usuario`: Usuario de Discord al que levantar el veto.