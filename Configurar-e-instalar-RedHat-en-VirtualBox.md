# ¿Como creo y configuro una nueva maquina virutal?
Estoy muy simple, una ves abierto VirtualBox:

(Imagen 1)

Solo tenemos que darle a nueva maquina para que nos abra el asistente que nos permitira crear nuestra maquina virtual:

(Imagen 2)

En nuestro caso llamaremos nuestra maquina virutal RedHat, y como le colocamos este nombre, VirtualBox nos selecciona el sistema operativo a instalar de forma automatica. En caso que le coloquemos otro nombre nos tendremos que asegurar de seleccionar el sistema operativo de forma correcta, el cual en nuestro caso seria RedHat de 64 bits.

(Imagen 3)

Al darle siguiente veremos que nos pide configurar la memoria RAM que tendra la maquina virutal disponible, nuestra recomendacion es no colocarle mas del 50% de la RAM que tiene nuestra maquina real en la cual estamos virtualizando para evitar el overflow de la RAM.
Una vez que configuramos la cantidad de memoria RAM que tendra la maquina virtual, tendremos que configurar el disco duro o lugar de almacenamiento que tendra nuestra maquina virual:

(Imagen 4)

En esta parte podremos elegir si no queremos crear un disco duro virtual (Lo cual usariamos en el caso que usemos un disco o pendrive externo como disco duro), si queremos crear un disco duro virtual o si queremos usar un disco duro virtual que allamos creado antes. En nuestro caso, crearemos un nuevo duro virtual, ya que no tenemos uno ya creado y no vamos a usar un disco duro o pendrive externo para correr la maquina virtual.

(Imagen 5)

Al crear un disco duro virtual, veremos este asistente, el cual nos preguntara que tipo de archivo queremos que nuestro disco duro virtual. Ahora aqui en parte depende de que programa accedera a la maquina virtual, en nuestro dejamos el VDI (VirtualBox Disk Image) ya que estaremos usando VirtualBox, pero si queremos en algun momento usar otro programa o usar la maquina virtual en nuestra maquina realmente usaremos la otra (Ejemplo: Si necesitamos hacer algo en la maquina virtual que requiera todo el poder de una computadora verdadera).

(Imagen 6)

Debido a que es un disco virtual, no es necesario tener que reservar el espacio en el disco duro de nuestra computadora de una, si que podemos reservarlo dinamicamente, es decir, que solo ocupara el espacio necesario en nuestro disco a medida que se valla lleanndo de archivos. Es muy raro que se cambie esta opcion, al menos (Y como se dijo antes) se quiera correr a futuro la maquina virtual en una de verdad.

(Imagen 7)

Esta parte no requiere mucha explicacion, aqui colocamos el tamaño que tendra el disco duro virtual, siempre hay que tener en cuenta (Mas si usamos el modo reservado dinamicamente) de tener suficiente espacio en el disco duro para el disco duro virtual que vallamos a crear.
Cuando le damos a crear, la maquina esta lista, pero faltaria solo colocar nuestra imagen de disco el cual tiene el instalador de RedHat, para hacer esto, le damos a configuracion (El cual se encuentra en cerca del boton de nuevo), el cual nos abrira el menu de configuracion:

(Imagen 8)

En este menu nos diirigimos al almacenamiento:

(Imagen 9)

Aqui lo que haremos en donde dice "Controlador: IDE", hacer click en el disco que tiene un +. Lo cual nos abre esta ventana:

(Imagen 11)

Aqui le daremos a agregar, lo cual nos abrira el sigueinte pop-up:

(Imagen 10)

Aqui le daremos a seleccionar disco, el cual nos abre una ventana con los archivos en nuestra computadora. Buscamos en donde se encuentra nuestra ISO y luego aceptar. Nos deberia traer nuestro disco ahora para seleccionar:

(Imagen 12)

Seleccionamos el disco y luego el boton seleccionar. Una vez hecho esto, el menu deberia quedarnos algo asi:

(Imagen 13)

Si vemos nuestro disco es que lo hemos configurado bien, solo queda darle aceptar y luego ya podemos darle a iniciar para que arranque nuestra maquina virtual. 

# Inicie la maquina virtual ¿Como instalo RedHat?
Es bastante facil de hacer esto, ya que una vez que le dimos a inicar nos aparecera la siguiente pantalla:

(Imagen 14)

Aqui solo le daremos a enter para que inicie y cargue el instalador, como se muestra aqui:

(Imagen 15)

Una vez que termine de cargar los archivos que requiere, nos mostrara el instalador en si, el cual nos preguntara el idioma y dialecto/pais en la que estamos:

(Imagen 16)

Una vez que le demos a continuar nos aparecera las otras opciones de configuracion:

(Imagen 17)

Aqui vemos como se divide en forma de columnas las configuraciones, la columna de regionalización permite cambiar el teclado, el idioma y la fecha/hora, en la columna de software podemos ver la fuente de instalación (El cual generalmente no se toca ya que estamos corriendo el instalador en si desde ahi) y el menu de seleccion de software:

(Imagen 18) 

Aqui podemos seleccionar que configuracion de entorno tenemos y que software adicional se le puede instalar a el entorno que hemos seleccionado (Este adicional nos permite a futuro configurar los servicios que el servidor va a dar). 

(Imagen 17)

Continuando con las columnas, podemos ver la columna de sistema, en el cual podemos ver el destino de la instalaación:

(Imagen 19)

Aqui es recomendable realizar la configuración de almacenamiento personalizada, dejando el sistema operativo en una particion y los datos por otro (Y obviamente configurando las distintas particiones necesarias para que Linux funcione, como ejemplo la particion swap).

(Imagen 17)

Siguiendo en la columna de sistema, tenemos KDUMP, el cual es un volcado de memoria que se realizaria en forma automatica en caso que el kernel falle, luego la configuracion de red (Que en este caso y de forma general en servidores de red  es por cable y las maquinas virtuales son por cable ya que se emula la conexion). La politica de seguridad: 

(Imagen 22)

Es la configuracion de los estandares y medidas de seguridad que se toma en el servidor, este varia segun el tipo de servidor y la informacion que se valla a almacenar en el, a mas sensible es la informacion, mas seguridad se debe tener.
En el propocito del sistema: 

(Imagen 23)

Podemos seleccionar el rol que tendra el servidor, el acuerdo del servicio con RedHat (El cual es la parte paga de RedHat aunque se puede usar de forma gratuita si uno no compra el soporte) y luego el uso que se le va a dar al servidor (Esto es mas que nada por legalidades o regulaciones, el cual puede ser requerido o no dependiendo del pais y/o estado en el que uno se encuentre).
Una vez configurado todo esto, el boton de instalacion se nos habilita y podemos continuar con la isntalacion:

(Imagen 24)

(Imagen 25)

Cuando se este instalando RedHat, nos pedira que configuremos un usuario y la contraseña del usuario root. El usuario root: 

(Imagen 26)

La confirmacion de la contraseña es necesaria ya que no nos podemos equivocar, ya que el usuario root es el unico que puede realizar cambios profundos en el kernel. No hay que confundirse con el usuario adminsitrador, el cual tiene cierto control en el sistema pero no a tal nivel como el usuario root.

(Imagen 27)

El "Crear usuario" lo que hace es que crea un usuario estandart, para que cualquiera autorizado, o el primer autorizado pueda acceder al servidor, sin necesidad de pasar la contraseña root para ello.

(Imagen 28)

Cuando se nos complete la isntalacion, el boton de reiniciar pasara azul. PERO ANTES de darle, hay que retirar el disco, dando en el menu de maquina y expuslandolo. Una vez hecho esto, ya le damos a reiniciar y estaremos ya en RedHat

