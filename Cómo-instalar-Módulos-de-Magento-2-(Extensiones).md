Existen varias maneras de instalar un modulo en magento
* https://commercemarketplace.adobe.com/
* https://packagist.org/ (la fuente oficial de paquetes de Composer)
* https://github.com/  (Creados por la comunidad con en este repo)

`composer require vendor/module`

y despues

`composer update`

Esto instalará nuevas dependencias y extensiones requeridas de Magento 2.

Después, escribe:

`php bin/magento setup:upgrade`

Este comando actualiza la base de datos de Magento 2.

## Instalando extensiones de Magento 2 al Copiar el código
Describimos este tipo de la instalación con el ejemplo del [módulo](https://github.com/GNUXDAR/Actecnology/tree/main/AdminMenu) [M2](https://github.com/GNUXDAR/Actecnology/tree/main). Por favor, no olvides que las partes como Actecnology/M2Extension se refieren a  VendorName/ModuleName. Ya que cada módulo de Magento 2 requiere una estructura particular de directoria (<VendorName>/<ModuleName>) abajo de <your Magento install dir>/app/code, no olvides sustituir Actecnology/M2Extension por los datos particulares  relacionados a la extensión de tu Magento 2.

Por favor nota que tienes que ser _logged in_ como un usuario con la permisión de escribir en el docroot del servidor web de tu Magento. Típicamente, puede ser el root o el usuario de servidor web.

Al efectuar las acciones siguientes, instalarás tu módulo:

1. Inserta los comandos siguientes, manteniendo el orden:

    `cd <your Magento install dir>/app/code
     mkdir -p M2demo/M2Extension`

2. Va a la página de tu módulo en Github ([módulo de referencia](https://github.com/GNUXDAR/Actecnology/tree/main/AdminMenu) en este caso).

3. Encuentra el botón “Download Zip” (Descargar Zip) y empieza tu carga.

4. Copia el archivo descargado al directorio del servidor de tu Magento: <magento install dir>/app/code/Actecnology/module-m2-extension.

5. Lanza los comandos siguientes, manteniendo el siguiente orden:
    `unzip m2extension-master.zip`
    `mv m2extension-master/* .`
    `rm -rf m2extension-master`

Nota: El modulo tendrá el nombre que el fabricante le haya colocado, en este caso Actecnology/AdminMenu

6.  Lanza el comando:
    `php bin/magento setup:upgrade`

7. Encuentra tu archivo <your Magento install dir>/app/etc/config.php y ábralo en su editor de textos.
    Debería encontrar `'Actecnology_AdminMenu' => 1,` en su Arrays de modulos 
    `return [
    'modules' => [`

### Happy Coding!