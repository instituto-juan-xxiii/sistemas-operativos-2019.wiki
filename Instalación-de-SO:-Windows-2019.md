# Windows 2019

## Sobre el sistema operativo

### [Características Generales](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Windows-Server)

### [Versiones / Ediciones / Licencias disponibles](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Versiones-y-Licencia-Windows-2019)

### [Usos Típicos](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Usos-T%C3%ADpicos-De-Windows)

## Instalación básica paso a paso
Paso 1

Una vez descarguemos la imagen ISO, procedemos a grabarla en un DVD o USB booteable y debemos configurar el orden de arranque del equipo desde la unidad de CD o USB en el BIOS o UEFI:
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-96954000-1521735943.png)

Paso 2

Una vez iniciemos el proceso de arranque veremos la siguiente ventana de Windows Server 2019. Allí el sistema estará en el idioma que hemos descargado y sera posible configurar detalles como su hora, moneda o teclados.
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-20051100-1521735943_thumb.png)

Paso 3

Pulsamos en Siguiente y sera desplegada esta ventana. Allí podemos notar que el titulo aun no indica la versión de Windows Server usada, recordemos que en 2016 se indica Windows Server 2016.
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-33589500-1521735942_thumb.png)

Paso 4

Podemos pulsar en Reparar equipo para llevar a cabo tareas de administración, pero tratándose de una nueva instalación pulsamos en el botón Instalar ahora y sera desplegado esto:
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-55353000-1521735941_thumb.png)

Paso 5

Una vez concluya esto, sera desplegada esta ventana donde ingresaremos la clave del producto ofrecida por Microsoft o bien, si no la tenemos, dar clic en la línea No tengo clave de producto:
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-80620300-1521735940_thumb.png)

Paso 6

Para instalar, se debe seleccionar cualquiera de las opciones que no diga (experiencia de escritorio):
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-05712100-1521735939_thumb.png)

Paso 7

Una vez seleccionada la edición deseada, pulsamos en Siguiente y debemos aceptar los términos de la licencia de Windows:
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-30147600-1521735938_thumb.png)

Paso 8

Nuevamente pulsamos en Siguiente y ahora debemos definir el tipo de tarea a realizar donde podemos:
Actualizar si contamos con un sistema ya existente
Personalizar la instalación donde sera posible seleccionar el disco donde se instalará el sistema operativo o bien particionar el mismo según sea necesario.
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-98682800-1521735935_thumb.png)

Paso 9

Para este caso seleccionamos Personalizada y veremos lo siguiente:
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-25846700-1521735935_thumb.png)

Paso 10

Seleccionamos nuestro disco y si deseamos crear una partición, lo cual es altamente recomendado, pulsamos sobre la línea Nuevo e ingresaremos el tamaño en MB de la partición deseada:
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-48826400-1521735934_thumb.png)

Pulsamos en Aplicar y veremos el siguiente mensaje. Pulsamos en Aceptar para salir de este.
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-71718600-1521735933_thumb.png)

Paso 11

Veremos la nueva partición creada, donde instalaremos Windows Server 2019, y automáticamente el sistema crea una nueva partición reservada para sí:
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-96736100-1521735932_thumb.png)

Pulsamos en Siguiente e iniciara el proceso de instalación de Windows Server 2019:
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-22947800-1521735932_thumb.png)

Paso 12

Una vez el proceso de instalación concluya, el sistema debe ser reiniciado:
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-50365100-1521735931_thumb.png)

Durante este proceso se concluirá la instalación de Windows Server 2019:
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-19655500-1521735931_thumb.png)

Paso 13

Configuramos la contraseña de administrador:
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-44913400-1521735929_thumb.png)

Pulsamos en Finalizar y podremos ver el tradicional acceso a Windows Server:
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-17162500-1521735929_thumb.jpg)

Paso 14

Una vez accedamos a Windows Server 2019 automáticamente sera iniciado el Administrador del servidor el cual todos conocemos para llevar a cabo tareas de gestión sobre el servidor:

![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-05418300-1521735928_thumb.png)

Podremos usar el comando winver para conocer la build inicial de Server 2019 la cual es 17623.
![](https://www.solvetic.com/uploads/monthly_03_2018/tutorials-7463-0-96995900-1521735926_thumb.png)

Ahora, estaremos en la capacidad de probar a fondo esta nueva edición de Windows Server 2019 y así conocer antes que los demás todas sus novedades.


### Con interfaz gráfica

### Solo terminal

## Particionado manual

## Configurar fecha, hora y zona horaria

### Por linea de comandos

 Para la configuración de lo que lleva Fecha y Hora y Zona Horaria se debe ingresar a la consola donde se ejecuta el comando Sconfig.cmd, al pulsar Enter se despliegan una lista de opciones donde al ingresar el 9 te abrirá una ventana donde se puede modificar la Fecha y Hora, Zona Horaria y también aplicar sus cambios.

![](https://www.solvetic.com/uploads/monthly_09_2017/tutorials-9832-0-76373200-1504855504_thumb.png)

### [Por interfaz gráfica](./Establecer-la-configuración-de-hora-y-fecha-desde-la-interfaz-en-Windows-Server-2019)

## Configurar red y hostname

### Por linea de comandos

### [Por interfaz gráfica](./Configuracion-de-Hostname-y-Red:-Windows-Server-2019-(GUI))

## Instalación de un servidor web IIS

### Por linea de comandos

### [Por interfaz gráfica](./Instalación-de-un-servidor-web-IIS)