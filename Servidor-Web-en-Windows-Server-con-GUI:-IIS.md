# Servidor Web
En esta sección instalaremos un **Servidor Web** en _Windows Server 2019_.

## Índice
1. [IIS & GUI](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#iis--gui)
2. [Instalación Paso a Paso](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#instalaci%C3%B3n-paso-a-paso)<br>
    2.1 [Paso 1: Abrir la app de Administrador del Servidor](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#paso-1-abrir-la-app-de-administrador-del-servidor)<br>
    2.2 [Paso 2: Agregar una Característica al Servidor](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#paso-2-agregar-una-caracter%C3%ADstica-al-servidor)
<br>
    2.1 [Paso 1: Abrir la app de Administrador del Servidor](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#paso-1-abrir-la-app-de-administrador-del-servidor)<br>
    2.2 [Paso 2: Agregar una Característica al Servidor](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#paso-2-agregar-una-caracter%C3%ADstica-al-servidor)
<br>
    2.1 [Paso 1: Abrir la app de Administrador del Servidor](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#paso-1-abrir-la-app-de-administrador-del-servidor)<br>
    2.2 [Paso 2: Agregar una Característica al Servidor](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#paso-2-agregar-una-caracter%C3%ADstica-al-servidor)
<br>


## IIS & GUI
Para poder montar un **servidor web**, Windows Server tiene una característica/funcionalidad nativa llamada Internet Information Services (IIS), que se utiliza para crear un **servidor web**.
Lo instalaremos mediante la interfaz gráfica del programa "Administrador del Servidor" de Windows.


## Instalación Paso a Paso 

### Paso 1: Abrir la app de Administrador del Servidor
Icono del programa:  
![Icono Administrador del Servidor](https://i.imgur.com/75p13hR.png?1)  
Lo abriremos desde el menú inicio de Windows.
![Administrador del Servidor de Windows](https://i.imgur.com/Bn7EAwJ.png?1)

### Paso 2: Agregar una Característica al Servidor
Nos dirigimos a la opción agregar roles y características.
![Agregar roles y características](https://i.imgur.com/wevDeq2.png)

### Paso 3: Tipo de instalación
Dejamos seleccionada la opción por defecto, "Instalación basada en características o en roles".  
![Tipo de instalación](https://i.imgur.com/pGNGMc2.png)

### Paso 4: Servidor de destino
También dejamos seleccionada la opción por defecto, la cual debería ser nuestra PC.  
![Servidor de destino](https://i.imgur.com/DBimkaG.png)

### Paso 5: Roles del servidor
En esta interfaz tenemos que seleccionar todas los roles de servidor que necesitemos, pero para levantar un **servidor web** solamente marcamos la opción Servidor Web (IIS). Luego nos debería aparecer una ventana para confirmar si queremos agregar las dependencias necesarias, las aceptamos agregando esas características.  
![Roles del servidor](https://i.imgur.com/b33Tesc.png)   
![Dependencias](https://i.imgur.com/vAbL576.png)

### Paso 6: Características adicionales
Si no necesitamos ninguna característica más, simplemente continuamos.  
![Características adicionales](https://i.imgur.com/KokdY1X.png)

### Paso 7: Información sobre IIS
Esta interfaz nos brinda información sobre un servidor IIS, leemos y avanzamos a la siguiente.  
![Información adicional](https://i.imgur.com/5Kl2Ztc.png)

### Paso 8: Servicios Adicionales
Aquí dejaremos marcadas las opciones por defecto, y si necesitamos alguna de las funcionalidades de servidor que se muestran en la lista, la seleccionamos y avanzamos.  
![Servicios Adicionales](https://i.imgur.com/DGDl1TT.png)

### Paso 9: Instalación
Simplemente hacemos click en instalar y esperamos.  
![Instalación](https://i.imgur.com/fU60Ao4.png)   
![Final de la instalación](https://i.imgur.com/Y2mkBhS.png)   
Una vez finalizada la instalación, el **servidor web** ya es completamente _funcional_.


## Información Adicional:

### Prueba de funcionamiento
Si escribimos "localhost" en el navegador, deberíamos visualizar la página de bienvenida de IIS del servidor.   
![localhost](https://i.imgur.com/7j2o3S9.png)

### Ruta del Servidor Web:
La ruta de archivos del servidor es la siguiente:      
C:\inetpub\wwwroot    
![Ruta de servidor](https://i.imgur.com/QM0yoqj.png)     
Allí podremos comenzar a colocar los archivos del sitio web que realicemos. Normalmente iniciamos con un index.html.
![Página de prueba](https://i.imgur.com/iIwoNOK.png)

