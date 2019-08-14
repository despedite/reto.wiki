![reto cover](https://raw.githubusercontent.com/despediteerik/reto/master/promo-reto.png)

Rēto es un sistema de votos similar a el de Reddit, para Discord! Cualquier usuario puede darle un "corazón" a un mensaje que le guste particularmente (o puede darle un "corazón roto" un mensaje que no disfruta) al reaccionar a dicho mensaje con :plus: o :minus: para agregar o restar a la puntuación de karma de un usuario. No solo eso, sino que los usuarios con el rol de "Curador" tienen acceso a un emoji especial, :10: , que otorgará al creador del mensaje original 10 puntos hacia su Karma, y enviará el mensaje a un canal "#best-of" para que todos lo vean. ¡Este bot es perfecto para los servidores personales y comunitarios que desean tener un sistema de puntuación alternativo al que se encuentra en otros bots de Discord, y quieren mostrar lo graciosa o interesante que es su comunidad!

## ¿Qué es Discord?
### Una introduccion simple a la red social

![discord](https://discordapp.com/assets/ba74954dde74ff40a32ff58069e78c36.png)

En palabras sencillas, Discord es una aplicación de comunicación vía texto o voz. Es una mezcla de Skype y Whatsapp, con un enfoque en encontrar nuevas comunidades. Discord funciona con "servidores": son como grupos de Whatsapp en los cuales, en vez de sólo haber una ventana de chat, se dividen en canales. Cada canal es como una ventana de chat diferente - podés tener un canal para hablar de lo que sea (#general), un canal para leer las noticias del servidor (#noticias), otro para compartir fotos de comida (#comida_rica), y otro para exclusivamente escribir la letra H (#solo_letras_h).

![discord](http://img.erikbianco.me/i/Roboto.png)

Esto es potenciado más porque cada servidor de Discord es como una pequeña red social: podés poner roles, para que algunos usuarios puedan hacer cosas que otros no, invitar a diferentes usuarios, crear emoticones/emoji personalizados a partir de imágenes, tener canales de voz para hablar como si fuese una llamada con amigos y compañeros, usar herramientas de moderación avanzadas, y agregar **bots** programados en otros lenguajes de programación que tienen un montón de usos: Rēto es uno de ellos.

## ¿Qué es karma?
### ¿y que es lo que hace Rēto exactamente?

![Discordia](http://img.erikbianco.me/i/roboto2.png)

Karma es un concepto derivado de la red social Reddit. En Reddit, usuarios pueden "upvotear" posts o comentarios que les gusten y "downvotear" los que no les gusten, subiendo o bajando la puntuación de cada post o comentario. Los posts y comentarios más "upvoteados" (los que tienen más votos en una cantidad de tiempo) son los que se muestran primero, lo que convierte a la caja de comentarios y posts en un lugar más interesante. A medida que un usuario tiene mas y mas votos, este consigue Karma, lo cual es un número que te dice cuantos votos totales tuviste en tu cuenta. El Karma no sirve para nada más que para presumir de cuanto tiempo usaste Reddit, y para hacer que la red social se sienta como jugar un juego.

![Discordia](http://img.erikbianco.me/i/Roboto3.png)

En su forma más simple, Rēto planea convertir el sistema de Reddit de "upvotes" y "downvotes" a Discord utilizando reacciones - personas pueden reaccionar con un emoji de :plus: para indicar que les gusta el comentario o con un emoji de :minus: para indicar que no les gustó el comentario. Esto va a sumar o restar la karma total de un usuario (la acumulacion de todos los puntos que recibió un usuario), la cual puede ser revisada escribiendo ?karma en el chat.

![Discordia](http://img.erikbianco.me/i/Roboto4.png)

![Discordia](http://img.erikbianco.me/i/Roboto5.png)

![Discordia](http://img.erikbianco.me/i/Roboto6.png)

Usuarios de Rēto que sean administradores de sus servidores de Discord también pueden usar un emoji exclusivo, :10:, que no solo otorgará 10 puntos a la cuenta del usuario que escribió el mensaje que les gustó, si no que también pondrá el mensaje enviado en un lugar especial donde van todos los mensajes con los que se reaccionó con :10:. Esto es útil para que la gente que maneja un servidor pueda mostrar su gusto a el mensaje de una persona y darles una especie de recompensa, haciendo que quieran seguir usando Discord.

En la siguiente imagen se muestran 3 comandos que sirven para ver el ranking de los usuarios del bot.
  En orden, consulta individual, consulta interna(Dentro del servidor) y consulta mundial.

![Discordia](http://img.erikbianco.me/i/Roboto7.png)
![Discordia](http://img.erikbianco.me/i/Roboto8.png)

![alt text](https://raw.githubusercontent.com/despediteerik/reto/master/2019-06-2821-12-43_Trim.gif)

Esto es la explicación más superficial, la puntuación de Karma de un usuario puede ser usada en un futuro para crear cosas como tiendas donde puedas comprar objetos especiales para vos, por ejemplo.

## Instalación
### Hosteado y usarlo online

**Para usarlo sin instalar nada,** puede agregar Rēto a su servidor [haciendo clic en este enlace!] (https://discordapp.com/api/oauth2/authorize?client_id=591466921812164608&permissions=1342449744&scope=bot)
Luego, envíe el comando **?setup ** en el servidor en el que lo añadió para preparar el bot para comenzar. Necesitará los permisos de "Administrar mensajes" para ejecutar este comando. El comando:

- creará el rol de "Curadores".
- te agregará a dicho rol
- crea el canal #best-of ("los mejores de" en Inglés)
- crea un emoji exclusivo para el rol "Curadores": la estrella (:10:)
- crea emojis disponibles para todos (Corazón :plus: y Corazón roto :minus:)

¡Asegúrese de que el bot tenga los permisos adecuados y de que haya suficiente espacio para tres nuevos emoji personalizados en su servidor! Una vez que hayas terminado, puedes reaccionar a cualquier mensaje con cualquiera de los tres emojis compatibles y Rēto responderá al mensaje, actualizando la puntuación de la persona que comentó. Podés verificar tu karma con **?karma**, revisar el karma de otras personas con **?karma @{USUARIO}**, editar los emojis predeterminados con **?emoji edit** *nombre del emoji* y leer el resto de los comandos con **?help**.

**Si quiere tener acceso al código** para crear tus propias modificaciones, esto es lo que necesitará para configurar Rēto en su propia máquina. Puede ejecutar esto en la ventana de comandos (WIN+R y "CMD" en Windows) siempre y cuando tenga Python instalado.

- [discord.py](https://github.com/Rapptz/discord.py): py -3 -m pip install -U discord.py
- [pyfiglet](https://github.com/pwaller/pyfiglet): pip install pyfiglet
- [TinyDB](https://github.com/msiemens/tinydb): pip install tinydb
- [aiofiles](https://github.com/Tinche/aiofiles): pip install aiofiles

Asumiendo de que tiene [conocimiento de crear bots en Discord](https://booleanbite.com/web/creacion-de-bots-discord/), vaya a https://discordapp.com/developers/applications/me y cree una aplicación para su bot. Cree una cuenta de bot, copie el token y modifíquelo en la sección del principio de reto.py. ¡Ejecuta reto.py e invita al bot usando el enlace en la ventana de comandos! Rēto necesitará los siguientes permisos: &permissions=1342449744.