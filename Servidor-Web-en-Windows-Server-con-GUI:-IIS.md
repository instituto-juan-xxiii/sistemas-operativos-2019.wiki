# <u>Servidor Web</u>
En esta sección instalaremos un **Servidor Web** en _Windows Server 2019_.


## IIS & GUI
Para poder montar un **servidor web**, Windows Server tiene una característica/funcionalidad nativa llamada Internet Information Services (IIS), que se utiliza para crear un **servidor web**.
Lo instalaremos mediante la interfaz gráfica del programa "Administrador del Servidor" de Windows.


## Instalación Paso a Paso 

### Paso 1: Abrir la app de Administrador del Servidor
Icono del programa:<br>
![Icono Administrador del Servidor](https://i.imgur.com/75p13hR.png?1)<br>
Lo abriremos desde el menú inicio de Windows.
![Administrador del Servidor de Windows](https://i.imgur.com/Bn7EAwJ.png?1)

### Paso 2: Agregar una Característica al Servidor
Nos dirigimos a la opción agregar roles y características.
![Agregar roles y características](https://i.imgur.com/wevDeq2.png)

### Paso 3: Tipo de instalación
Dejamos seleccionada la opción por defecto, "Instalación basada en características o en roles".<br>
![Tipo de instalación](https://i.imgur.com/pGNGMc2.png)

### Paso 4: Servidor de destino
También dejamos seleccionada la opción por defecto, la cual debería ser nuestra PC.<br>
![Servidor de destino](https://i.imgur.com/DBimkaG.png)

### Paso 5: Roles del servidor
En esta interfaz tenemos que seleccionar todas los roles de servidor que necesitemos, pero para levantar un **servidor web** solamente marcamos la opción Servidor Web (IIS). Luego nos debería aparecer una ventana para confirmar si queremos agregar las dependencias necesarias, las aceptamos agregando esas características.<br>
![Roles del servidor](https://i.imgur.com/b33Tesc.png) <br>
![Dependencias](https://i.imgur.com/vAbL576.png)

### Paso 6: Características adicionales
Si no necesitamos ninguna característica más, simplemente continuamos.<br>
![Características adicionales](https://i.imgur.com/KokdY1X.png)

### Paso 7: Información sobre IIS
Esta interfaz nos brinda información sobre un servidor IIS, leemos y avanzamos a la siguiente.<br>
![Información adicional](https://i.imgur.com/5Kl2Ztc.png)

### Paso 8: Servicios Adicionales
Aquí dejaremos marcadas las opciones por defecto, y si necesitamos alguna de las funcionalidades de servidor que se muestran en la lista, la seleccionamos y avanzamos.<br>
![Servicios Adicionales](https://i.imgur.com/DGDl1TT.png)

### Paso 9: Instalación
Simplemente hacemos click en instalar y esperamos.<br>
![Instalación](https://i.imgur.com/fU60Ao4.png) <br>
![Final de la instalación](https://i.imgur.com/Y2mkBhS.png) <br>
Una vez finalizada la instalación, el **servidor web** ya es completamente _funcional_.


## Información Adicional:

### Prueba de funcionamiento
Si escribimos "localhost" en el navegador, deberíamos visualizar la página de bienvenida de IIS del servidor. <br>
![localhost](https://i.imgur.com/7j2o3S9.png)

### Ruta del Servidor Web:
La ruta de archivos del servidor es la siguiente: <br> <br>
C:\inetpub\wwwroot <br> <br>
![Ruta de servidor](https://i.imgur.com/QM0yoqj.png) <br><br>
Allí podremos comenzar a colocar los archivos del sitio web que realicemos. Normalmente iniciamos con un index.html. <br> <br>
![Página de prueba](https://i.imgur.com/iIwoNOK.png)

