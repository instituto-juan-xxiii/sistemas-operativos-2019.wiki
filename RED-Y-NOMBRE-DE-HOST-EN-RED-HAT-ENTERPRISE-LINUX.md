# RED & NOMBRE DE HOST
Para configurar funciones de red básicas para su sistema, seleccione Red y nombre de host en la pantalla Resumen de la instalación.
### Importante
Cuando Red Hat Enterprise Linux 7 termine y el sistema se arranque por primera vez, se activarán las interfaces de red que haya configurado durante la instalación. Sin embargo, la instalación no le pedirá que configure interfaces de red en rutas de instalación comunes, como – por ejemplo, cuando instala Red Hat Enterprise Linux desde un DVD en un disco duro local.
Cuando instale Red Hat Enterprise Linux 7 desde de una fuente de instalación local a un dispositivo de almacenamiento local, asegúrese de configurar al menos una interfaz de red manualmente si necesita acceso a la red cuando el sistema se arranque por primera vez. Cuando edite la configuración, también tendrá que establecer la conexión para que se conecte automáticamente tras el arranque.
El programa de instalación detecta automáticamente las interfaces accesibles a nivel local, que no se pueden agregar ni quitar manualmente. Las interfaces detectadas se muestran en el panel izquierdo. Haga clic en una interfaz de la lista para ver a la derecha más detalles sobre ella. Para activar o desactivar una interfaz de red, mueva el interruptor de la esquina superior derecha de la pantalla a la posición de ACTIVADA o DESACTIVADA.
![](https://access.redhat.com/webassets/avalon/d/Red_Hat_Enterprise_Linux-7-Installation_Guide-es-ES/images/c00c43cd13cc1ef82d0a5f44338c2603/networkconfig.png)
## Pantalla Configuración de red y nombre de host
Bajo la lista de conexiones, introduzca un nombre de host para este equipo en el campo Nombre de host. El nombre de host puede ser un nombre de dominio completamente calificado (FQDN) con el formato nombre de host.nombre de dominio o un nombre corto de host con el formato nombre de host. Muchas redes tienen un servicio de protocolo de configuración dinámica de hosts (DHCP) que automáticamente proporciona un nombre de dominio a los sistemas conectados. Para permitir que el servicio DHCP asigne un nombre de dominio a esta máquina, indique únicamente el nombre corto de host.
### Importante
Si desea asignar manualmente el nombre de host, asegúrese de que no utiliza un nombre de dominio que no se le haya delegado, ya que ello podría provocar que los recursos de la red no estuvieran disponibles.
Cuando haya terminado de configurar la red, haga clic en Listo para volver a la pantallaResumen de la instalación.
##  Editar conexiones de red
Esta sección únicamente detalla los ajustes más importantes para una conexión por cable típica usada durante la instalación. Muchas de las opciones disponibles no se deben cambiar en la mayoría de casos de instalación y no se conservan en el sistema instalado. La configuración de otros tipos de redes es muy parecida, aunque los parámetros de configuración específicos son necesariamente distintos.
Para configurar una conexión de red manualmente, haga clic en el botón Configurar de la esquina inferior derecha de la pantalla. Aparecerá un cuadro de diálogo donde podrá configurar la conexión seleccionada. Las opciones de configuración que se presenten dependerán de si la conexión es por cable, inalámbrica, banda ancha móvil, VPN o DSL. Esta guía no ofrece una descripción completa de todas las posibles configuraciones en la sección Red del cuadro de diálogo Ajustes.
Las opciones de configuración de red más importantes a considerar durante la instalación son:
* Marque la cajilla de verificación Conectarse automáticamente a esta red cuando esté disponible para usar la conexión cada vez que arranque el sistema. Usted puede utilizar más de una conexión automática. Esta configuración se traspasa al sistema instalado.
![](https://access.redhat.com/webassets/avalon/d/Red_Hat_Enterprise_Linux-7-Installation_Guide-es-ES/images/f15f8cbc2c728bcc58941459eae4b363/network-connections-general.png)
## Figura 11.12. Funcionalidad de autoconexión de red
* De forma predeterminada, el servicio DHCP de la red configura automáticamente los parámetros de IPv4. Al mismo tiempo, la configuración de IPv6 se establece en el método Automático. Esta combinación es adecuada para la mayoría de casos de instalación y por lo general no requiere ningún cambio.
![](https://access.redhat.com/webassets/avalon/d/Red_Hat_Enterprise_Linux-7-Installation_Guide-es-ES/images/873575e0b335aecf39ffdfaf2cdfe351/network-connections-ipv4-ipv6.png)
## Parámetros de protocolo IP
* Seleccione la cajilla de verificación Usar la conexión solo para recursos en esta red para restringir las conexiones únicamente a la red local. Estos parámetros se transferirán al sistema instalado y aplica a toda la conexión. Incluso puede ser seleccionado si no han sido configuradas las rutas adicionales.
![](https://access.redhat.com/webassets/avalon/d/Red_Hat_Enterprise_Linux-7-Installation_Guide-es-ES/images/13ae4063a28566c903b4b2112f1f13ac/network-connections-ipv4-manual-routes.png)
## Configuración de rutas IPv4
Cuando haya terminado de editar la configuración de red, haga clic en Guardar para guardar la nueva configuración. Si ha configurado un dispositivo que ya estuvo activo durante la instalación, deberá reiniciarlo para utilizar la nueva configuración en el entorno de instalación. Use el botón ACTIVADO/DESACTIVADO de la pantalla Red y nombre de host para reiniciar el dispositivo.
## Interfaces de red avanzadas
Las interfaces de red avanzadas también están disponibles para la instalación. Esto incluye las redes de zonas locales (VLANs) y dos métodos para usar los enlaces agregados.
Para crear una interfaz de red avanzada, haga clic en el botón + en la esquina inferior izquierda de la pantalla de Red & Nombre de host.
![](https://access.redhat.com/webassets/avalon/d/Red_Hat_Enterprise_Linux-7-Installation_Guide-es-ES/images/c00c43cd13cc1ef82d0a5f44338c2603/networkconfig.png)
## Pantalla Configuración de red y nombre de host
Aparece un diálogo de menú desplegable con las siguientes opciones:
* Bond – representa una vinculación NIC (Controlador de interfaz de red) , un método para enlazar las interfaces de red en un solo un canal conectado.
* Team – representa NIC Teaming, una nueva implementación para agregar enlaces, que está diseñada para proporcionar un pequeño controlador de kernel con el fin de implementar la gestión rápida de los flujos de paquetes, y diversas aplicaciones encargadas de hacer todo lo demás en el espacio del usuario.
* VLAN – representa un método para crear dominios de difusión distintos, los cuales están mutuamente aislados
![](https://access.redhat.com/webassets/avalon/d/Red_Hat_Enterprise_Linux-7-Installation_Guide-es-ES/images/b5041f1e13fcb48002d2a21b180e0af8/network-adv-interfaces-dialog.png)
## Cuadro de diálogo de interfaz de red avanzada
### Nota
Observe que las interfaces de acceso local, cableadas o inalámbricas, son detectadas automáticamente por el programa de instalación y no pueden ser borradas a mano mediante estos controles.
Una vez que usted haya seleccionado una opción y presionado el botón Agregar, otro cuadro de diálogo aparece para configurar la nueva interfaz.
