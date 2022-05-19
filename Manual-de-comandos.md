Las siguientes secciones explican la funcionalidad de los distintos comandos disponibles en BolasBot, además de proporcionar instrucciones para su uso.

Algunos comandos son *exclusivos para moderadores*. BolasBot considera como moderador a cualquier usuario que posea el permiso "Gestionar canales" en el servidor donde se ejecuta el comando.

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