# Cambiar: Fecha & Hora. 
## Red Hat Linux Enterprise.

Para configurar la zona horaria, la fecha y opcionalmente los ajustes de Network Time, seleccione **Fecha y Hora** en la pantalla **Resumen de la instalación**.

Hay tres maneras de seleccionar una zona horaria:  
1. Con el ratón, haga clic en el mapa interactivo para seleccionar una ciudad en concreto. Aparecerá un indicador rojo para señalar su selección.
2. También puede desplazarse por los menús desplegables Región y Ciudad de la parte superior de la pantalla para seleccionar su zona horaria.
3. Seleccione Etc en la parte inferior del menú desplegable Región y, a continuación, elija la zona horaria en el siguiente menú de texto según GMT/UTC, por ejemplo GMT+1.

* **Si su ciudad no está disponible en el mapa o en el menú desplegable, elija la ciudad importante más cercana de la misma zona horaria**.

Especifique la zona horaria aún si planea usar NTP (Protocolo de Hora de Red) para mantener la precisión del reloj del sistema.

![Imagen del mapa del mundo para determinar la zona de huso horario](https://i.imgur.com/G90Bs2T.png?1)

Si está conectado a la red, el conmutador de **Network Time** estará habilitado. Para definir la fecha y la hora mediante NTP, deje el conmutador Network Time en posición de **encendido** y haga clic en el icono de configuración para seleccionar los servidores NTP que debe utilizar Red Hat Enterprise Linux. Para establecer la fecha y la hora manualmente, mueva el conmutador a la posición de **apagado**. El reloj del sistema utilizará su selección de zona horaria para mostrar la fecha y la hora correctas en la parte inferior de la pantalla. Si siguen siendo incorrectas, defínalas manualmente.

### A recordar:

Es posible que los servidores NTP no estén disponibles en el momento de la instalación, en cuyo caso, aunque los habilite, la hora no se fijará automáticamente. **Cuando los servidores estén disponibles, se actualizará la fecha y la hora.**

Cuando haya terminado de seleccionar los ajustes, haga clic en **Listo** para volver a la pantalla **Resumen de la instalación.**

### Un dato...

Para cambiar la configuración de zona horaria tras completar la instalación, visite la sección Fecha y hora de la ventana del cuadro de diálogo Ajustes.