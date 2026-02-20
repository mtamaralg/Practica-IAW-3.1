# Practica-IAW-3.1
Práctica: HTTPS con Let's Encrypt, Docker y Docker Compose
Asignatura: Implantación de Aplicaciones Web (IAW)

Alumna: Marina

URL del sitio: https://practicamarinahttps.ddns.net

1. Introducción
En esta práctica se ha procedido a la puesta en producción de un sitio web PrestaShop securizado mediante el protocolo HTTPS. Para ello, se ha utilizado Docker como tecnología de contenedores y la imagen HTTPS-PORTAL, que automatiza la obtención y renovación de certificados SSL a través de Let's Encrypt.

2. Acciones Realizadas
2.1. Infraestructura en AWS
Se ha creado una instancia EC2 en AWS Academy utilizando una imagen de Ubuntu 24.04.

Se ha configurado un Security Group con los puertos necesarios abiertos: 22 (SSH), 80 (HTTP) y 443 (HTTPS).

La instancia cuenta con 20 GB de almacenamiento y es de tipo t2.small (o superior) para garantizar el rendimiento de PrestaShop.

2.2. Configuración del Nombre de Dominio (DNS)
Se ha registrado el dominio practicamarinahttps.ddns.net en el proveedor No-IP (tras comprobar que Freenom no permitía nuevos registros).

Se han configurado los registros DNS de tipo A apuntando a la dirección IP pública de la instancia de AWS.

2.3. Instalación de Docker
Se ha procedido a la instalación de Docker y Docker Compose en la instancia mediante la terminal SSH.

Se han habilitado los servicios de Docker para su ejecución automática al inicio del sistema.

3. Configuración de Docker Compose
El archivo docker-compose.yml define tres servicios principales:

mysql: Base de datos MySQL 9.1 para almacenar la información de la tienda.

prestashop: Aplicación de comercio electrónico que depende del servicio de base de datos.

https-portal: Actúa como proxy inverso. Se encarga de recibir las peticiones por los puertos 80 y 443, redirigirlas al contenedor de PrestaShop y gestionar el certificado SSL con Let's Encrypt de forma automática.

YAML
# Fragmento clave de la configuración de HTTPS-PORTAL
environment:
  DOMAINS: 'practicamarinahttps.ddns.net -> http://prestashop:80'
  STAGE: 'production' # Solicita certificado real
4. Resultado Final
El sitio es accesible de forma segura. Se ha verificado que al acceder a la URL, el navegador muestra el candado de seguridad y el certificado emitido por la autoridad de certificación Let's Encrypt.
