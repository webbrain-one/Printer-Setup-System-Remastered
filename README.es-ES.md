

# PrintDesk - Sistema de Configuración de Impresoras Remasterizado

## Descripción general

*Printer Setup System Remastered es una remasterización del proyecto [PrinterSetupSystem](https://github.com/akshinmustafayev/PrinterSetupSystem), originalmente escrito en PHP, ahora convertido a una aplicación web Java.*

Printer Setup System es un centro que proporciona un punto de contacto único entre los usuarios y las impresoras. El usuario puede instalar las impresoras necesarias en su computadora sin ayuda del soporte técnico. 

## Instalación
El sistema se puede implementar en servidores Tomcat 8 tanto en _Windows_ como en _Linux_, con MYSQL.

* Instala Tomcat 8 y MYSQL en tu servidor. 
* Descarga el archivo desde la página de lanzamientos o directamente el archivo [PrinterSetupSystem.war](https://github.com/akshinmustafayev/Printer-Setup-System-Remastered/releases/download/1.0.0/PrinterSetupSystem.war). 
* Renómbralo como archivo _ROOT.war_. 
* Copia el archivo WAR renombrado en la carpeta _WEBAPPS_ de tu instalación de Tomcat 8.
* Ejecuta http://yourserver:port/install, especifica la IP del servidor de BD (127.0.0.1 o localhost si MYSQL está instalado en el mismo servidor), el nombre de usuario, la contraseña y presiona el botón de instalar para crear las tablas requeridas.
* Abre http://yourserver:port/login para iniciar sesión en el sistema. Usuario: **admin**, contraseña: **admin**. No olvides cambiar la contraseña por razones de seguridad.

## Solución de problemas
El archivo de configuración de la base de datos se encuentra en: WEB-INF\classes\config.properties. Para configurar manualmente la base de datos, modifica este archivo. Para abrir la página de instalación, establece: "db.configured=no". Por defecto, el sistema crea la base de datos "printersetupsystem" y establece "db.configured=yes".

Puedes importar manualmente la base de datos cargando el archivo WEB-INF\classes\printersetupsystem.sql. Para bloquear la página de instalación, vuelve a establecer "db.configured=yes". 


## Características:
* Página de inicio donde los usuarios pueden seleccionar la sucursal primero.
* Posibilidad de buscar una sucursal en la página de inicio.
* Página que muestra la lista de impresoras de la sucursal seleccionada.
* Capacidad para buscar una impresora en la página de impresoras de la sucursal.
* Página donde los usuarios pueden realizar una búsqueda global de una Sucursal o una Impresora.
* Página con Manual, cuyo contenido puedes editar a través del editor WYSIWYG en el panel de administración.
* Panel de administración que te permite editar todos los ajustes del sistema.
* Posibilidad de editar el archivo de configuración de conexión a la BD sin reconstruir toda la aplicación.
* Posibilidad de editar el script de instalación de impresoras y su extensión. (Por ejemplo, tu script ps1, script VBS, etc.)
* Capacidad para configurar la base de datos del sistema desde el mismo sistema (enlace http://yourserver:port/install) durante la instalación inicial.
* Página de información de impresora, donde se muestra la siguiente información:
  * Nombre
  * Descripción
  * Insignia _Online_ si la impresora está en línea
  * IP
  * Ubicación de la impresora
  * Fabricante de la impresora
  * Número de vistas de la página de la impresora
  * Posibilidad de enviar el enlace de la página actual de impresión por correo electrónico
  * Botón de instalación que descarga tu script para instalar la impresora
  * Tipo de impresora

## Características para implementar en el futuro:
- [ ] Lista de tipos de papel que la impresora puede imprimir
- [ ] Crear página básica para tipos de papel de impresora en el panel de administración
- [ ] Crear página de Informes para reportes estadísticos
- [x] Crear página de tareas comunes del sistema:
- [x] Reiniciar el contador de visitas de todas las impresoras
- [x] Borrar todas las impresoras
- [x] Borrar todas las sucursales
- [x] La insignia "Online" indica si la impresora está en línea

## Pequeñas correcciones:
- [x] Corregir todas las descripciones de las funciones
- [x] Refactorizar la lógica de la página Printer.jsp

Imágenes:

<img src="https://github.com/akshinmustafayev/Printer-Setup-System-Remastered/blob/master/pssr/assets/images/1.png" alt="PrintDesk">

<img src="https://github.com/akshinmustafayev/Printer-Setup-System-Remastered/blob/master/pssr/assets/images/2.png" alt="PrintDesk">

<img src="https://github.com/akshinmustafayev/Printer-Setup-System-Remastered/blob/master/pssr/assets/images/3.png" alt="PrintDesk">

<img src="https://github.com/akshinmustafayev/Printer-Setup-System-Remastered/blob/master/pssr/assets/images/4.png" alt="PrintDesk">

<img src="https://github.com/akshinmustafayev/Printer-Setup-System-Remastered/blob/master/pssr/assets/images/5.png" alt="PrintDesk">

<img src="https://github.com/akshinmustafayev/Printer-Setup-System-Remastered/blob/master/pssr/assets/images/6.png" alt="PrintDesk">

<img src="https://github.com/akshinmustafayev/Printer-Setup-System-Remastered/blob/master/pssr/assets/images/7.png" alt="PrintDesk">

<img src="https://github.com/akshinmustafayev/Printer-Setup-System-Remastered/blob/master/pssr/assets/images/8.png" alt="PrintDesk">

<img src="https://github.com/akshinmustafayev/Printer-Setup-System-Remastered/blob/master/pssr/assets/images/9.png" alt="PrintDesk">

<img src="https://github.com/akshinmustafayev/Printer-Setup-System-Remastered/blob/master/pssr/assets/images/10.png" alt="PrintDesk">

<img src="https://github.com/akshinmustafayev/Printer-Setup-System-Remastered/blob/master/pssr/assets/images/11.png" alt="PrintDesk">

<img src="https://github.com/akshinmustafayev/Printer-Setup-System-Remastered/blob/master/pssr/assets/images/12.png" alt="PrintDesk">
