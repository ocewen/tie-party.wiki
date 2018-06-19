# Tie-Party
***
Para evitar posibles problemas con el uso de las diferentes imágenes del proyecto, aclaro que este proyecto sólo tiene motivos **académicos**, con el fin de aprender el **_Framework Laravel_** y de poder presentarlo como trabajo de fin de curso.
***

## Índice de contenidos
1. [Objetivo del Proyecto](#objetivo-del-proyecto)
2. [Necesidades y requisitos](#necesidades-y-requisitos)
3. [Diseño de la base de datos](#dise%C3%B1o-de-la-base-de-datos)
4. [Diseño de las interfaces](#dise%C3%B1o-de-las-interfaces)
5. [Páginas de Tie-party](#p%C3%A1ginas-de-tie-party)
6. [Manual de usuario](#manual-de-usuario)
7. [Tie-party Premium](#tie-party-premium)
8. [Bibliografía](#bibliografía)

***

### Objetivo del proyecto
Tie-Party es una aplicación de tipo plataforma que tiene como objetivo, por un lado, facilitar al usuario normal la organización de fiestas y eventos, y por otro lado, ayudar al usuario que tenga una empresa que preste unos servicios, u ofrezca productos, relacionados con el campo de las celebraciones y eventos, a acercarse a sus clientes potenciales.
Esto se producirá de la siguiente manera: el usuario de tipo “empresa” se registrará y creará entradas de tipo “servicio” en su web, que pueden ser, por ejemplo, servicios de catering, alquiler de locales, venta de fuegos artificiales, etc. A continuación, el usuario estándar tendrá la posibilidad de crear “eventos”, a los cuales podrá añadir una lista de invitados, y una serie de servicios.
La idea de este proyecto es acercar la enorme variedad de posibilidades que existen para completar tu fiesta, o celebración, sacando así el enorme potencial que tienen incluso las fiestas más pequeñas en calor de un pequeño piso. Así podemos explotar ese desconocimiento que existe de la variedad de servicios y productos que hay en el mercado para completar tu fiesta y crear así veladas inolvidables.

***

### Necesidades y requisitos
En Tie-Party nos encontramos ante la necesidad de agilizar cualquier tipo de interacción del usuario con la aplicación. Por ello, seguimos una estructura clara y concisa para lograr que el usuario se sienta atraído.
En primer lugar llegamos a la conclusión de innovar y actualizarnos en el mercado actual mediante los diferentes **Frameworks** más usados en el día a día. ¿Cuál es nuestro primer problema? Para llevar a cabo este reto era necesaria la interacción mutua entre ambos desarrolladores, por lo que, tuvimos que crear un servidor FTP para conseguir que los dos pudiéramos acceder al desarrollo de la aplicación y, por otro lado, un servidor WEB para poder observar los cambios en la web sin tener que estar de manera local en el servidor.

Una vez logrado el despliegue procedemos al desarrollo de una **Base de Datos**, explicada y detallada en el siguiente apartado, que permita una interacción simple y rápida. La base de datos está montada en **MySql** con acceso mediante una interfaz gráfica **PhpMyAdmin** .

A continuación comienza el desarrollo en sí de lo que sería la aplicación. Decididos a innovar comenzamos a formarnos en el framework Laravel, conocido como el Framework de los artesanos. Gracias a este Framework podemos desarrollar un código limpio y preciso.
Los requisitos para usarlo fueron tener una versión de _PHP 7.1.3_ o superior, habilitar las extensiones PDO, OpenSSL, Mbstring, Tokenizer, XML y la extensión para JSON y usar la última versión de Composer. **_Laravel_** nos da la opción de Eloquent, un gran ORM(Object-Relational mapping) que nos permite hacer implementaciones en nuestra Base de Datos de manera simple.
Para el desarrollo de las hojas de estilo, como explicaremos más adelante, hemos utilizado un framework llamado **PostCSS**. Para ejecutar este framework tuvimos que instalar **_Node.js_** y **_Gulp_**, junto a los plugins que expondremos en el apartado de interfaces. Tanto Node.js como Gulp fueron necesarios durante el desarrollo del proyecto, pero no se requieren para su puesta en marcha.

***

### Diseño de la base de datos
El diseño de nuestra base de datos cuenta con siete tablas que vamos a enumerar a continuación:
* Users.
* Amigos.
* Fiesta.
* Participar.
* Servicio.
* Contratar.
* Password reset.

La tabla users es en la que registraremos los usuario de nuestra web. Cuenta con los campos id, contraseña, nombre, apellidos, tipo, token, fecha de creación, fecha de modificación, si está activo o no, si es premium y el código de confirmación. Aquí, por lo tanto, no solo obtenemos la información básica del usuario, sino también si es premium, si es de tipo normal o empresa, o la fecha en que se registró. Siendo el id la clave primaria de la tabla.
En la tabla amigos registraremos la vinculación de dos usuarios como “amigos” dentro de la web, teniendo como campos las claves primarias de cada usuario, siendo la combinación de ambas la clave primaria de la tabla.
La tabla fiesta registra las fiestas creadas por los usuarios, teniendo como campos un id, nombre, dirección, fecha, hora, id del usuario que crea la fiesta, tipo, privada, fecha de creación y fecha de modificación. De esta manera registramos al dueño de la fiesta, el tipo de fiesta e incluso si es privada o pública, mediante un boolean. El id es la clave primaria de esta tabla.
La tabla participar enlaza a los las claves primarias de los usuarios que van a participar en una fiesta con la clave primaria de dicha fiesta, teniendo así una lista de los participantes de la fiesta.
La tabla servicio registra los servicios que un usuario de tipo empresa crea, teniendo como campos id, nombre, tipo, número máximo de personas para las que está pensado el servicio, id del usuario que crea el servicio, fecha de creación y fecha de modificación. De esta manera tenemos registrados datos como el tipo de servicio o el número de personas para el que está registrado, datos que nos ayudarán a ordenar y filtrar los servicios. El id es la clave primaria de esta tabla.
La tabla contratar registra la clave primaria de los servicios que con contratados por una fiesta, junto a la clave primaria de dicha fiesta, siendo una combinación de ambas la clave primaria de esta tabla.

***

### Diseño de las interfaces
Para el diseño de las interfaces del proyecto hemos hecho inicialmente un boceto a mano, el cual, seguidamente, convertimos en mockup con la ayuda del programa Adobe illustrator.
A continuación llevamos a cabo la maquetación del proyecto utilizando los siguientes lenguajes:

* HTML5
* CSS3
* Javascript

Hemos utilizado HTML5 para estructurar mejor, y de forma más clara, las diferentes partes de nuestra web. Desde el header, hasta el footer, pasando por las diferentes secciones. 
El CSS3 lo hemos elegido para dar estilos a nuestras plantillas HTML5 por la facilidad que nos ofrece con sus herramientas, que versiones anteriores de CSS no ofrecían. Para facilitar aún más la maquetación y el uso del CSS, hemos empleado el framework para hojas de estilo PostCSS,  que, con una serie de plugins, ofrece una serie de herramientas para un mejor rendimiento de nuestro trabajo a la hora de maquetar. Algunos de los plugins de PostCSS nos ayudan, por ejemplo, a colocar los prefijos en las propiedades CSS que lo requieran, para hacer de esta manera más compatible nuestra web con todos los navegadores. Otros plugins también nos ayudan a utilizar variables en nuestra hoja de estilos, pero de forma 100% compatible con todos los navegadores. Esta compatibilidad se debe a que PostCSS procesa nuestra hoja de estilos, con todas aquellas propiedades que no son propias de css(variables, mixins...) que hayamos empleado para hacerla, y la convierte en una hoja de estilos css normal para su mejor desempeño en los navegadores. De esta manera evitamos los riesgos de falta de compatibilidad con métodos nuevos de variables como las “css custom properties”, que aún no son aceptadas por todos los navegadores. Los plugins empleados en PostCSS para esta labor han sido:

* PostCSS-Import. Con el que podemos importar trozos de código CSS desde otro archivo, e implementarlo, formando un solo archivo.
* PostCSS-Mixins. Con este plugin podremos crear pequeños trozos de código css que podremos replicar a lo largo del archivo css.
* PostCSS-Nested. Este plugin nos permitirá anidar selectores css.
* PostCSS-simple-vars. Simple-vars nos permite usar sencillas variables declaradas con $ para facilitar el desarrollo del css.
* Autoprefixer. Autoprefixer, entre muchas funcionalidades, nos pone automáticamente los prefijos a aquellos estilos que los requieran para la compatibilidad de los diferentes navegadores.

Como técnica de maquetación hemos utilizado el FlexBox. Hemos elegido esta técnica por las grandes posibilidades que nos ofrece para ordenar el contenido, y su capacidad Responsive.
Con el fin de hacer la web más intuitiva y usable, hemos empleado Javascript  para darle animación a ciertas partes de la web. Esto lo hemos utilizado, sobretodo, en el despliegue y ocultación de ventanas modales y menús en tamaños de pantallas de tablet o inferior.
Hemos utilizado también en el Javascript para realizar las funciones de Ajax, para realizar consultas a la base de datos de forma asíncrona, y mostrarlas en pantalla sin necesidad de realizar una carga completa de una página.
Para realizar las tareas de Javascript con más fluidez, hemos utilizado la librería jQuery, que nos ofrece una serie de herramientas para realizar tareas de animación y maquetación de forma más rápida y eficiente.
Empleamos el motor de plantillas Blade para generar el contenido dinámico en nuestra web, por lo que no tiene una función directa en la maquetación, pero facilita el trabajo, por ejemplo, pudiendo importar trozos de código que serán iguales en diferentes partes de la web, como el header o el footer.
La web es completamente Responsive, facilitando así el uso de la web desde cualquier dispositivo.

***

### Páginas de Tie-Party
La página inicial es una landing page que tiene como objetivo principal mostrar al usuario en qué consiste nuestra web, qué ofrecemos al cliente, y conseguir convertir esa visita en un registro en nuestra web.
Por lo cual, en la primera vista de la página inicial encontraremos imágenes que nos ilustran de manera clara el tema de nuestra web, y un formulario de registro, abierto y desplegado, para no ofrecer ninguna dificultad al cliente a la hora de registrarse.
En las siguientes secciones mostraremos parte de las funcionalidades de nuestra web, y las posibilidades que ofrece.
Por último, en el footer, tenemos el acceso y registro de los usuarios de tipo empresa. Esto está colocado en el footer porque entendemos que un acceso que lo usarán menos usuarios, y por lo tanto queremos que sea un poco más oculto, para no dificultar el acceso al usuario estándar, que será el mayor flujo de clientes de nuestra web.
Desde el menú superior, o el del footer, podremos acceder a la página “Quiénes somos”, dónde podremos encontrar una página sencilla, de contenido directo y estático, dónde le contamos de forma clara y concisa al usuario un poco sobre “quién es” la empresa a la que está accediendo, con el fin de transmitir la confianza que queremos que el cliente tenga con nosotro a la hora de utilizar nuestra aplicación web.
También desde dichos menús podremos acceder a la página Contacto, dónde el usuario  podrá, a través de un formulario, enviarnos un mensaje y así ponerse en contacto con nosotros de forma fácil.
Una vez registrado, el usuario tendrá acceso a la vista del usuario, donde podrá ver de manera ordenada las fiestas en las que participa, ya sea como administrador de esta, o como invitado. Cuenta con un sidebar izquierdo donde tendrá acceso a informaciones más referidas al propio usuario, como perfil, amigos, solicitudes de amistad, etc., y un navegador superior, donde tendrá acceso a informaciones de fiestas, por ejemplo filtrar solo las que son creadas por el propio usuario, revisar las fiestas pasadas o crear nuevas fiestas. La vista del usuario de tipo empresa es similar a la del usuario estándar, con la salvedad de que en el sidebar dispone de opciones para crear y administrar sus servicios. La creación de fiestas y servicios se lleva a cabo con ventanas modales donde dispondremos de un formulario en el que se pedirán las diferentes informaciones necesarias para la creación de la fiesta o el servicio.
Si hacemos click en una de las fiestas, entraremos en la vista detalle de la fiesta, donde volveremos a disponer de un navegador superior, donde administraremos aspectos relacionados a los servicios que queremos contratar o hemos contratado para la fiesta, y un sidebar, donde tendremos acceso a edición de las informaciones básicas de la fiesta, como el nombre, fecha, etc.

***

### Manual de Usuario

Estimado usuario, todas las imágenes y procedimientos realizados en este manual pueden estar sujetos a cambios en un futuro.

Con el fin de facilitar el uso de la aplicación al usuario, decidimos crear este manual para evitar que el usuario se sienta perdido o disconforme con la aplicación.

**Inicio**
Para poder registrarnos con éxito en Tie-Party deberemos acceder a la página principal y en el menú superior encontraremos un pequeño formulario para iniciar sesión y otro para registrarnos como usuario.

**Usuario**
Procedemos a hacer un registro de usuario en el formulario de registro de la página principal.
El formulario nos pedirá los siguientes datos:
* Nombre
* Apellidos
* Email
* Contraseña
* Confirmación de contraseña


![Imagen de Registro](https://raw.githubusercontent.com/ocewen/tie-party/master/public/images/documentacion/registro.png)

El correo no tiene por qué ser real, debido a que el gestor de correo en uso actual es MailTrap.
Una vez insertados todos los datos procederemos a hacer click en el botón de ‘Registrarse’, que tendrá un aspecto como el de la imagen anterior.

Si alguno de los campos introducidos no es correcto nos saldrá un error en la validación del registro.

Al registrarnos con éxito nos llegará al correo un mensaje para verificar nuestra cuenta y poder ingresar en Tie-Party. También nos redirigirá a la página principal con un mensaje de estado.

![Imagen de Registro](https://raw.githubusercontent.com/ocewen/tie-party/master/public/images/documentacion/registro1.png)

Al hacer click en el correo de verificación volveremos a la pantalla principal con el siguiente mensaje.

![Imagen de verificación](https://raw.githubusercontent.com/ocewen/tie-party/master/public/images/documentacion/verify.png)

**Inicio de Sesión**
Una vez registrador y hayamos verificado el correo podemos iniciar sesión en la aplicación. Para ello introducimos nuestro correo y la contraseña en el login de la parte superior de la página. 

Podemos cerrar sesión de la misma manera una vez que la hayamos iniciado dándole click a nuestro nombre de usuario que aparece sustituyendo al login.

**Pantalla de Usuario**
Justo después de iniciar sesión la aplicación nos redirigirá a nuestra gestión de fiestas por lo que nos mostrará una pantalla como esta.

![Imagen de perfil](https://raw.githubusercontent.com/ocewen/tie-party/master/public/images/documentacion/panel.png)

En nuestra pantalla de gestión disponemos de un sidebar con las opciones:
* Amigos (usuarios en nuestra lista de amigos)
* Añadir amigos (enviar una petición de amistad a un usuario)
* Solicitudes de Amistad (solicitudes de amistad de otros usuarios)
* Ver Perfil (ver y modificar nuestro perfil)
* Salir (desconectarse)

También disponemos de un Nav con las opciones:
* Todas las fiestas (todas las fiestas, ya sean propias o fiestas en las que participamos)
* Mis fiestas (lista de tus fiestas)
* Buscar fiesta (buscar una fiesta por nombre)
* Participo (lista de fiestas en las que participas)
* Fiestas pasadas (fiestas que ya tuvieron su celebración en el pasado y asististe)
* Invitaciones (invitaciones a fiestas privadas)
* Botón + (crear una nueva fiesta)

**Gestión del Usuario**
Si hacemos click en ver perfil nos llevará a una pestaña en la que podemos editar nuestro nombre y apellidos, nuestras contraseñas o seleccionar una foto de perfil.


![Imagen de perfil](https://raw.githubusercontent.com/ocewen/tie-party/master/public/images/documentacion/perfil.PNG)

Podemos volver hacia atrás haciendo click en el Nav en la opción Todas las Fiestas.

Si hacemos click en añadir amigos nos saldrá un formulario de búsqueda que se autocompleta según lo que estemos escribiendo, para así agilizar la búsqueda de usuario a usuario.

El enlace amigos nos mostrará una lista de todos los usuarios que son nuestros amigos actualmente.

Aquí podremos eliminarlos de nuestra lista de  amigos o mantenerlos para luego invitarlos a nuestra fiesta.

La opción de solicitudes de amistad nos avisará si tenemos una nueva solicitud de amistad mediante un círculo con el color de la empresa. En el interior llevará un número representativo de el número de solicitudes pendientes que tenemos.


![Imagen de verificación](https://raw.githubusercontent.com/ocewen/tie-party/master/public/images/documentacion/amigos.PNG)


![Imagen de verificación](https://raw.githubusercontent.com/ocewen/tie-party/master/public/images/documentacion/solivitud.PNG)

**Creación y gestión de una Fiesta**
Si hacemos click en el botón se nos abrirá una ventana modal en la que aparecerá un formulario para insertar los primeros datos de nuestra fiesta.


![Imagen de verificación](https://raw.githubusercontent.com/ocewen/tie-party/master/public/images/documentacion/fiesta.png)

Insertamos un nombre para nuestra fiesta y seleccionamos un tipo de ocasión.


![Imagen de verificación](https://raw.githubusercontent.com/ocewen/tie-party/master/public/images/documentacion/nuevafiesta.PNG)

Una vez dado click en crear fiesta nos devolverá a la vista genérica de usuario, pero esta vez con una novedad, ¡la fiesta está ahí!

Al ser creada por nosotros aparecerá una corona para indicar que es propia. También se dispondrá de un botón de editar o borrar la fiesta (Si no se dispone de Tie-Party Premium Access el usuario sólo podrá tener activas dos fiestas simultáneamente).


![Imagen de verificación](https://raw.githubusercontent.com/ocewen/tie-party/master/public/images/documentacion/fiesta1.PNG)

Vamos a hacer click en nuestra fiesta o en el botón de editar para editar nuestra fiesta, ¡Las fiestas sin descripción y con la foto predeterminada de Tie-Party no llaman la atención!

Al entrar en la gestión de nuestra fiesta dispondremos de los siguientes accesos:


![Imagen de verificación](https://raw.githubusercontent.com/ocewen/tie-party/master/public/images/documentacion/gestionfiesta.PNG)

Un Nav en el que gestionar los servicios ofrecidos por las empresas, un sidebar en el que podemos obtener todos los datos de la fiesta, programarla y volver a nuestro perfil global.

En la lista central nos encontramos ante los invitados que asistirán a la fiesta, que se mostrarán como la lista de amigos, a los cuales podremos revocarle el acceso a la fiesta.

Si abrimos servicios nos saldrán todos los servicios que hemos contratado.

La lista de Herramientas son unas herramientas ofrecidas gratuitamente por gentileza de Tie-Party.


![Imagen de verificación](https://raw.githubusercontent.com/ocewen/tie-party/master/public/images/documentacion/servicio.PNG)

Si damos a todos los servicios en el Nav saldrá una lista de todos los servicios ofrecidos con su descripción como por ejemplo un DJ para nuestras bodas el cual podremos añadirlo a nuestra fiesta dándole al botón de +.


Si hacemos click en la opción de programar nos permitirá subir una foto para nuestra fiesta, establecer una fecha y hora y una dirección.

**Empresa**
Para poder registrarse como empresa tenemos que dirigirnos a la página principal de Tie-Party y una vez allí bajar hasta el footer y tendremos nuestro formulario de registro y nuestro acceso para empresa.


![Imagen de verificación](https://raw.githubusercontent.com/ocewen/tie-party/master/public/images/documentacion/empresa.PNG)

Al hacer login como empresa nos redirigirá a una pantalla parecida a la de los usuarios estándar, pero con diferentes acciones.
Cuando éramos usuarios premium nuestro marco de foto nos lo indicaba con una corona, en este caso, al ser empresa nuestro identificativo son unos engranajes con el color de la empresa.

Podemos ver nuestra lista de servicios ofrecidos en los cuales podemos hacer click para editarlos o en el botón X  para eliminarlos.

En el sidebar disponemos de la edición de nuestro perfil de empresa y nuestra creación de servicios. Los servicios siguen una creación similar a las fiestas.

En peticiones los usuarios mandan a las empresas pedidos para que las empresas gestionen si pueden crear esos servicios o no.

En servicios pendientes las empresas pueden cancelar los servicios de las fiestas.

***

### Tie-Party Premium
Si no dispones de Tie-Party Premium sólo podrás tener dos fiestas activas al mismo tiempo.

En tu perfil de usuario dispones de un enlace para hacerte usuario premium. Este enlace te llevará a la plataforma de pago PayPal que, tras efectuar el pago te redirigirá a la aplicación de nuevo con tu estado de premium y tu corona en tu perfil.

***

### Bibliografía

* [https://postcss.org/](https://postcss.org/)
* [https://escuela.it/](https://escuela.it/)
* [https://css-tricks.com/](https://css-tricks.com/)
* [https://dev.mysql.com/doc/refman/8.0/en/](https://dev.mysql.com/doc/refman/8.0/en/)
* [https://github.com/postcss/postcss/blob/master/docs/plugins.md](https://github.com/postcss/postcss/blob/master/docs/plugins.md)
* [https://laravel.com/docs/5.6](https://laravel.com/docs/5.6)
* [https://vuejs.org/v2/guide/](https://vuejs.org/v2/guide/)
* [https://laravel.com/docs/5.6/blade](https://laravel.com/docs/5.6/blade)
* [https://laravel.com/docs/5.6/eloquent](https://laravel.com/docs/5.6/eloquent)
