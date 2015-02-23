# Instalar Odoo V8 desde cero en Ubuntu Server 14.04
![](http://www.jorgecantero.es/wp-content/uploads/2014/08/odoo-github1.png)

La instalación de  versión 8 de Odoo (antiguo OpenERP) ha sido mas costosa de lo que esperaba. Pero aquí esta una forma muy sencilla de instalar la versión 8 de Odoo en un Ubuntu Server 14.04 de forma fácil y en poco mas de treinta minutos.

Para aquellos lo conozcáis, Odoo es un completo ERP basado en web, es decir, lo puedes instalar en servidor dedicado o servidor privado virtual (VPS)  , pudiendo acceder y operar en cualquier lugar. Esto reporta un sin fin de oportunidades, en primer lugar que no tienes que pagar ninguna licencia, que puedes teletrabajar o fomentar el teletrabajo en tu empresa, mantener los datos centralizados solo lugar seguro, y es una herramienta muy robusta, multiempresa, multidivisa y adaptada a la contabilidad y fiscalidad no solo de España sino a casi todos los países sudamericanos y europeos (y algunos otros).
 
Aquí os dejo los comandos para ejecutar en linux e instalar:
 
Nos situamos en la capeta de usuario:

`cd /home/tunombredeusuario`

Clonamos donde se encuentra ubicado el script en Git:

`sudo git clone https://github.com/aschenkels-ictstudio/openerp-install-scripts.git`

En caso de no tener instalado git lo hacemos con el siguiente comando:

`sudo apt-get install git`

Entramos en la carpeta clonada en la ubicacion del script:

`cd openerp-install-scripts/odoo-v8/ubuntu-14-04`

Le damos permisos de ejecución para poder ejecutar el script de instalación:

`sudo chmod +x odoo_install.sh`

Ejecutamos el script de instalación de Odoo V8

`sudo ./odoo_install.sh`

Ahora solo queda esperar a que se descargue Odoo V8 y todas sus dependencias y listo.

Ahora solo nos queda iniciar el servidor de Odoo para que se pueda ver:

`sudo /etc/init.d/odoo-server start` (para arrancarlo)

`sudo /etc/init.d/odoo-server stop` (para pararlo)

Ahora si todo ha ido bien solo debes ir a :

[http://localhost:8069](http://localhost:8069)

La contraseña para crear bases de datos es: superadminpassword