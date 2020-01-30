Desde cabina hemos creado un bot de Telegram que permite tanto elegir una votación de una lista como introducir una URL manualmente para poder votar en ella sin tener que salir de Telegram. A continuación se especifica su funcionamiento y cómo configurarlo correctamente.

La versión actual se puede acceder en [t.me/decide_articuno_bot](https://t.me/decide_articuno_bot)

### Funcionamiento del bot

El bot actualmente se encuentra en el submódulo `decide-telegram-bot`, y el repositorio al que apunta el submódulo está a su vez configurado para que se despliegue automáticamente en Heroku con cada commit nuevo. A través de varias variables de entorno, el bot se puede configurar para que funcione en distintas instancias de Heroku y también elegir a qué instancia de Decide conectarse. Más abajo se explica cómo configurar estos parámetros.

### Aspéctos técnicos del bot

El bot hace uso del lenguaje de programación Python, como en el resto del proyecto, además de la librería [python-telegram-bot](https://python-telegram-bot.org/) para poder interactuar con Telegram de manera sencilla y eficiente. El bot se conecta a una URL especificada y hace uso de la API de Decide para tanto recuperar información sobre las distintas votaciones como iniciar sesión y enviar un voto. El cifrado del voto se hace con el algoritmo de El Gamal, para el cual se ha usado código del [siguiente repositorio de RyanRiddle](https://github.com/RyanRiddle/elgamal/blob/master/elgamal.py). Por último, el bot hace uso de Webhooks para así no gastar el límite de Heroku y poder funcionar sin límites en cualquier tipo de plan, incluso el gratuito.

### Configuración del bot desde cero

En primer lugar, debemos crear un bot nuevo desde @BotFather, esto nos permitirá obtener una API Key para conectarnos al bot.

<img src="https://i.imgur.com/R7ExnLD.png" width="480">

Tras esto, se debe crear una aplicación nueva en Heroku, y conectarla con la cuenta de GitHub, para así poder elegir el repositorio donde se encuentra el bot de Telegram y que se despliegue cada vez que hagamos push de un nuevo commit.

<img src="https://i.imgur.com/bmnyOnB.png">

Por último, se deben configurar estas variables de entorno desde la pestaña Settings de la aplicación:
- **TG_TOKEN**, el token que nos ha proporcionado BotFather
- **TG_HEROKU_APP_URL**, la URL de la app de Heroku que estemos usando para el bot
- **TG_GATEWAY_URL**, que es la URL a la que el bot se va a conectar para contactar con la API de Decide. Sigue el formato https://xxxx.herokuapp.com/gateway/
- **TG_KEYBITS**, para cambiar el número de bits con el que se encripta el voto antes de mandarlo. Debe coincidir con el número de bits de la app de Decide a la que esté conectada. El número por defecto es 256.

<img src="https://i.imgur.com/pnD0us1.png">

Tras esto, al hacer un push al repositorio configurado debería iniciarse el bot correctamente y responder a los comandos /start, que incluye el mensaje de bienvenida, y /menu, que muestra solo el menú.

En el caso de que el bot no funcione, puede resultar de gran utilidad el siguiente comando, que nos muestra el log tanto del deployment como del propio código del bot, para poder encontrar el error

```heroku logs -a "decide-javdecab" --tail```

### Uso del bot

El uso del bot es muy intuitivo. Primero hace un saludo y muestra el menú principal, mediante el cual puedes seleccionar una votación o introducir una URL.

<img src="https://i.imgur.com/DC9Ud50.png" width="480">

Tras elegir una votación, pregunta por el usuario y la contraseña.

<img src="https://i.imgur.com/sJ3s92a.png" width="480">

Una vez se haya iniciado sesión, el bot muestra cuáles son los candidatos a la presidencia y al congreso de los distintos partidos. Para votar a estos candidatos, tan solo hay que enviar el número de cada candidato separado por comas. Una vez enviado, se efectúa el voto y se recibe una confirmación (o un error en el caso de que no esté autorizado)

<img src="https://i.imgur.com/CpkgLGZ.png" width="480">