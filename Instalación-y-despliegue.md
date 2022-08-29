# Requisitos

Es necesario [Node.js 16.9.0 o superior](https://nodejs.org/es/) para poder ejecutar BolasBot.

Opcionalmente, la generación de frases aleatorias del comando `/fernando` requiere que `fortunes-es` esté instalado en el entorno de ejecución del bot.

Antes de arrancar el bot, es necesario ejecutar el comando `npm install` para instalar las dependencias necesarias.

# Configuración

El archivo `config_example.json`, que debe renombrarse a `config.json` antes de ejecutar el bot, contiene las claves para el uso de las APIs de Discord y Twitch. Estas claves deben generarse y obtenerse del [Portal para Desarrolladores de Discord](https://discord.com/developers/applications) y de la [Consola de Desarrolladores de Twitch](https://dev.twitch.tv/console/apps), respectivamente. Las claves usadas por BolasBot son:

- `discordClientId` - **ID de cliente de Discord:** Necesario para poder desplegar los comandos del bot mediante el script `deploy-global-commands.js`.
- `discordGuildId` - **ID de servidor de Discord:** Necesario para poder desplegar los comandos del bot en un servidor específico mediante el script `deploy-server-commands.js`. No necesario en un entorno de producción, se puede dejar en blanco.
- `discordEmojiGuildId` - **ID de servidor de emojis de Discord:** ID del servidor en el que se buscarán los emojis para representar códigos de seeds de ALTTPR. Si se deja en blanco, los códigos se representarán mediante texto.
- `discordToken` - **Token de bot de Discord:** Requerido para el funcionamiento general del bot.
- `twitchClientId` y `twitchClientSecret` - **ID de cliente de Twitch y secreto de cliente de Twitch:** Necesarios para la funcionalidad de alertas de stream. Si al menos uno de ellos no se proporciona, se deshabilitará esta funcionalidad en el arranque del bot.

Adicionalmente, mediante las siguientes opciones se pueden configurar ciertos aspectos del comportamiento del bot:

- `dbLogging`: Si el valor de esta opción es `true`, todas las consultas y operaciones de base de datos que realice el bot quedarán registradas en la consola de comandos. Si es `false`, no se realizará este registro de operaciones.

# Ejecución

Una vez instalados los requisitos y establecidas las claves en el archivo `config.json`, debe ejecutarse el comando `node deploy-server-commands.json` para registrar los comandos del bot en Discord. No es necesario hacer esto siempre que se quiera arrancar el bot: solo la primera vez y cuando los comandos cambien como resultado de una actualización del bot.

Finalmente, BolasBot se inicia mediante el comando `node index.js`.