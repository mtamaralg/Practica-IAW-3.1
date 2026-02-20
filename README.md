# Práctica: HTTPS con Let's Encrypt, Docker y Docker Compose

**Asignatura:** Implantación de Aplicaciones Web (IAW)  
**Curso:** 2024/2025  
**Alumno/a:** Marina  
**URL del sitio:** [https://practicamarinahttps.ddns.net](https://practicamarinahttps.ddns.net)

---

## 1. Introducción
En esta práctica se ha realizado el despliegue de una plataforma de comercio electrónico **PrestaShop** utilizando contenedores **Docker**. El objetivo principal ha sido securizar el acceso mediante el protocolo **HTTPS**, utilizando certificados SSL gratuitos emitidos por la Autoridad de Certificación **Let's Encrypt**.

Para automatizar este proceso, se ha implementado la imagen **HTTPS-PORTAL**, que integra un servidor Nginx y un cliente del protocolo **ACME** para la gestión automática de los certificados.



---

## 2. Descripción del entorno
Para garantizar el correcto funcionamiento de los servicios, se han configurado los siguientes recursos en la nube:

* **Instancia EC2**: Se ha seleccionado un tipo de instancia `t2.small` (o superior) para soportar la carga de memoria de PrestaShop y MySQL.
* **Almacenamiento**: Se han asignado 20 GB de disco SSD para albergar las imágenes y volúmenes de datos.
* **Configuración de Red (Security Groups)**: Se han habilitado reglas de entrada para los siguientes protocolos:
    * **SSH (22)**: Para la administración remota de la instancia.
    * **HTTP (80)**: Necesario para la validación inicial de Let's Encrypt.
    * **HTTPS (443)**: Para el acceso seguro de los usuarios finales.

---

## 3. Acciones realizadas paso a paso

### Paso 1 y 2: Despliegue en AWS y obtención de IP
Se lanzó la instancia en Amazon Web Services (AWS Academy) y se identificó la dirección **IP pública** asignada, necesaria para la configuración de los registros DNS.

### Paso 3 y 4: Registro de Dominio y Configuración DNS
Debido a la inestabilidad técnica del servicio Freenom, se optó por una solución alternativa:
1. **Registro en No-IP**: Se creó el hostname `practicamarinahttps.ddns.net`.
2. **Configuración de Registros A**: Se creó un registro de tipo **A** apuntando a la IP pública de la instancia EC2, permitiendo así que el tráfico web llegue al servidor mediante un nombre de dominio.
3. **Verificación**: Se comprobó la propagación del DNS mediante herramientas externas como DNSChecker.

### Paso 5: Instalación de Docker y Docker Compose
En la terminal de la instancia Ubuntu, se actualizaron los repositorios y se instaló el motor de contenedores:
```bash
sudo apt update
sudo apt install docker.io docker-compose -y
sudo systemctl start docker
sudo systemctl enable docker
