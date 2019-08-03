# Servidor Web
En esta sección instalaremos un **Servidor Web** en _Windows Server 2019_.

## Índice
1. [IIS & GUI](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#iis--gui)
2. [Instalación Paso a Paso](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#instalaci%C3%B3n-paso-a-paso)  
    2.1 [Paso 1: Abrir la app de Administrador del Servidor](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#paso-1-abrir-la-app-de-administrador-del-servidor)  
    2.2 [Paso 2: Agregar una Característica al Servidor](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#paso-2-agregar-una-caracter%C3%ADstica-al-servidor)  
    2.3 [Paso 3: Tipo de Instalación](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#paso-3-tipo-de-instalaci%C3%B3n)  
    2.4 [Paso 4: Servidor de Destino](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#paso-4-servidor-de-destino)  
    2.5 [Paso 5: Roles del Servidor](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#paso-5-roles-del-servidor)  
    2.6 [Paso 6: Características Adicionales](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#paso-6-caracter%C3%ADsticas-adicionales)  
    2.7 [Paso 7: Información sobre IIS](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#paso-7-informaci%C3%B3n-sobre-iis)  
    2.8 [Paso 8: Servicios Adicionales](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#paso-8-servicios-adicionales)  
    2.9 [Paso 9: Instalación](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#paso-9-instalaci%C3%B3n)
3. [Información Adicional](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#informaci%C3%B3n-adicional)  
    3.1 [Prueba de Funcionamiento](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#prueba-de-funcionamiento)  
    3.2 [Ruta del Servidor Web](https://github.com/instituto-juan-xxiii/sistemas-operativos-2019/wiki/Servidor-Web-en-Windows-Server-con-GUI:-IIS#ruta-del-servidor-web)




## 1. IIS & GUI
Para poder montar un **servidor web**, *Windows Server* dispone de una característica/funcionalidad nativa llamada Internet Information Services (IIS), la cual cubriremos en el presente tutorial.
Lo instalaremos mediante la interfaz gráfica del programa **"Administrador del Servidor"** de _Windows_.


## 2. Instalación Paso a Paso 

### Paso 1: Abrir la app de Administrador del Servidor
Icono del programa:  
![Icono Administrador del Servidor](https://i.imgur.com/75p13hR.png?1)  
Lo abriremos desde el menú inicio de Windows.
![Administrador del Servidor de Windows](https://i.imgur.com/Bn7EAwJ.png?1)

### Paso 2: Agregar una Característica al Servidor
Nos dirigimos a la opción agregar roles y características.
![Agregar roles y características](https://i.imgur.com/wevDeq2.png)

### Paso 3: Tipo de Instalación
Dejamos seleccionada la opción por defecto, "Instalación basada en características o en roles".  
![Tipo de instalación](https://i.imgur.com/pGNGMc2.png)

### Paso 4: Servidor de Destino
También dejamos seleccionada la opción por defecto, la cual debería ser nuestra PC.  
![Servidor de destino](https://i.imgur.com/DBimkaG.png)

### Paso 5: Roles del Servidor
En esta interfaz tenemos que seleccionar todas los roles de servidor que necesitemos, pero para levantar un **servidor web** solamente marcamos la opción Servidor Web (IIS). Luego nos debería aparecer una ventana para confirmar si queremos agregar las dependencias necesarias, las aceptamos agregando esas características.  
![Roles del servidor](https://i.imgur.com/b33Tesc.png)   
![Dependencias](https://i.imgur.com/vAbL576.png)

### Paso 6: Características Adicionales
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


## 3. Información Adicional

### Prueba de Funcionamiento
Si escribimos "localhost" en el navegador, deberíamos visualizar la página de bienvenida de IIS del servidor.   
![localhost](https://i.imgur.com/7j2o3S9.png)

### Ruta del Servidor Web
La ruta de archivos del servidor es la siguiente:      
C:\inetpub\wwwroot <br><br>
![Ruta de servidor](https://i.imgur.com/QM0yoqj.png)     
Allí podremos comenzar a colocar los archivos del sitio web que realicemos. Normalmente iniciamos con un index.html.
![Página de prueba](https://i.imgur.com/iIwoNOK.png)

