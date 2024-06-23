## Primer proceso

Como se explicó anteriormente, necesitábamos una placa RaspBerry Pi pico W, una pantalla, botones, resistencias y potenciómetros, sin embargo tener los componentes físicamente no aseguraría que el proyecto estuviera listo, por lo que nos planteamos lo siguiente:

+ Encender la pantalla y conectarla a la placa.
+ Comprobar que los botones funcionan bien.
+ Poder mostrar un gráfico en pantalla.
+ Estudiar el comportamiento de los gráficos de la bolsa.
+ Aprender a trabajar con una API.

Con esto, tendríamos lista una base para iniciar el trabajo real, sin embargo tampoco nos podemos olvidar de otros aspectos que, si bien no influyen realmente en el funcionamiento, son funciones que podrían hacer el trabajo más agradable, estos aspectos son:

+ Configurar una interfaz para la pantalla.
+ Escoger una moneda virtual a trabajar (Buda).

## La API

Las API (Interfaz de Programación de Aplicaciones)  han modernizado la forma de desarrollar software. A través de ellas, los desarrolladores pueden integrar diversas funcionalidades y servicios de una manera eficiente y efectiva, lo que facilita la creación de aplicaciones complejas sin necesidad de construir cada componente desde cero, dando la confianza que la información que entrega se ha probado anteriormente. 

De esta manera se empezó a crear un ambiente mas colaborativo entre los desarrolladores, ya que al unir información de múltiples fuentes se pueden crear aplicaciones más ricas y completas centrándose más en nuevas soluciones y servicios que satisfagan las necesidades cambiantes de los usuarios.

**Recomendación:**

En esta ocasión utilizamos API REST, la cual abre una conexión temporal y sin estado(**son programas aislados o independientes**) cliente-servidor, donde el cliente realiza solicitudes a través de HTTP. Una cosa que tenemos que tener claro es que la conexión no almacena la información del cliente entre las solicitudes de GET y que cada una de ellas es independiente y está desconectada del resto, es como decir que no hay un historial de búsqueda.

También existe otras alternativas como WebSocket que entrega una respuesta más rápida, ya que abre una conexión constante, sin que volver hace una petición, pero en este caso no la utilizamos, puesto que estamos trabajando en micropython no teniendo una biblioteca para que este fuese cliente.

**Verbos esenciales para el manejo de HPPT:** 

+ POST: Ejecuta los nuevos recursos.
+ GET: Leer recursos.
+ PUT: Actualiza los recursos.
+ PARCH: Actualización parcial.
+ DELET: Elimina un recurso del cliente.

Recordar: para asegurarse que no hay ningún error existe el STATUS CODE si es 200 o 201 es una buena señal y si no es ninguno de esos busca en internet cual es el error

**¿Cómo extraer datos con API REST?**

Para comenzar tenemos que seleccionar de que pagina web queremos extraer los datos del bitcoin, puede ser tanto Binance o Buda, pero en este caso nos conviene más la segunda, por el simple hecho que es una plataforma Chilena con información del bitcoin en CLP y explicada en nuestro idioma.

Luego tenemos que buscar una URL en la documentación y así buscar la información exacta que necesitamos, como en nuestro caso que queremos el precio en tiempo real del bitcoin a través de: [Buda](https://www.buda.com/api/v2/markets/btc-clp/ticker)

Documentación de buda: [Link aquí](https://api.buda.com/#la-api-de-buda-com)