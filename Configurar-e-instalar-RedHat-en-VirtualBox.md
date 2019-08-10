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

