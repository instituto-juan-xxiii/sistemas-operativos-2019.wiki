# Instalar IIS con PowerShell
#### Si no tiene la GUI instalada o simplemente desea usar la interfaz de línea de comandos (CLI) de PowerShell, siga estos pasos. Este método es mucho más rápido que pasar por todas las opciones de GUI.
_1. Abra PowerShell con privilegios administrativos y ejecute el cmdlet Install-WindowsFeature como se muestra a continuación._

_Install-WindowsFeature -name Web-Server -IncludeManagementTools_

![](https://www.rootusers.com/wp-content/uploads/2018/12/powershell-install-iis-windows-server-2019.png)


_Aquí incluimos las herramientas de administración para que pueda administrar IIS en este servidor, ya que generalmente se instalan cuando se usa la GUI, lo que hace que este comando de PowerShell sea equivalente al método de GUI a continuación. Si no planea administrar IIS a través de este servidor, puede preferir no incluir esta opción._

_2. Una vez que la instalación se haya realizado correctamente, volverá al indicador de PowerShell. En este punto, IIS debería ejecutarse en el puerto 80 de forma predeterminada con la regla de firewall "Servicios de World Wide Web (HTTP Traffic-In)" habilitada en el firewall de Windows automáticamente._

_3. Podemos realizar una prueba simple abriendo un navegador web y navegando hacia el servidor en el que hemos instalado IIS. Debería ver la página predeterminada de IIS._

![](https://www.rootusers.com/wp-content/uploads/2018/12/default-iis-2019-website.png)